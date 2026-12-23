# 算子节点与 MQTT 解压配置说明

本文根据当前仓库代码整理，说明图规则中 `function`、`aggfunc`、`script` 三类 operator 节点的区别，Python portable 插件函数的正确接入方式，以及 MQTT 源解压配置的生效位置和校验规则。

## 核心区别

`function` 节点本质上是 SQL 函数调用语法，不是脚本节点；Python 函数逻辑放在独立的 portable 插件进程中实现。`script` 节点才是内联代码节点，目前只支持 JavaScript。

| 节点类型 | 关键属性 | 本质 | 执行内容 | 是否可写 Python |
| --- | --- | --- | --- | --- |
| `function` | `props.expr` | SQL 函数调用表达式 | 调用内置 SQL 函数、JavaScript UDF 或 portable 插件函数 | 否 |
| `aggfunc` | `props.expr` | SQL 聚合函数调用表达式 | 显式聚合执行，输入必须是集合 | 否 |
| `script` | `props.script`、`props.isAgg` | 内联 JavaScript 代码 | 在 goja 中执行 `exec` 函数 | 否，仅支持 JavaScript |

## function 算子节点

### 节点配置

```json
{
  "type": "operator",
  "nodeType": "function",
  "props": {
    "expr": "log(temperature) as log_temperature"
  }
}
```

- `type` 必须为 `operator`。
- `nodeType` 为 `function`，规划器会将其转为小写后匹配。
- `props.expr` 为必填字符串，按 SQL 的 `SELECT <expr> FROM ...` 解析，必须只包含一个函数调用表达式，可带 `AS` 别名。
- 该节点不包含任何函数实现代码，只负责调用已经存在的 SQL 函数。

### 编译与规划过程

规划逻辑位于 `internal/topo/planner/planner_graph.go` 的 `parseFunc`：

1. 读取 `props.expr`，如果缺失则报错 `no expr`；如果不是字符串则报错 `expr ... is not string`。
2. 用 `xsql.NewParserWithSources` 将表达式拼成 `select <expr> from nonexist` 后解析，并将图规则中的源名称传入解析器。
3. 取出解析结果的第一个字段 `stmt.Fields[0]`，要求其表达式类型为 `*ast.Call`，否则报错 `expr ... is not ast.Call`。
4. 输出字段名优先使用别名 `AName`，没有别名时使用字段名 `Name`（函数调用即为函数名）。
5. 执行节点为 `internal/topo/operator/func_operator.go` 中的 `FuncOp`，在每一行或集合元素上计算该调用表达式，并把结果写入输出字段。

图规则对节点输入输出还有类型约束：`function` 只接受单行或非分组集合（`CollectionType: SINGLE`），输出类型与输入保持一致；分组集合应使用 `aggfunc` 节点。

> 注意：`function` 节点中的 `IsAgg` 由规划器根据输出字段名（有别名时为别名）调用 `function.IsAggFunc` 推断。聚合函数建议使用 `aggfunc` 节点，规划器会显式设置 `IsAgg = true`。

### 可调用的函数

`function` 节点的 `expr` 可以是以下任意一种 SQL 函数：

- eKuiper 内置 SQL 函数，例如 `log(temperature) as log_temperature`、`substring(cast(self, 'string'), 3) as payload`。
- 通过 `/udf/javascript` 注册的 JavaScript UDF，例如注册了 `area` 后使用 `area(length, width) as area`。
- portable 插件导出的函数，例如 Python 插件导出 `py_zlib` 后使用 `py_zlib(payload) as payload`。

### Python 插件函数示例节点

```json
{
  "type": "operator",
  "nodeType": "function",
  "props": {
    "expr": "py_zlib(payload) as payload"
  }
}
```

这里 `py_zlib` 是提前安装并注册的 Python portable 插件函数，不是节点内定义的 Python 代码。

## Python portable 插件函数

Python 代码运行在独立的 portable 插件进程中，不在算子节点配置里。插件需要实现 Python SDK 的 `Function` 接口：

```python
import zlib
from ekuiper import Function, Context


class PyZlib(Function):
    def validate(self, args):
        return ""

    def exec(self, args, ctx: Context):
        data = args[0]
        if isinstance(data, str):
            data = data.encode("latin1")
        return zlib.decompress(data).decode("utf-8")

    def is_aggregate(self):
        return False
```

主程序注册该函数：

```python
from ekuiper import PluginConfig, plugin
from py_zlib import PyZlib


if __name__ == "__main__":
    config = PluginConfig(
        "pyzlib",
        {},
        {},
        {"py_zlib": lambda: PyZlib()},
    )
    plugin.start(config)
```

要点：

- `validate(args)` 返回空字符串表示校验通过，否则返回错误信息字符串。
- `exec(args, ctx)` 接收函数参数列表和运行时上下文，返回执行结果；规则中 `py_zlib(payload)` 的 `payload` 会作为 `args[0]` 传入。
- `is_aggregate()` 返回布尔值，声明该函数是否为聚合函数。
- 插件元数据 JSON 的 `functions` 列表和插件主程序中的函数定义需要保持一致；插件通过 REST 或 CLI 安装后，函数即可作为 SQL 函数被 `function` 节点或 SQL 查询调用。
- 运行环境需要 Python 3，并安装 `nng` 和 `ekuiper` 包；也可以使用自带 Python 环境的 slim-python 镜像。详见 [Portable 插件 Python SDK](../../extension/portable/python_sdk.md)。

Python 插件函数不能写成多语句 Python 脚本放进 `function` 节点，也不能放进 `script` 节点；`function` 节点中只写 SQL 调用表达式。

## script 算子节点

### 节点配置

`script` 节点用于在图规则中直接执行内联 JavaScript 代码，属性如下：

- `script`：必填字符串，要执行的 JavaScript 代码。
- `isAgg`：可选布尔值，表示该节点是否按聚合方式执行，默认 `false`。

脚本中必须定义名为 `exec` 的函数。节点构造时会执行整段脚本，并检查 `exec` 是否存在，否则报错 `cannot find function "exec" in script`。

单行处理示例：

```json
{
  "type": "operator",
  "nodeType": "script",
  "props": {
    "script": "function exec(msg, meta) { msg.temperature = 1.8 * msg.temperature + 32; return msg; }"
  }
}
```

聚合处理示例：

```json
{
  "type": "operator",
  "nodeType": "script",
  "props": {
    "script": "function exec(msgs) { var agg = {value: 0}; for (var i = 0; i < msgs.length; i++) { agg.value += msgs[i].value; } return agg; }",
    "isAgg": true
  }
}
```

### 输入输出约定

根据 `internal/topo/operator/script_operator.go` 的当前实现：

- 输入为单行时，调用 `exec(msg, meta)`，其中 `msg` 是消息内容对象，`meta` 是元数据；返回值必须是对象（JavaScript object 转为 Go map），输出新的单行消息并保留原元数据、Emitter 和时间戳。
- 输入为集合时，调用 `exec(msgs)`，其中 `msgs` 是消息对象数组。
  - `isAgg` 为 `false` 时，必须返回对象数组，输出集合；返回对象会报错 `script node is not aggregate but exec result is aggregated`。
  - `isAgg` 为 `true` 时，必须返回单个对象，输出聚合后的单行；返回数组会报错。
- 返回值不符合要求、脚本执行异常或输入类型不支持时，都会作为运行时错误向下游传递。

### 构建与使用限制

- 脚本解释器为 goja，只支持 JavaScript（ECMA 5.1 语法范围），不支持 Python。
- `script` 节点的规划和执行代码带有 `script` 构建标记：`internal/topo/planner/ext_graph_node.go` 和 `internal/topo/operator/script_operator.go` 都通过 `//go:build script` 启用。未带 `script` 标记编译时，规划图规则会报错 `unknown operator type script`。默认镜像和预编译包不含该功能；slim、slim-python 镜像以及 full 预编译包包含该功能，自行编译时需添加 `script` 构建标记。
- `script` 节点与 SQL 函数是两回事：`script` 节点是图规则中的整条消息转换节点，不能像 SQL 函数那样在 `SELECT` 表达式中调用；而 JavaScript UDF 注册后映射为 SQL 函数，可以在 SQL 或 `function` 节点中调用。

## MQTT 源解压配置

### 配置位置纠正

当前工作区已经回退了 `CREATE STREAM` 的流级解压选项，`DECOMPRESSION` 和 `DECOMPRESSION_OFFSET` 不再是合法的流选项：

- `pkg/ast/sourceStmt.go` 的 `Options` 已移除 `DECOMPRESSION`、`DECOMPRESSION_OFFSET` 字段。
- `pkg/ast/token.go` 的 `StreamTokens` 已移除这两个 token。
- `internal/xsql/parser.go` 解析流选项时不再识别它们，写入 `CREATE STREAM ... WITH (DECOMPRESSION=...)` 或 `DECOMPRESSION_OFFSET=...` 会报未知选项错误。
- `internal/processor/stream.go` 打印流选项时也不再输出这两个属性。

因此，zlib 等解压当前应从 MQTT source 配置层面设置，位置包括 `etc/mqtt_source.yaml` 的 `default` 或对应 `confKey` 配置块（以及通过配置 API 修改的同一份源配置），而不是依赖 `CREATE STREAM` 的流选项。

### 配置示例

在 `etc/mqtt_source.yaml` 中配置：

```yaml
default:
  qos: 1
  server: "tcp://127.0.0.1:1883"
  decompression: zlib
  decompressionOffset: 7

demo_conf:
  server: "tcp://10.211.55.6:1883"
  decompression: zlib
  decompressionOffset: 7
```

属性说明：

- `decompression`：解压算法，支持 `zlib`、`gzip`、`flate`、`zstd`；留空表示不解压。
- `decompressionOffset`：解压前从 Payload 开头跳过的字节数，默认值为 `0`，必须为非负整数；大于 `0` 时必须同时设置 `decompression`。
- `etc/mqtt_source.json` 是该源在配置界面中的字段元数据，声明了 `decompression` 的下拉选项和 `decompressionOffset` 的整数输入框；实际运行时配置仍来自 YAML/配置存储。

创建流时只引用配置组，不再写流级解压选项：

```sql
CREATE STREAM demo (
  temperature BIGINT,
  humidity BIGINT
) WITH (DATASOURCE="test/", FORMAT="JSON", CONF_KEY="demo_conf");
```

图规则中的 MQTT 源节点同样通过 `confKey` 引用该配置：

```json
{
  "type": "source",
  "nodeType": "mqtt",
  "props": {
    "datasource": "test/",
    "format": "json",
    "confKey": "demo_conf"
  }
}
```

`internal/topo/node/conf/source.go` 的 `GetSourceConf` 会按 `default`、`confKey`、连接选择器属性、`EXTRA` 合并源配置，流级选项只覆盖格式、数据源等固定字段，不再注入流级解压属性。

### 校验与执行流程

规划逻辑位于 `internal/topo/planner/planner_source.go`：

1. 源配置会被映射到 `SourcePropsForSplit` 的 `decompression` 和 `decompressionOffset` 字段。
2. `checkFeatures` 校验参数：
   - `decompressionOffset < 0` 时报错 `decompressionOffset must be non-negative, got N`。
   - `decompressionOffset > 0` 且 `decompression` 为空时报错 `decompressionOffset requires decompression to be set`。
3. MQTT 源是字节源并需要批量解码，设置 `decompression` 后规划器会在源节点之后、解码和预处理器之前插入解压节点 `DecompressOp`（如果配置了限速节点，则限速节点位于解压节点之前）。
4. `internal/topo/node/decompress_op.go` 创建解压节点时会再次校验偏移量非负，并通过 `compressor.GetDecompressor` 获取解压器；解压算法未注册时报错 `get decompressor <method> fail with error: unsupported decompressor: <method>`。
5. 执行时先检查 Payload 长度是否小于 `decompressionOffset`，小于则报错 `payload length N is less than decompression offset M`；否则跳过前 `decompressionOffset` 字节后解压，并用解压结果替换原始 Payload；解压失败会作为错误传递到后续流程。

例如 Payload 为 7 字节协议头后接 zlib 压缩数据时，配置 `decompression: zlib` 和 `decompressionOffset: 7`，解压节点会先跳过 7 字节协议头，再解压剩余数据。

### 补充

如果只需要在规则中针对某个字段解压，而不是对整个 MQTT Payload 在解码前解压，也可以使用内置 SQL 函数 `decompress`，例如在 `function` 节点中写：

```json
{
  "type": "operator",
  "nodeType": "function",
  "props": {
    "expr": "decompress(payload, \"zlib\") as payload"
  }
}
```

但需要先去协议头再整包解压的场景，仍应使用 MQTT 源配置中的 `decompression` 与 `decompressionOffset`。更多 MQTT 源配置说明参见 [MQTT 数据源](../sources/builtin/mqtt.md)，图规则节点总览参见 [图规则](graph_rule.md)。

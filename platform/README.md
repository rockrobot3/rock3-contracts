# platform —— 平台表的 schema（不是取值）

本目录只定义**平台事实登记表**的形状：段序、封闭值域、缺失语义。具体平台的取值
住 `rock3-hardware/soc/<chip>.toml`（ADR-0033 第 2 节；`<chip>` 即装配单 `[platform].chip`
的外键），随硬件仓演进；契约仓不承载某颗芯片的物理事实。

## 段序（固定）

`controller` → `capabilities` → `conflict` → `construction` → `controller_wordform`。
`conflict` 是**顶层键**（无冲突写 `conflict = []`），TOML 要求它落在任何段头之前，
故四份表里它都出现在 `[[controller]]` 之前——位置不同不是形状不同。

## 五段语义

| 段 | 键 | 值域 / 缺失语义 |
|---|---|---|
| `[[controller]]` | name / kind / channels | kind 封闭七值：`pwm`/`gpio`/`i2c`/`spi`/`vspi`/`adc`/`uart`；必须在册且非空 |
| `[capabilities]` | adc_pins / input_only_pins / no_open_drain / output_capable_pins | 脚号数组；空集必须显式写键并带行级注记；`output_capable_pins` 唯一在册规则 `complement(input_only_pins)` |
| `[[conflict]]` | group / pins / controllers / why | group 唯一；pins 与 controllers 至少一侧非空；why 必填 |
| `[construction]` | `controller:role:instance` → 构造路径 | 三元串为键；空表显式写 |
| `[controller_wordform]` | pwm_chip / gpio_chip / i2c_bus / spi_device → 控制器名前缀 | 封闭四键；rtos/bare 档显式空表；host 档缺键即 fail-closed |

## 消费纪律

- 表是校验 ③-b/④-b/⑤-a/⑤-b/⑧ 的判据前件，解析 **fail-closed**：任一段缺、任何键坏、
  任何取值出域都逐条点名拒绝，调用方不许降级成空表（宽容 = ④-b 静默跳过）。
- 同文件内一致性：`[construction]` 与 `[[conflict]]` 的 controller 成员都必须命中本表
  `[[controller]]` 在册——真值同源，不立第二份词表。
- 本表**不是器件型号**（器件能力住 `capability/devices.toml`），也**不与**装配单
  `[supplies]` 并表：三份数据三个主人。

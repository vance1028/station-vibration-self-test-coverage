# 地面振动探头的注入自检和连续观测

合成振动探头位于两个环境观测区，注入器与采集器分别记录实际工况。 所有设备标识、测量、时标和运行记录均为合成台架资料。

## 读取和验证来件

使用 Node.js 24.22.2 和随发行版提供的 npm。依赖只使用 Node.js 标准库，无需构建或访问外网。

```sh
npm ci --offline --no-audit --no-fund
npm test
npm start
```

`npm run --silent capture` 可逐行向标准输出重送原始来件。该入口只读取台架资料。

## 台架格式

`fixtures/frames.ndjson` 使用 UTF-8，每行一个 JSON 对象。外层 id 是采集来件的标识，source 表示原始报告方，kind 是来件类别，at 按台架接收顺序记录时间，data 是原始业务字段。没有另行注明单位时，at 使用毫秒。设备产生时间和送达时间分别记录。

台账规定各探头归属、控制器可注入的组和台架实测的耦合方向。minPerArea 是每个开放观测区需要的独立可信探头数量。标样频率为 40 Hz。

service 给出可用时段、目标探头和是否可拆分。output 才表示实际向回路送出参考波形。received 与 reset 不提供测得的断注入证据。见证的 quietRms 是参考波形静默阈值。

measurement 的 rms 和 toneHz 是该段合成观测的能量与主频，计量单位为台架标度。在相同输入幅度下，增益在 responseGainRange 内是自检要求之一。当自然波形与参考波形重叠，单通道总能量不能独自作为自检合格证据。

epoch 和 sequence 为实际采集世代与顺序。测量时窗均左闭右开。witness 给出独立量测所覆盖的回路及时间段。

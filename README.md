# Joongyu

I reverse engineer **Hyundai CAN-FD** signals and optimize [CarrotPilot](https://github.com/ajouatom/openpilot) on comma devices. I use vibe coding to prototype. I profile CPU usage and replay driving logs to decide what to change.

### [openpilot-optimized](https://github.com/joongyu01/openpilot-optimized) · Rust

<p>
<picture>
  <source media="(max-width: 560px)" srcset="assets/cpu-mobile.svg">
  <img src="assets/cpu.svg" alt="Eight-core CPU utilization across CarrotPilot builds. Python 73.5%, early Rust 34.6%, optimized Rust 21.3%.">
</picture>
</p>

Across **34.5 hours** of logs from one IONIQ 5 PE, the early Rust builds used **53% less CPU** than Python. With further optimization, the reduction reached **71%**. Median message rates stayed near 100 Hz for vehicle state and 20 Hz for model output.

[Measurements](https://github.com/joongyu01/openpilot-optimized/blob/carrot-wip-optimized/docs/optimized/measurements.md) · [CAN buffers](https://github.com/ajouatom/openpilot/commit/10e364200d03006432daa334f1d4f6be5e52a0f1) · [Frame scheduling](https://github.com/ajouatom/openpilot/commit/b1014ddfe215859ce750f15ea0c28e8f94f4c73d)

<details>
<summary><strong>한국어</strong> · 시스템을 최적화하는 방법</summary>

현대차 CAN-FD 신호를 분석하고 CarrotPilot을 최적화합니다. 바이브 코딩으로 가설을 빠르게 시험합니다. 어떤 연산을 줄이고 어떤 처리 주기를 지킬지는 제가 직접 주행 로그를 분석해 결정합니다.

아이오닉 5 PE 한 대에서 기록한 약 34.5시간의 로그를 비교했습니다. 8코어 CPU 사용률은 **Python 73.5% → 초기 Rust 34.6% → 최적화 후 21.3%**였습니다. 날짜와 주행 조건이 다른 여러 빌드의 결과입니다.

신호등 인식은 초기 Rust 버전에서 오히려 CPU를 더 썼습니다. 처리 루프를 분석한 뒤 이미지 버퍼를 재사용하고 필요한 영역만 변환하도록 바꿨습니다. 카메라 타임스탬프에 맞춰 처리할 프레임도 골랐습니다. 이 프로세스의 CPU 사용률은 코어 한 개 기준 **51.6%에서 28.6%**로 줄었습니다.

</details>

<details>
<summary><strong>简体中文</strong> · 我如何优化系统性能</summary>

我分析现代汽车的 CAN-FD 信号，并优化 CarrotPilot 的运行效率。我用 Vibe Coding 快速验证想法，再亲自分析实车日志，判断哪些计算可以省去、哪些处理频率必须保持。

我对比了同一辆 IONIQ 5 PE 上约 34.5 小时的日志。八核 CPU 占用率从 **Python 版的 73.5% 降至早期 Rust 版的 34.6%，进一步优化后降至 21.3%**。这些数据来自不同日期、路况和构建版本。

红绿灯识别进程在刚迁移到 Rust 时反而更耗 CPU。我分析了处理循环，复用图像缓冲区，只转换必要的图像区域，并根据相机时间戳选帧。按单个 CPU 核心计算，这个进程的占用率从 **51.6% 降至 28.6%**。

</details>

### Tools

- **[Carrot Web](https://demopilot.joongyu.co.kr/)** runs the settings UI and server in your browser. [Source](https://github.com/joongyu01/Pilot_Demo)
- **[Cluster Studio](https://github.com/joongyu01/cluster)** replays CAN frames on a simulated instrument cluster.
- **[Log Downloader](https://github.com/joongyu01/openpilot-log-downloader)** saves clips and logs by time range on Windows.

[Projects](https://www.joongyu.co.kr/) · [BLE OBD diagnostics](https://github.com/ajouatom/openpilot/pull/653) · [Telegram](https://t.me/joongyu01)

### CAN-FD analysis

On an IONIQ 5 PE, the blind-spot flag disappeared when the turn signal came on. I traced it to a two-bit value decoded as one bit. [Merged fix](https://github.com/ajouatom/openpilot/pull/523)

<table>
<tr><th width="50%">Cabana · Signal traces</th><th width="50%">SavvyCAN · Bit inspection</th></tr>
<tr>
<td><a href="assets/cabana-signal-analysis.png"><img src="assets/cabana-signal-analysis.png" width="440" alt="CAN-FD signals and recorded frames in Cabana"></a></td>
<td><a href="assets/savvycan-byte-analysis.png"><img src="assets/savvycan-byte-analysis.png" width="440" alt="Individual CAN frame bits and bytes in SavvyCAN"></a></td>
</tr>
</table>

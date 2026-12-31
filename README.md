# Joongyu

### 2012 · Visual Basic 6

I built tools in Visual Basic 6 to control multiple PCs from a single console. Back then, I studied networks and operating systems from an attacker’s perspective. I also studied how distributed denial-of-service (DDoS) attacks work. I no longer develop or research attack tools or techniques. I still trace problems I see on screen back to individual packets.

### Today · Automotive & Systems Engineering

I reverse engineer **Hyundai CAN-FD** signals and optimize [CarrotPilot](https://github.com/ajouatom/openpilot) on comma devices. I use **Claude Code** and **OpenAI Codex** to prototype changes.

I design the system and use CPU profiles to find bottlenecks. Then I replay driving logs to check whether each change reduces CPU load while preserving message rates.

<p>
  <strong>Development environment</strong><br>
  <img src="assets/ai-plans.svg" alt="Claude Ultra · ChatGPT Pro 500">
  <img src="assets/languages.svg" alt="Rust · Python · C++">
</p>

<details>
<summary>🇰🇷 <strong>한국어로 읽기</strong></summary>

#### 2012년 · Visual Basic 6

여러 PC를 하나의 콘솔에서 제어하는 도구를 직접 만들며 공격자의 관점에서 네트워크와 운영체제를 파고들었습니다. 분산 서비스 거부(DDoS) 공격의 원리도 함께 연구했습니다. 지금은 공격 관련 개발과 연구를 하지 않습니다. 화면에 이상이 보이면 원인을 찾아 패킷 하나까지 거슬러 올라가는 습관은 지금도 남아 있습니다.

#### 현재 · 차량 통신과 시스템 최적화

**현대차 CAN-FD** 신호를 분석하고 comma 기기에서 [CarrotPilot](https://github.com/ajouatom/openpilot)을 최적화합니다. **Claude Code**와 **OpenAI Codex**로 아이디어를 빠르게 구현해 봅니다.

시스템 구조는 직접 설계하고 CPU 프로파일링으로 병목을 찾습니다. 이어서 실제 주행 로그를 재생해 메시지 발행 주기를 유지하면서 CPU 사용률이 줄었는지 확인합니다.

<p>
  <strong>개발 환경</strong><br>
  <img src="assets/ai-plans.svg" alt="Claude Ultra · ChatGPT Pro 500">
  <img src="assets/languages.svg" alt="Rust · Python · C++">
</p>

</details>

<details>
<summary>🇨🇳 <strong>简体中文</strong></summary>

#### 2012 年 · Visual Basic 6

我曾用 Visual Basic 6 编写能在一个控制台上同时控制多台电脑的工具，从攻击者的角度研究网络和操作系统。当时我还研究了分布式拒绝服务（DDoS）攻击的原理。现在我已不再从事与攻击相关的开发和研究。至今我还保留着一个习惯，遇到屏幕上的异常，就一路追查到具体的数据包。

#### 现在 · 车辆通信与系统优化

我对现代汽车的 **CAN-FD** 信号进行逆向分析，优化 [CarrotPilot](https://github.com/ajouatom/openpilot) 在 comma 设备上的运行效率。我用 **Claude Code** 和 **OpenAI Codex** 快速构建原型。

我亲自设计系统架构，通过 CPU 性能分析定位瓶颈，再回放实车日志，验证每次改动能否在保持消息发布频率的同时降低 CPU 占用率。

<p>
  <strong>开发环境</strong><br>
  <img src="assets/ai-plans.svg" alt="Claude Ultra · ChatGPT Pro 500">
  <img src="assets/languages.svg" alt="Rust · Python · C++">
</p>

</details>

### [openpilot-optimized](https://github.com/joongyu01/openpilot-optimized) · Rust

<p>
<picture>
  <source media="(max-width: 560px)" srcset="assets/cpu-mobile.svg">
  <img src="assets/cpu.svg" alt="Eight-core CPU utilization across CarrotPilot builds. Python 73.5%, early Rust 34.6%, optimized Rust 21.3%.">
</picture>
</p>

Across **34.5 hours** of logs from one IONIQ 5 PE, early Rust builds averaged **53% less CPU** than Python. After further optimization, the reduction reached **71%**. These figures compare different trips and include changes to algorithms and scheduling.

[Measurements](https://github.com/joongyu01/openpilot-optimized/blob/carrot-wip-optimized/docs/optimized/measurements.md) · [Architecture](https://github.com/joongyu01/openpilot-optimized/blob/carrot-wip-optimized/rust/README.md) · [Commit history](https://github.com/joongyu01/openpilot-optimized/blob/carrot-wip-optimized/docs/optimized/history.md)

### Development journal

<details>
<summary><strong>한국어</strong> · 개발 이력과 최적화 사례 5편</summary>

[최적화 사례집 5편 읽기](https://github.com/joongyu01/openpilot-optimized/blob/carrot-wip-optimized/docs/optimized/cases-ko.md)

#### 2026년 9월　주행 기록에서 시작한 분석

- **사각지대 경고가 깜빡이를 켜면 사라졌습니다.** 아이오닉 5 PE 주행 로그에서 값이 2인 71건 모두 경고가 꺼졌습니다. 두 비트짜리 신호를 한 비트로 읽고 있었습니다. DBC를 고치고 기존 값 0과 1도 다시 확인했습니다. [원본에 병합된 수정 #523](https://github.com/ajouatom/openpilot/pull/523)
- **운전대 버튼 입력이 사라지는 경로를 찾았습니다.** Cap’n Proto 목록을 자기 자신에 다시 대입할 때 복사 전에 원본이 비워졌습니다. Python 목록에서 먼저 걸러 한 번만 대입하고 [회귀 테스트](https://github.com/ajouatom/openpilot/commit/fe135cd1ea0fa075862a71dd649392a833350fd4)를 추가했습니다.
- **문제를 다시 볼 도구를 만들었습니다.** [Windows 로그 다운로더](https://github.com/joongyu01/openpilot-log-downloader/commit/71599a1f9bbcd9dc1673ef44b6e68be5312b8c46)에 영상과 레이더 기록을 함께 보는 기능을 넣었습니다. [Carrot Web 데모](https://github.com/joongyu01/Pilot_Demo/commit/15f7e97fdf6c941ee2b5ac8e89a2fa82c802807b)는 Pyodide로 서버까지 브라우저 안에서 실행합니다.

#### 10월　레이더와 순정 계기판

- **옆 차를 앞차로 본 두 장면을 추적했습니다.** 앞쪽과 모서리 레이더는 물체가 주행 경로 옆에 있다고 기록했는데, 대체 처리 과정에서 가로 위치가 0으로 바뀌었습니다. 개발 브랜치에서 [대상을 고르는 조건](https://github.com/ajouatom/openpilot/commit/67591b8dbdc35fda3f7ded091a47468da8ddbe44)을 수정했습니다.
- **차선 표시를 계기판에서 대조했습니다.** [흰 점선과 초록 점선](https://github.com/ajouatom/openpilot/commit/5eb4e65c7556d02b3256dfb9e99dcde74707f4e5)을 확인하고 [네 종류의 CAN 메시지](https://github.com/ajouatom/openpilot/commit/ea9b65d74b7a03f57a58f62e45ad85bc8d6fb94d)로 시험 범위를 넓혔습니다. 영상에서 관찰한 [245개 항목을 시뮬레이터로 구현](https://github.com/joongyu01/cluster/commit/458f0cfd519ca62a93c7dae125d0e4f6e42a9877)해 [DBC 조작과 로그 재생](https://github.com/joongyu01/cluster/commit/b8fe9d681ac452aef8e85d3f80453ec42922a48d), [웹 데모 설정 미리보기](https://github.com/joongyu01/cluster/commit/5db3a46eea338a9f7c263ab597d18a27b60dbb80)를 연결했습니다.

#### 11월　차종을 넓히며 찾은 병목

- **비 오는 정체 구간의 통신 경고를 분석했습니다.** 아이오닉 9 로그에서 CAN은 정상이었지만 레이더 상태 메시지의 발행 빈도 중앙값이 16.6 Hz까지 낮아졌습니다. 다른 7대의 39개 구간과 비교하고 PC에서 재현해 끼어들기 판단 연산을 추적했습니다. [부하 조절 제안 #582](https://github.com/ajouatom/openpilot/pull/582)은 병합되지 않고 종료됐습니다.
- **차종별로 검증 근거를 남겼습니다.** [방향지시등 차종표](https://github.com/joongyu01/carrotdev/commit/d35bd3b2575a1928e61129e2741cd14bb77ecd3b)에서 각 칸을 누르면 관찰 근거와 시험 조건, 확인할 항목을 볼 수 있게 했습니다.

#### 12월　진단에서 성능 측정까지

- **버튼을 놓는 시각과 차량의 응답 시각을 맞춰 봤습니다.** 차간거리 버튼 기록 15건에서 순정 카메라가 64~90 ms 뒤에야 값을 바꿨습니다. [이전 값을 다시 읽던 동작](https://github.com/ajouatom/openpilot/commit/08a12dedbfc67474db6c7baca26f30ea9f90e988)을 수정했습니다. [BLE OBD 진단](https://github.com/ajouatom/openpilot/commit/57b7b4228944582123d34b67a2a53fe44663e925)도 읽기 전용으로 연결했습니다. 두 작업 모두 [#653](https://github.com/ajouatom/openpilot/pull/653)에 병합됐습니다.
- **전원이 끊겨도 GPS 보정값이 남도록** [저장 주기](https://github.com/ajouatom/openpilot/commit/1392c4c8316910f62a30803f121d72caf196a99e)를 바꿨습니다. 이어서 [코어별 CPU와 GPU 사용률 표시](https://github.com/ajouatom/openpilot/commit/0a7e6682bd6dcf6071b9aab0e25804143c803662)를 만들고, [USB KVM](https://github.com/joongyu01/kvm/commit/59a1de7434dafa72157ff2f3af9cfea6964a7eaa)에서는 올바른 캡처 장치에서 새 화면을 받았는지 확인하도록 했습니다.
- **Rust 이식 후에도 남은 비용을 추적했습니다.** 신호등 인식의 CPU 사용률은 초기 이식 직후 한 코어 기준 50.2%에서 51.6%로 오히려 늘었습니다. 색 변환 범위와 프레임 선택 방식을 손본 뒤 최적화 빌드에서는 28.6%였습니다. [최적화 사례 5편](https://github.com/joongyu01/openpilot-optimized/blob/carrot-wip-optimized/docs/optimized/cases-ko.md)

아이오닉 5 PE 한 대의 [34.5시간 기록](https://github.com/joongyu01/openpilot-optimized/blob/carrot-wip-optimized/docs/optimized/measurements.md)에서 8코어 전체 CPU 사용률은 **Python 73.5% → 초기 Rust 34.6% → 최적화 후 21.3%**였습니다. 주행 조건이 다른 빌드 간 비교이며 알고리즘 변경의 효과도 포함합니다. 차량 상태와 주행 모델 출력의 발행 빈도 중앙값은 각각 100 Hz와 20 Hz를 유지했습니다.

</details>

<details>
<summary><strong>English</strong> · Development log and 5 case studies</summary>

[Read the five optimization case studies](https://github.com/joongyu01/openpilot-optimized/blob/carrot-wip-optimized/docs/optimized/cases-en.md)

#### September 2026　Following the evidence in driving logs

- **Blind-spot warning.** On an IONIQ 5 PE the flag went false in all 71 logged occurrences of value 2. The DBC defined a two-bit signal as one bit. I corrected the width and rechecked values 0 and 1. [Merged fix #523](https://github.com/ajouatom/openpilot/pull/523)
- **Lost steering-wheel inputs.** Reassigning a Cap’n Proto list to itself cleared it before copying. I filtered the Python list before a single assignment and added a [regression test](https://github.com/ajouatom/openpilot/commit/fe135cd1ea0fa075862a71dd649392a833350fd4).
- **Tools for replay.** I added video and radar review to my [Windows log downloader](https://github.com/joongyu01/openpilot-log-downloader/commit/71599a1f9bbcd9dc1673ef44b6e68be5312b8c46). I used Pyodide to run the [Carrot Web demo](https://github.com/joongyu01/Pilot_Demo/commit/15f7e97fdf6c941ee2b5ac8e89a2fa82c802807b), including its server, in a browser.

#### October　Radar tracks and instrument clusters

- **An adjacent car became the lead.** In two incidents the radar tracks placed the object beside our path. A fallback had reset its lateral position to zero. I changed [target selection](https://github.com/ajouatom/openpilot/commit/67591b8dbdc35fda3f7ded091a47468da8ddbe44) on the development branch.
- **From signal to display.** I matched [white and green dashed lines](https://github.com/ajouatom/openpilot/commit/5eb4e65c7556d02b3256dfb9e99dcde74707f4e5) on the stock display, extended tests to [four CAN messages](https://github.com/ajouatom/openpilot/commit/ea9b65d74b7a03f57a58f62e45ad85bc8d6fb94d) and built a simulator with [245 observed entries](https://github.com/joongyu01/cluster/commit/458f0cfd519ca62a93c7dae125d0e4f6e42a9877). I connected [DBC controls and log replay](https://github.com/joongyu01/cluster/commit/b8fe9d681ac452aef8e85d3f80453ec42922a48d) to a [preview of demo settings](https://github.com/joongyu01/cluster/commit/5db3a46eea338a9f7c263ab597d18a27b60dbb80).

#### November　Comparing across vehicles

- **Communication warnings in rainy traffic.** CAN was healthy, yet median radar publication fell to 16.6 Hz on an IONIQ 9. I compared 39 segments from seven other cars and reproduced the extra cut-in processing cost on a PC. The [load-shedding proposal #582](https://github.com/ajouatom/openpilot/pull/582) closed without merging.
- **Reproducible checks.** I built a [turn-signal compatibility matrix](https://github.com/joongyu01/carrotdev/commit/d35bd3b2575a1928e61129e2741cd14bb77ecd3b) with evidence, prerequisites and test steps for each cell.

#### December　Diagnostics and performance

- **A timing mismatch.** Across 15 gap-button presses, the stock camera changed its value 64–90 ms after release. I fixed the [stale read](https://github.com/ajouatom/openpilot/commit/08a12dedbfc67474db6c7baca26f30ea9f90e988) and added [read-only BLE OBD diagnostics](https://github.com/ajouatom/openpilot/commit/57b7b4228944582123d34b67a2a53fe44663e925). Both landed in [#653](https://github.com/ajouatom/openpilot/pull/653).
- **Observability.** I changed [GPS calibration persistence](https://github.com/ajouatom/openpilot/commit/1392c4c8316910f62a30803f121d72caf196a99e) to handle power loss and added [per-core CPU and GPU indicators](https://github.com/ajouatom/openpilot/commit/0a7e6682bd6dcf6071b9aab0e25804143c803662). For my [USB KVM](https://github.com/joongyu01/kvm/commit/59a1de7434dafa72157ff2f3af9cfea6964a7eaa), I added checks for the capture device and freshness of the captured frame.
- **After the Rust port.** Traffic light detection initially went from 50.2% to 51.6% of one core. I revisited color conversion and frame selection. Optimized builds averaged 28.6%. [Five optimization cases](https://github.com/joongyu01/openpilot-optimized/blob/carrot-wip-optimized/docs/optimized/cases-en.md)

Across [34.5 hours of logs](https://github.com/joongyu01/openpilot-optimized/blob/carrot-wip-optimized/docs/optimized/measurements.md) on one IONIQ 5 PE, eight-core CPU utilization fell from **73.5% on Python to 34.6% on early Rust and 21.3% after optimization**. The builds ran on different trips and included algorithm changes. Median message rates held at 100 Hz for vehicle state and 20 Hz for driving model output.

</details>

<details>
<summary><strong>简体中文</strong> · 开发记录与五个优化案例</summary>

[阅读五个性能优化案例](https://github.com/joongyu01/openpilot-optimized/blob/carrot-wip-optimized/docs/optimized/cases-zh.md)

#### 2026 年 9 月　从实车日志找线索

- **打转向灯时，盲区提示消失了。** 在 IONIQ 5 PE 的日志里，信号值为 2 的 71 次记录都被判成无车。DBC 用一位读取了两位信号。我修正了位宽，并复查了值为 0 和 1 的情况。[已合并的修复 #523](https://github.com/ajouatom/openpilot/pull/523)
- **方向盘按键事件丢失。** Cap’n Proto 列表赋给自身时，复制之前就清空了源数据。我先过滤 Python 列表，再一次性赋值，并补充了[回归测试](https://github.com/ajouatom/openpilot/commit/fe135cd1ea0fa075862a71dd649392a833350fd4)。
- **为复现问题做工具。** 我为 [Windows 日志下载器](https://github.com/joongyu01/openpilot-log-downloader/commit/71599a1f9bbcd9dc1673ef44b6e68be5312b8c46)增加了录像和雷达数据对照功能，还用 Pyodide 在浏览器里运行 [Carrot Web 演示版](https://github.com/joongyu01/Pilot_Demo/commit/15f7e97fdf6c941ee2b5ac8e89a2fa82c802807b)及其服务器。

#### 10 月　雷达目标与原车仪表

- **邻车被识别为前车。** 两次事件中，前雷达和角雷达都把目标定位在行驶路径旁，备用逻辑却把横向位置重置为零。我在开发分支修正了[目标选择条件](https://github.com/ajouatom/openpilot/commit/67591b8dbdc35fda3f7ded091a47468da8ddbe44)。
- **把信号对应到仪表显示。** 我核对了原车仪表上的[白色和绿色虚线](https://github.com/ajouatom/openpilot/commit/5eb4e65c7556d02b3256dfb9e99dcde74707f4e5)，将测试扩展到[四种 CAN 消息](https://github.com/ajouatom/openpilot/commit/ea9b65d74b7a03f57a58f62e45ad85bc8d6fb94d)，并把视频中观察到的 [245 个项目做成模拟器](https://github.com/joongyu01/cluster/commit/458f0cfd519ca62a93c7dae125d0e4f6e42a9877)，加入 [DBC 调节与日志回放](https://github.com/joongyu01/cluster/commit/b8fe9d681ac452aef8e85d3f80453ec42922a48d)，再接入[网页设置预览](https://github.com/joongyu01/cluster/commit/5db3a46eea338a9f7c263ab597d18a27b60dbb80)。

#### 11 月　跨车型验证

- **雨天拥堵中的通信警告。** IONIQ 9 的 CAN 通信正常，但雷达状态发布频率的中位数降至 16.6 Hz。我对比了其他七辆车的 39 个片段，在 PC 上复现了车辆切入检测的额外计算开销。[负载调节提案 #582](https://github.com/ajouatom/openpilot/pull/582)已关闭，未合并。
- **保留测试依据。** 我制作了[转向灯兼容性表](https://github.com/joongyu01/carrotdev/commit/d35bd3b2575a1928e61129e2741cd14bb77ecd3b)。点击单元格就能查看证据、前提条件和测试步骤。

#### 12 月　诊断与性能优化

- **车距按键时序。** 在 15 次按键记录中，原车相机要等按键松开 64 至 90 ms 后才更新数值。我修复了[读到旧值的问题](https://github.com/ajouatom/openpilot/commit/08a12dedbfc67474db6c7baca26f30ea9f90e988)，并接入[只读蓝牙 OBD 诊断](https://github.com/ajouatom/openpilot/commit/57b7b4228944582123d34b67a2a53fe44663e925)。两项改动均随 [#653](https://github.com/ajouatom/openpilot/pull/653) 合并。
- **持续观测。** 为防止断电丢失数据，我调整了 [GPS 校准值保存周期](https://github.com/ajouatom/openpilot/commit/1392c4c8316910f62a30803f121d72caf196a99e)，增加了[各核心 CPU 与 GPU 占用率显示](https://github.com/ajouatom/openpilot/commit/0a7e6682bd6dcf6071b9aab0e25804143c803662)，还为 [USB KVM](https://github.com/joongyu01/kvm/commit/59a1de7434dafa72157ff2f3af9cfea6964a7eaa)加入了采集设备与画面时效性检查。
- **迁移到 Rust 之后。** 红绿灯识别进程的单核占用率起初从 50.2% 升到了 51.6%。我重新检查颜色转换范围和选帧方式，优化版的平均值为 28.6%。[五个性能优化案例](https://github.com/joongyu01/openpilot-optimized/blob/carrot-wip-optimized/docs/optimized/cases-zh.md)

我对比了同一辆 IONIQ 5 PE 的 [34.5 小时日志](https://github.com/joongyu01/openpilot-optimized/blob/carrot-wip-optimized/docs/optimized/measurements.md)。八核 CPU 占用率从 **Python 版的 73.5% 降至早期 Rust 版的 34.6%，进一步优化后降至 21.3%**。各版本的行驶条件不同，结果也包含算法调整的影响。车辆状态和驾驶模型输出的发布频率中位数分别保持在 100 Hz 和 20 Hz。

</details>

### Other systems I've built

I keep many projects private to avoid revealing where I work. Here are three examples with identifying details left out.

- **AI answer verification.** I checked each paragraph’s citations against the original text and made the system withhold a conclusion when independent reviews disagreed.
- **Document rendering.** I detected page breaks within paragraphs by checking each line and added a notice when the renderer substituted a font.
- **Data collection.** I validated data collected in batches and kept the last verified version whenever a batch was missing.

<details>
<summary><strong>한국어</strong> · 그 밖에 개발한 시스템</summary>

소속이 드러나지 않도록 많은 프로젝트를 비공개로 관리하고 있습니다. 그중 세 가지는 구현 방식만 간략히 소개합니다.

- **AI 답변 검증**　문단별 인용문을 원문과 대조하고, 독립적인 검토 결과가 엇갈리면 결론을 보류하도록 만들었습니다.
- **문서 렌더링**　문단 중간에서 페이지가 바뀌는 지점을 줄 단위로 찾고, 글꼴 대체가 일어나면 표시하도록 했습니다.
- **데이터 수집**　여러 부분으로 나눠 받은 데이터를 검증하고, 일부가 빠지면 마지막 정상본을 유지하도록 설계했습니다.

</details>

<details>
<summary><strong>简体中文</strong> · 我开发的其他系统</summary>

为了避免透露工作单位的信息，我将许多项目设为私有。这里仅介绍其中三个项目的实现思路。

- **AI 回答核验**　我让系统逐段核对引文与原文，若独立复核的结果不一致，就暂不下结论。
- **文档渲染**　我逐行检测段落内部的分页位置，并在渲染时发生字体替换的情况下提示用户。
- **数据采集**　我对分批采集的数据进行校验。只要有部分数据缺失，系统就保留上一次通过校验的版本。

</details>

### Tools

<a href="https://www.joongyu.co.kr/cluster/"><img src="assets/cluster-hda.png" width="736" alt="Cluster Studio simulation of the Hyundai highway driving display with lane markings and the lead vehicle"></a>

- **[Cluster Studio](https://www.joongyu.co.kr/cluster/)** replays CAN frames on a simulated instrument cluster. [Source](https://github.com/joongyu01/cluster)
- **[Carrot Web](https://demopilot.joongyu.co.kr/)** runs the settings UI and server in your browser. [Source](https://github.com/joongyu01/Pilot_Demo)
- **[Log Downloader](https://github.com/joongyu01/openpilot-log-downloader)** lets you review video alongside radar tracks on Windows.
- **[USB KVM](https://github.com/joongyu01/kvm)** pairs HDMI capture with a CH9329 keyboard and mouse interface.

[Projects](https://www.joongyu.co.kr/) · [BLE OBD diagnostics](https://github.com/ajouatom/openpilot/pull/653) · [Telegram](https://t.me/joongyu01)

### CAN-FD analysis

The IONIQ 5 PE blind-spot flag vanished when I signaled. The decoder read only one bit of a two-bit value. [Merged fix](https://github.com/ajouatom/openpilot/pull/523)

<table>
<tr><th width="50%">Cabana · Signal traces</th><th width="50%">SavvyCAN · Bit inspection</th></tr>
<tr>
<td><a href="assets/cabana-signal-analysis.png"><img src="assets/cabana-signal-analysis.png" width="440" alt="CAN-FD signals and recorded frames in Cabana"></a></td>
<td><a href="assets/savvycan-byte-analysis.png"><img src="assets/savvycan-byte-analysis.png" width="440" alt="Individual CAN frame bits and bytes in SavvyCAN"></a></td>
</tr>
</table>

# RoboCore Inspect — 机器人自主巡检系统项目规划

> 版本：v1.0（规划稿）  
> 主线：机器人 C++ 软件工程  
> 技术栈：Ubuntu 24.04 / WSL2、ROS 2 Jazzy、C++17、CMake / colcon、Gazebo Harmonic、Nav2、RViz2  
> 扩展方向：OpenCV、ONNX Runtime、Linux 性能分析

## 1. 项目定位与目标

**RoboCore Inspect** 是一套基于 ROS 2 的自主巡检机器人软件系统。以模拟工业厂房/变电站为场景，让一台差速移动机器人按照预设巡检计划，依次导航到设备点位、采集设备状态、检测异常、处理失败，并生成巡检结果。

### 1.1 核心目标

1. **业务闭环**：从任务下发到导航、巡检、告警、返航和结果输出，形成可演示的完整流程。
2. **机器人能力**：掌握 ROS 2 节点通信、Action、Executor、TF2、Nav2 和 Gazebo 的工程集成。
3. **C++ 工程能力**：通过任务状态机、接口抽象、异步回调、生命周期管理、错误恢复和自动化测试，构建可维护的软件。
4. **可靠性**：支持导航失败、巡检超时、任务取消等异常路径，不因单点故障无限等待。
5. **可扩展性**：模拟导航可替换为 Nav2，模拟传感器可替换为摄像头/真实设备；后期加入视觉与 AI 推理。

### 1.2 明确不做的事情（MVP 范围外）

- 不从零编写 SLAM、路径规划或底盘控制算法；优先集成成熟的 Nav2。
- 不开发复杂 Web 数据中台或大规模工业通信协议栈。
- 不要求真实机器人硬件、AI 模型训练或 GPU 推理。
- 不把 Gazebo 场景美术和机器人模型精细制作作为主要学习目标。

## 2. 最终目标效果（MVP）

### 2.1 演示场景

模拟厂房设置四个巡检点：

| 巡检点 | 设备/任务 | 示例结果 |
|---|---|---|
| A | 设备温度检查 | 正常 |
| B | 设备温度检查 | 超阈值，触发告警 |
| C | 设备状态检查 | 导航失败一次，重试后成功；也可注入连续失败测试跳过策略 |
| D | 设备状态检查 | 正常 |

**演示流程：**

1. 启动 ROS 2 系统、Gazebo 仿真和 RViz2。
2. 加载 A → B → C → D 四个预设点位，下发巡检任务。
3. 机器人自动导航至 A 点，采集模拟设备数据。
4. 机器人到 B 点发现异常，记录告警和巡检结果。
5. C 点触发一次可控导航失败，系统按策略重试；达到重试上限时记录失败并跳过。
6. 继续执行剩余点位，最后返回起点。
7. 输出任务状态、各点位结果、告警、失败原因和总耗时。
8. 可在任务中途取消，并观察安全、可预期的状态收敛。

### 2.2 巡检流程图

```mermaid
flowchart TD
    A[启动系统] --> B[加载巡检计划]
    B --> C[接收任务]
    C --> D[导航至当前巡检点]
    D --> E{导航成功?}
    E -- 否 --> F{未超过重试上限?}
    F -- 是 --> G[记录失败并重试]
    G --> D
    F -- 否 --> H[记录点位失败并跳过]
    E -- 是 --> I[采集设备状态]
    I --> J{采集成功?}
    J -- 否 --> K[记录采集超时/失败]
    J -- 是 --> L{状态异常?}
    L -- 是 --> M[生成告警事件]
    L -- 否 --> N[记录正常结果]
    M --> O{还有巡检点?}
    N --> O
    K --> O
    H --> O
    O -- 是 --> P[选择下一点]
    P --> D
    O -- 否 --> Q[导航返回起点]
    Q --> R[汇总结果与任务状态]
    R --> S[任务结束]
```

> 任务取消、全局失败和返航失败是独立异常路径，具体状态转换由任务管理器处理；上述图侧重主业务流程。

### 2.3 MVP 验收标准

- [ ] Gazebo 中机器人能在预设场景完成四点巡检并尝试返航。
- [ ] Nav2 通过 Action 接收目标并返回成功/失败结果。
- [ ] 任务管理器显示当前点位、任务状态、进度和执行结果。
- [ ] 模拟设备可产生正常、异常、超时三类数据结果。
- [ ] 导航失败支持有限次重试；达到上限后按策略跳过或终止。
- [ ] 支持任务取消，能取消尚未完成的导航目标。
- [ ] 所有等待均有超时策略，任务不会无限卡住。
- [ ] 能输出结构化巡检结果（初期终端/JSON，后期可持久化）。
- [ ] 关键状态转换和异常处理具有可重复的测试。

## 3. 系统整体架构

```mermaid
flowchart TB
    U[任务发起者 / ROS 2 CLI] --> IM[巡检任务管理器<br/>robocore_inspection]
    IM -->|导航请求 / 结果| NA[导航适配层<br/>robocore_navigation]
    IM -->|巡检请求 / 结果| SE[设备与传感器模块<br/>robocore_sensors]
    IM -->|状态 / 事件| RE[任务结果与告警<br/>MVP 内置于 inspection]
    NA -->|NavigateToPose Action| NAV2[Nav2]
    NAV2 --> GZ[Gazebo 仿真机器人]
    GZ -->|里程计 / LiDAR / TF| NAV2
    SE -->|模拟温度 / 设备状态| IM
    IF[robocore_interfaces<br/>msg / srv / action] -.接口定义.-> IM
    IF -.接口定义.-> NA
    IF -.接口定义.-> SE
    BR[robocore_bringup<br/>Launch / YAML] -.启动和配置.-> IM
    BR -.启动和配置.-> NA
    BR -.启动和配置.-> SE
    BR -.启动和配置.-> NAV2
    SIM[robocore_simulation<br/>场景 / 机器人配置] -.提供仿真资源.-> GZ
```

**架构原则：**

- `robocore_inspection` 只负责业务流程与状态，不直接操作 Gazebo。
- `robocore_navigation` 屏蔽导航实现细节，前期用 Mock，后期接 Nav2。
- `robocore_sensors` 独立提供设备状态，允许模拟异常与超时。
- `robocore_interfaces` 统一定义跨模块的 ROS 2 数据契约。
- `robocore_bringup` 负责启动与配置，不承担运行时业务数据转发。

## 4. 模块清单与职责

| 模块 / Package | 主要职责 | 核心技术 | 优先级 |
|---|---|---|---|
| `robocore_interfaces` | 定义任务状态、巡检结果、告警消息及任务 Action | ROS 2 msg / action | P0 |
| `robocore_sensors` | 模拟设备温度和状态，提供采样、异常、超时场景 | rclcpp、Publisher、Timer、参数 | P0 |
| `robocore_inspection` | 点位编排、任务状态机、任务取消、超时、重试、结果汇总 | C++17、状态机、异步回调 | **P0 核心** |
| `robocore_navigation` | 统一导航接口、Mock 导航、Nav2 Action Client | rclcpp_action、Nav2 | **P0 核心** |
| `robocore_bringup` | Launch、YAML 参数、节点组合启动 | ROS 2 Launch | P0 |
| `robocore_simulation` | Gazebo 场景、机器人模型及传感器配置 | Gazebo、URDF/SDF | P1 |
| `robocore_vision`（扩展） | 摄像头图像、指示灯和仪表识别 | OpenCV | P2 |
| `robocore_inference`（扩展） | ONNX 模型加载、异步推理、延迟统计 | ONNX Runtime、C++ 并发 | P2 |
| `robocore_reporting`（扩展） | 持久化报告、告警查询、证据管理 | JSON / SQLite | P2 |

### 4.1 任务管理器（核心）

负责维护任务状态与巡检进度：

- 创建、开始、取消巡检任务。
- 按顺序执行巡检点。
- 等待导航结果并进入采集阶段。
- 处理失败重试、超时、跳过与返航。
- 汇总每个点位的结果、错误原因和任务耗时。
- 避免过期回调误修改新任务状态。

### 4.2 导航模块（核心）

- 对外提供统一的异步导航请求与取消能力。
- 第一版：`MockNavigationClient`，不依赖 Gazebo 即可验证任务流程。
- 第二版：`Nav2NavigationClient`，通过 `NavigateToPose` Action 与 Nav2 交互。
- 统一上报成功、失败、取消和超时等结果。

### 4.3 传感器与设备状态模块

- 发布模拟温度与设备状态。
- 支持可配置采样周期和异常阈值。
- 支持故障注入：超温、无响应、异常状态。
- 为任务管理器提供明确的巡检结果，不直接决定导航流程。

### 4.4 仿真与导航集成

- 采用差速移动机器人和预设厂房地图。
- 运行 Gazebo、机器人传感器与 TF 链。
- 使用 Nav2 完成定位、路径规划与导航目标执行。
- 使用 RViz2 查看地图、机器人位姿、目标点和路径。

## 5. 模块依赖图

下图主要表示**构建/接口依赖方向**，并非所有 ROS 2 Topic 的运行时通信关系。

```mermaid
flowchart LR
    IF[robocore_interfaces]
    S[robocore_sensors] --> IF
    N[robocore_navigation] --> IF
    I[robocore_inspection] --> IF
    I --> N
    I --> S
    N --> NAV[Nav2 / rclcpp_action]
    B[robocore_bringup] -.运行配置.-> I
    B -.运行配置.-> N
    B -.运行配置.-> S
    B -.运行配置.-> SIM[robocore_simulation]
    SIM --> G[Gazebo]
```

> 这里 `inspection → navigation/sensors` 表示逻辑上的服务契约或接口使用；实际 ROS 2 跨进程节点可以通过消息和 Action 解耦，不要求在 CMake 中直接链接对方可执行程序。

## 6. 巡检任务状态机

初版状态：`IDLE`、`NAVIGATING`、`INSPECTING`、`RETRYING`、`RETURNING`、`COMPLETED`、`FAILED`、`CANCELLED`。

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> NAVIGATING: StartTask
    NAVIGATING --> INSPECTING: 到达点位
    NAVIGATING --> RETRYING: 导航失败且可重试
    RETRYING --> NAVIGATING: 重新发起导航
    NAVIGATING --> NAVIGATING: 跳过失败点并前往下一点
    INSPECTING --> NAVIGATING: 还有巡检点
    INSPECTING --> RETURNING: 全部点位处理完
    NAVIGATING --> RETURNING: 无剩余点位
    RETURNING --> COMPLETED: 成功返航
    RETURNING --> FAILED: 返航失败且策略要求失败
    NAVIGATING --> FAILED: 致命错误
    INSPECTING --> FAILED: 致命错误
    NAVIGATING --> CANCELLED: CancelTask
    INSPECTING --> CANCELLED: CancelTask
    RETRYING --> CANCELLED: CancelTask
    RETURNING --> CANCELLED: CancelTask
    COMPLETED --> IDLE: 重置
    FAILED --> IDLE: 重置
    CANCELLED --> IDLE: 重置
```

**实现要求：** 不使用长时间阻塞的 `for` 循环等待导航；使用 Action/异步结果、定时器、有限重试次数与任务 ID 保证状态一致性。取消是一个需要等待底层确认的异步过程，不能仅改状态枚举就认为机器人已经停止。

## 7. ROS 2 Workspace 目录规划

```text
robocore_ws/
├── src/
│   ├── robocore_interfaces/       # 自定义 msg / action
│   ├── robocore_sensors/          # 模拟设备与传感器
│   ├── robocore_inspection/       # 巡检任务管理器
│   ├── robocore_navigation/       # Mock / Nav2 导航适配
│   ├── robocore_bringup/          # launch / config
│   ├── robocore_simulation/       # Gazebo / 机器人模型
│   ├── robocore_vision/           # [后期] OpenCV
│   └── robocore_inference/        # [后期] ONNX Runtime
├── build/                         # colcon 构建产物
├── install/                       # ROS 2 安装空间
└── log/                           # 构建日志
```

> 以上是目标结构。开发时按需逐个创建 Package，不一次性生成空目录。

## 8. 开发路线与里程碑

| 阶段 | 开发重点 | 可演示成果 | 粗略周期 |
|---|---|---|---|
| **阶段 1：ROS 2 通信基础** | C++ Node、Publisher/Subscriber、Timer、参数、Launch、测试 | 温度发布、异常监控与告警 | 1–2 周 |
| **阶段 2：任务状态机与 Mock 导航** | 巡检点、任务管理、Action/异步回调、取消、超时、重试 | 无 Gazebo 也能模拟完整四点巡检 | 2–3 周 |
| **阶段 3：Gazebo + Nav2** | 仿真机器人、地图/TF、Nav2 Action、导航适配 | 仿真机器人自动完成四点巡检和返航 | 3–5 周 |
| **阶段 4：可靠性与工程完善** | 故障注入、集成测试、结果报告、日志、性能定位 | 可复现的异常恢复演示和项目说明 | 2–3 周 |
| **后续扩展** | OpenCV、ONNX Runtime、推理流水线与性能优化 | 视觉巡检与端侧推理性能报告 | 视投入而定 |

**MVP 预计约 8–13 周**，仅为规划估算；WSL2 图形环境和 Gazebo/Nav2 集成可能影响进度。

## 9. 第一阶段任务拆解

**阶段目标：** 不依赖 Gazebo/Nav2，建立可运行、可测试的 ROS 2 C++ 数据链路。

```mermaid
flowchart LR
    P[TemperaturePublisher<br/>温度发布] -->|/inspection/temperature| M[TemperatureMonitor<br/>订阅与阈值判断]
    M -->|/inspection/alerts| A[Alert Listener<br/>告警查看]
    Y[YAML 参数] -.采样周期.-> P
    Y -.告警阈值.-> M
    L[Launch] -.启动.-> P
    L -.启动.-> M
```

### 任务清单

- [ ] **T1** 创建 `robocore_sensors` Package，理解 `package.xml`、`CMakeLists.txt`、`colcon`。
- [ ] **T2** 实现 `TemperaturePublisher`，按固定周期发布温度。
- [ ] **T3** 实现 `TemperatureMonitor`，订阅数据并检测阈值。
- [ ] **T4** 引入 ROS 2 参数和 YAML 配置采样周期、告警阈值。
- [ ] **T5** 发布异常事件，验证正常、超限、恢复等状态。
- [ ] **T6** 编写 Launch 文件，一条命令启动两个节点。
- [ ] **T7** 编写基础测试，验证正常输入、异常输入、超时/节点停止行为。

### 阶段验收

1. `colcon build` 编译通过。
2. `ros2 topic list` 能看到温度和告警 Topic。
3. `ros2 topic echo` 能观察周期温度变化。
4. 超过阈值时能产生告警，恢复后状态符合设计。
5. YAML 参数修改后无需重新编译即可改变采样周期或阈值。
6. Launch 一键启动，测试可重复执行。

### 本阶段重点理解的知识

- `rclcpp::Node` 与普通 C++ 对象的关系。
- Publisher、Subscriber、Topic 和 QoS。
- `create_wall_timer()`、Lambda 回调、`rclcpp::spin()` 与 Executor。
- `shared_ptr`、对象生命周期、回调捕获风险。
- ROS 2 参数、Launch、CMake 与 colcon 的分工。

## 10. 求职展示目标

项目最终应能提供：

- **演示视频**：Gazebo/RViz2 中完整四点巡检、告警、导航重试和返航。
- **工程代码**：清晰的多 Package 结构、CMake、Launch、YAML 和 README。
- **架构说明**：任务状态机、ROS 2 通信接口、导航适配设计及关键取舍。
- **测试证据**：正常/失败/取消/超时等场景的测试结果。
- **性能证据（扩展）**：ROS 2 回调延迟、CPU/内存占用与优化前后对比。

**项目评价标准不是“用了多少技术名词”，而是能否解释为什么这样设计、如何处理失败、怎样验证行为正确，以及如何定位性能问题。**

---

## 11. 当前开发环境与下一步

- Windows + WSL2 / Ubuntu 24.04。
- ROS 2 Jazzy Desktop 已安装。
- VS Code Remote WSL 可正常连接。
- C++ 编译与 GDB 断点调试已验证。
- 工作空间：`~/robocore_ws`。

**下一步：** 开始阶段 1 / T1，创建 `robocore_sensors` Package；先理解生成的目录和构建机制，再亲手实现第一个 ROS 2 C++ Publisher。

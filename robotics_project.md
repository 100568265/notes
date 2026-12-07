# ROS2



## 1.创建package



**1. 先理解 Workspace 和 Package**

最终的工程结构大概是：

```
robocore_ws/                  # ROS2 工作空间
├── src/                      # 所有源码
│   └── robocore_sensors/     # 第一个功能包
│       ├── CMakeLists.txt
│       ├── package.xml
│       ├── include/
│       └── src/
├── build/                    # 编译中间文件
├── install/                  # 安装结果
└── log/                      # 构建日志
```

可以把 **Package 理解为一个独立的 CMake 软件模块**，它有自己的依赖、源代码和编译配置。

Workspace 则负责组织多个 Package，并通过 `colcon` 统一构建。



**2. 创建 Package**

```bash
source /opt/ros/jazzy/setup.bash

cd ~/robocore_ws/src

ros2 pkg create robocore_sensors \
    --build-type ament_cmake \
    --dependencies rclcpp std_msgs
```

这条命令做了三件事：

- 创建名为 `robocore_sensors` 的 ROS2 功能包。
- 使用 `ament_cmake` 作为构建类型。
- 声明依赖 `rclcpp` 和 `std_msgs`。

其中，`rclcpp` 是 ROS2 的 C++ 客户端库，`std_msgs` 提供常用的基础消息类型。





## 2.ROS2 Node

**1. ROS2 Node 到底是什么？**

在 ROS2 中，Node（节点）是一个具有独立逻辑职责的计算单元。

在 C++ 中，我们通常通过继承 `rclcpp::Node` 来创建节点：

```cpp
class TemperatureNode : public rclcpp::Node{
public:
    TemperatureNode() 
        : Node("temperature_node"){
    }
};
```

- `rclcpp::Node` 是 ROS2 提供的节点基类。
- `TemperatureNode` 是我们自己定义的 C++ 类。
- `Node("temperature_node")` 给节点指定名称。

**注意：一个 ROS2 Node 不等于一个 Linux 进程。** 多个 Node 可以运行在同一个进程中，也可以运行在不同进程中。



**2. Publisher 是什么？**

Publisher 是 ROS2 的消息发布接口。

```cpp
publisher_ = create_publisher<std_msgs::msg::Float32>(
    "/inspection/temperature",
    10
);
```

含义是：

| 参数                      | 作用                     |
| ------------------------- | ------------------------ |
| `std_msgs::msg::Float32`  | 消息类型                 |
| `/inspection/temperature` | Topic 名称               |
| `10`                      | QoS 的 KeepLast 历史深度 |



**3. Timer 是什么？**

我们希望每秒发布一次温度，而不是在 `while(true)` 中不停发送。

ROS2 提供了定时器：

```cpp
timer_ = create_wall_timer(
    std::chrono::seconds(1),
    [this]() {
        publish_temperature();
    }
);
```

这里的 Lambda 是一个回调函数。

当定时器就绪，并且 Executor 调度到它时，就会执行 `publish_temperature()`。

这也是 ROS2 编程中非常重要的思想：**事件驱动，而不是所有逻辑都靠手写循环。**



**4.Subscriber**

```cpp
subscription_ = create_subscription<std_msgs::msg::Float32>(
    "/inspection/temperature",
    10,
    [this](const std_msgs::msg::Float32::SharedPtr msg) {
        // 在这里判断温度
    }
);
```

这里的10是QoS 的 KeepLast 历史深度，代表订阅这边最多囤 10 条，新来的挤掉最旧的。



**代码示例：**

```cpp
// 发布者：
#include <memory>
#include "rclcpp/rclcpp.hpp"
#include <chrono>
#include "std_msgs/msg/float32.hpp"

class TemperatureNode : public rclcpp::Node{
public:
    TemperatureNode()
        : Node("temperature"){
            RCLCPP_INFO(get_logger(), "TemperatureNode started!");

            publisher_ = create_publisher<std_msgs::msg::Float32>(
                "/inspection/temperature",
                10
            );

            // Timer 负责确定回调什么时候可以执行，Executor 负责实际调度执行。
            timer_ = create_wall_timer(
                std::chrono::seconds(1),
                [this](){
                    std_msgs::msg::Float32 msg;
                    msg.data = temperature_;
                    publisher_->publish(msg);
                    temperature_ += 0.5f;
                }
            );
        }

private:
    rclcpp::TimerBase::SharedPtr timer_;
    float temperature_ = 25.0f;
    rclcpp::Publisher<std_msgs::msg::Float32>::SharedPtr publisher_;
};

int main(int argc, char** argv){
    rclcpp::init(argc,argv);

    auto node = std::make_shared<TemperatureNode>();
    // 目前使用的 rclcpp::spin(node) 中，默认是单线程 Executor，因此回调不会在多个 Executor 工作线程中并发执行。
    rclcpp::spin(node);

    rclcpp::shutdown();
}


// 订阅者
#include <memory>
#include "rclcpp/rclcpp.hpp"
#include <chrono>
#include "std_msgs/msg/float32.hpp"

class TemperatureMonitor : public rclcpp::Node{
public:
    TemperatureMonitor()
        : Node("temperature_monitor"){
            RCLCPP_INFO(get_logger(), "TemperatureMonitor started!");

            // Subscriber 的回调由消息到达和 Executor 调度共同驱动。
            subscription_ = create_subscription<std_msgs::msg::Float32>(
                "/inspection/temperature",
                10,
                [this](const std_msgs::msg::Float32::SharedPtr msg){
                    if(msg->data > 100.0f){
                        RCLCPP_WARN(get_logger(), "temperature is too high : %.1f", msg->data);
                    } else{
                        RCLCPP_INFO(get_logger(), "temperature = %.1f", msg->data);
                    }
                }
            );
        }
private:
    rclcpp::Subscription<std_msgs::msg::Float32>::SharedPtr subscription_;
};

int main(int argc, char** argv){
    rclcpp::init(argc,argv);

    auto node = std::make_shared<TemperatureMonitor>();
    // 目前使用的 rclcpp::spin(node) 中，默认是单线程 Executor，因此回调不会在多个 Executor 工作线程中并发执行。
    rclcpp::spin(node);

    rclcpp::shutdown();
}
```



## 3.多线程Executor

假设我们的机器人正在执行两个任务：

- **任务 A：** 处理传感器数据，需要 3 秒。
- **任务 B：** 每秒发送一次心跳，证明节点仍然正常运行。

如果任务 A 阻塞了任务 B，心跳就无法按时执行。



默认的`rclcpp::spin(node);`，用的是单线程执行器，只有一个工作线程，串行取任务执行，回调不能并发。

因此，当前场景需要用到**多线程执行器**。

```cpp
rclcpp::executors::MultiThreadedExecutor executor(
    rclcpp::ExecutorOptions(),
    2
);

executor.add_node(node);
executor.spin();
```

只使用多线程执行器，仍然不能实现并发，这是因为ROS2会把他们放进同一个**互斥回调组**，同一时刻最多允许一个回调执行。

因此，下一步把两个回调放进不用的**Callback Group**

```cpp
// 第一步：增加两个回调组成员
// 在 private 中增加：
rclcpp::CallbackGroup::SharedPtr sensor_group_;
rclcpp::CallbackGroup::SharedPtr heartbeat_group_;

// 第二步：在构造函数中创建回调组
sensor_group_ = create_callback_group(
    rclcpp::CallbackGroupType::MutuallyExclusive
);

heartbeat_group_ = create_callback_group(
    rclcpp::CallbackGroupType::MutuallyExclusive
);

// 第三步：让 Subscriber 使用 sensor_group_
rclcpp::SubscriptionOptions options;
options.callback_group = sensor_group_;

subscription_ = create_subscription<std_msgs::msg::Float32>(
    "/inspection/temperature",
    10,
    [this](const std_msgs::msg::Float32::SharedPtr msg) {
        // 省略
    },
    options
);

// 第四步：让 Timer 使用 heartbeat_group_
heartbeat_timer_ = create_wall_timer(	// create_wall_timer() 可以直接通过第三个参数指定回调组
    std::chrono::seconds(1),
    [this]() {
        RCLCPP_INFO(get_logger(), "HEARTBEAT");
    },
    heartbeat_group_ 
);
```



**执行模型**

| 执行模型                             | Subscriber 与 Timer | 结果         |
| ------------------------------------ | ------------------- | ------------ |
| SingleThreadedExecutor               | 串行                | 心跳被阻塞   |
| MultiThreadedExecutor + 同一个互斥组 | 串行                | 心跳仍被阻塞 |
| MultiThreadedExecutor + 两个互斥组   | 可以并发            | 心跳恢复     |



## 4.机器人基础控制

**1.查看机器人通信接口**

```bash
source /opt/ros/jazzy/setup.bash

# 设置机器人型号
export TURTLEBOT3_MODEL=burger

# 启动仿真
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py

# 查看机器人通信接口
ros2 topic list
```

重点找这三个 Topic：

| Topic      | 作用                   |
| ---------- | ---------------------- |
| `/cmd_vel` | 向机器人发送速度指令   |
| `/odom`    | 获取机器人的里程计数据 |
| `/scan`    | 获取激光雷达扫描数据   |





**2.理解控制原理**

机器人运动控制大致是这样的：

<img src="./assets/image-20261121031602468.png" alt="image-20261121031602468" style="zoom: 67%;" />



**3.让机器人精确前进 1 米**

一、先看看 `/odom` 到底是什么

在 Gazebo 运行的情况下，打开另一个终端：

```bash
ros2 topic info /odom
```

应该看到类似：`Type: nav_msgs/msg/Odometry`

这说明 `/odom` 使用的是 `nav_msgs/msg/Odometry` 消息类型。

然后执行：

```bash
ros2 interface show nav_msgs/msg/Odometry
```

可以看到它的字段定义，类似这样：

```
nav_msgs/msg/Odometry
│
├── header
│   ├── stamp             时间戳
│   └── frame_id          参考坐标系（通常为 odom）
│
├── child_frame_id        机器人本体坐标系
│
├── pose                  位姿
│   ├── pose
│   │   ├── position      位置
│   │   │   ├── x         X 坐标（米）
│   │   │   ├── y         Y 坐标（米）
│   │   │   └── z         Z 坐标（米）
│   │   │
│   │   └── orientation   姿态（四元数）
│   │       ├── x
│   │       ├── y
│   │       ├── z
│   │       └── w
│   └── covariance        位姿协方差
│
└── twist                 速度
    ├── twist
    │   ├── linear        线速度
    │   └── angular       角速度
    └── covariance        速度协方差
```














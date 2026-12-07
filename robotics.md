# (一)ROS2基础



## Topic - 话题



### 1.订阅发布模型

一个节点发布数据到某个话题上，另外一个节点就可以通过订阅话题拿到数据。



### 2.消息接口

为了方便发送者和接收者进行数据的交换，ROS2帮我们在数据传递时做好了消息的序列化和反序列化。而且ROS2的消息序列化与反序列化通信是可以做到跨编程语言、跨平台和跨设备之间的。

ROS2如何做到跨编程语言、跨平台和跨设备之间的数据收发呢？这就得益于通过定义消息接口文件了。

**同一个话题，所有的发布者和接收者必须使用相同消息接口**。





### 3.ROS2话题工具



**RQT工具之rqt_graph**

通过命令来看到节点和节点之间的数据关系

```bash
rqt_graph
```



**当前活动的所有主题的列表**

```bash
ros2 topic list
ros2 topic list -t	# -t 增加消息类型
```



**打印实时话题内容**

```bash
ros2 topic echo /chatter
```



**查看主题信息**

```bash
ros2 topic info  /chatter
```

这个命令会打印的类型，那么这个类型的消息的详细信息，可以使用下面的命令：



**查看消息类型**

```bash
ros2 interface show std_msgs/msg/String
```



**手动发布命令**

```bash
ros2 topic pub /chatter std_msgs/msg/String 'data: "123"'
```





## Service - 服务

服务分为客户端和服务端。

客户端发送请求，服务端响应请求。



**常用命令**

```bash
# 启动服务端
ros2 run examples_rclpy_minimal_service service

# 查看服务列表
ros2 service list

# 手动调用服务
ros2 service call /add_two_ints example_interfaces/srv/AddTwoInts "{a: 5,b: 10}"

# 查看服务接口类型
ros2 service type /add_two_ints

# 查找使用某一接口的服务
ros2 service find example_interfaces/srv/AddTwoInts
```



## interface - 接口

接口其实是一种规范。

当机器人进行导航时，需要激光雷达的扫描数据，假如没有统一接口，每次更换一个种类的雷达，都需要重新做程序适配。

除了`std_msgs`之外，`ROS2`还定义了很多做机器人常用的接口。



### 1.ROS2自带的接口

`ros2 interface package sensor_msgs`命令可以查看某一个接口包下所有的接口。

比如：传感器类的消息包`sensor_msgs`

```bash
ros2 interface package sensor_msgs
```



### 2.接口文件内容

ROS2提供了四种通信方式：

- 话题-Topics
- 服务-Services
- 动作-Action
- 参数-Parameters

除了参数之外，话题、服务和动作(Action)都支持自定义接口，每一种通信方式所适用的场景各不相同，所定义的接口也被分为话题接口、服务接口、动作接口三种。



### 3.接口形式

话题接口格式：`xxx.msg`

```
int64 num
```



服务接口格式：`xxx.srv`

```
int64 a
int64 b
---
int64 sum
```



动作接口格式：`xxx.action`

```
int32 order
---
int32[] sequence
---
int32[] partial_sequence
```



### 4.接口数据类型

根据引用方式不同可以分为基础类型和包装类型两类。

基础类型有（同时后面加上[]可形成数组）

```
bool
byte
char
float32,float64
int8,uint8
int16,uint16
int32,uint32
int64,uint64
string
```

**包装类型**

即在已有的接口类型上进行包含，比如

```
uint32 id
string image_name
sensor_msgs/Image
```



### 5.接口生成代码

转换的过程：将msg、srv、action文件转换为Python和C++的头文件。

![image-20261201165737030](./assets/image-20261201165737030.png)

通过ROS2的IDL模块 产生了头文件，有了头文件，我们就可以在程序里导入并使用这个消息模块。



**第 1 步:建独立的接口包**

```bash
cd ~/raspbot_ws/src
ros2 pkg create raspbot_interfaces \
    --build-type ament_cmake \
    --license Apache-2.0 \
    --dependencies std_msgs
```

注意依赖里加了 `std_msgs`——因为我们的消息要用它的 `Header`。



**第 2 步:写 .msg 文件**

`raspbot_interfaces/msg/WheelSpeed.msg`

```bash
std_msgs/Header header
float64 front_left
float64 front_right
float64 rear_left
float64 rear_right
```



**第 3 步:配置依赖**

```cmake
find_package(rosidl_default_generators REQUIRED)

rosidl_generate_interfaces(${PROJECT_NAME}
  "msg/WheelSpeed.msg"
  DEPENDENCIES std_msgs
)
```



`package.xml` 里加这三行(顺序无所谓,但都得有):

```xml
<buildtool_depend>rosidl_default_generators</buildtool_depend>
<depend>std_msgs</depend>
<member_of_group>rosidl_interface_packages</member_of_group>
```

依赖配置完，就可以build了。



**第 4 步:查看和使用接口**

查看接口格式：

```bash
find ~/raspbot_ws/install/raspbot_interfaces -name "wheel_speed.hpp"
```

代码调用：

```cpp
#include "raspbot_interfaces/msg/wheel_speed.hpp"

auto msg = raspbot_interfaces::msg::WheelSpeed();
msg.front_left  = 1.0;
msg.front_right = 1.0;
msg.rear_left   = 1.0;
msg.rear_right  = 1.0;
```



### 6.接口常用命令



**查看接口列表**

```bash
ros2 interface list
```



**查看某一个接口的详细内容**

```bash
ros2 interface show std_msgs/msg/String
```





## QoS - 消息质量



**QoS基本介绍**

在`ROS1`中，节点间的通信是基于`TCP`的。因为`TCP`的失败重传机制，在一些网络不稳定的场景，通信会出现延时严重的问题。这大大限制了`ROS1`的使用场景。



在`ROS2`中，采用`DDS`作为通信中间件。

`ROS2`的`DDS`中间件是可以配置成不同厂家提供的。这些不同的`DDS`各自有不同的侧重点，可根据项目的不同需求来选择。

针对节点特定的工作负载和使用场景，有倾向地配置`Qos`将可以使通信质量达到最佳。

因为每个节点的`Qos`是可以单独配置的，所以如果配置的`Qos`互相不兼容，节点间的通信将无法建立。



### 核心 QoS 策略

| 策略名称              | 可选值                          | 作用说明                                                     |
| --------------------- | :------------------------------ | ------------------------------------------------------------ |
| Reliability（可靠性） | `Reliable` / `Best Effort`      | **Reliable**：保证消息送达，丢包时自动重传（类似 TCP）。<br />**Best Effort**：尽最大努力发送，不重传，追求最低延迟（类似 UDP）。 |
| Durability（持久性）  | `Transient Local` / `Volatile`  | **Transient Local**：发布者保留历史消息，新加入的订阅者能立刻收到之前的数据。<br />**Volatile**：不保留历史数据，订阅者只能收到连接建立后的新消息。 |
| History（历史记录）   | `Keep Last` / `Keep All`        | **Keep Last**：仅缓存最近 $N$ 条消息（需配合 `Depth` 队列深度使用）。<br />**Keep All**：缓存所有消息，直到达到底层资源上限。 |
| Depth（队列深度）     | 正整数（如 `10`）               | 配合 `Keep Last` 使用，决定收发端队列最多保留多少条待处理消息。 |
| Deadline（截止时间）  | 时间间隔（如 `100ms`）          | 规定连续两条消息之间的最大允许间隔，超时触发回调告警。       |
| Lifespan（生命周期）  | 时间间隔（如 `500ms`）          | 消息从发布到被接收的有效期，过期未处理的消息将被直接丢弃。   |
| Liveliness（存活性）  | `Automatic` / `Manual by Topic` | 用于检测发布者是否依然存活，超时未收到心跳则判定节点离线。   |



**查询话题的Qos策略**

`ros2 topic info /scan --verbose`



### 常见预设配置

ROS 2 针对典型机器人场景内置了多组常用预设，开发时可直接调用：

**Sensor Data（传感器数据）**：`Best Effort` + `Volatile` + `Keep Last (5)`。适用于激光雷达（LiDAR）、相机图像等高频数据，宁可丢弃旧帧也要保证最新画面不卡顿。

**Parameters / Services（参数与服务）**：`Reliable` + `Volatile` + `Keep Last (1000)`。要求指令或参数修改必须准确送达，不能丢失。

**System Default（系统默认）**：`Reliable` + `Volatile` + `Keep Last (10)`。通用默认配置，适合大多数控制指令和常规话题。

**Map / Static TF（地图与静态变换）**：`Reliable` + `Transient Local` + `Keep Last (1)`。用于发布一次但后续节点随时需要读取的数据（如栅格地图 `/map`）。





### RxO 原则

ROS 2 遵循 **RxO（Request vs. Offered，请求与提供）** 匹配原则：**订阅者（Subscriber）的要求不能高于发布者（Publisher）提供的能力**。

如果策略不兼容，双方无法建立通信（且不会报错，仅静默断开，这是新手最常踩的坑）。

<img src="./assets/RxO.png" alt="图片" style="zoom:50%;" />





## Param - 参数

ROS2官方对参数的定义是：

**参数是节点的一个配置值，你可以认为参数是一个节点的设置**



### 参数通信机制

在 ROS 2 中，**并没有独立的“参数通信协议”**，它的本质是：**每个节点在初始化时，自动在后台挂载了一组隐藏的 Service（服务）和 Topic（话题）**，通过标准的 ROS 2 服务与话题机制完成参数通信。



只要你创建一个普通的 ROS 2 节点（默认开启 `start_parameter_services=True`），系统会自动为你创建 **6 个隐藏服务** 和 **1 个公共话题**：

**6 个隐藏参数服务（点对点请求-响应）**

运行 `ros2 service list --include-hidden-services`，就能看到每个节点名（假设为 `/my_node`）下都挂着这些服务：

| 服务                          | 作用                                 |
| :---------------------------- | :----------------------------------- |
| `~/get_parameters`            | 按名字批量读参数值                   |
| `~/get_parameter_types`       | 读参数类型                           |
| `~/set_parameters`            | 批量设参数（可能部分成功）           |
| `~/set_parameters_atomically` | 批量设参数（全成功或全失败）         |
| `~/describe_parameters`       | 读参数描述符（类型、范围、是否只读） |
| `~/list_parameters`           | 列出参数名，支持前缀过滤             |



**1 个全局参数事件话题（一对多广播）**

- **话题名**：`/parameter_events`
- **消息类型**：`rcl_interfaces/msg/ParameterEvent`
- **作用**：只要全网**任何一个节点**的参数发生了新增、修改或删除，该节点就会往 `/parameter_events` 广播一条消息。`rqt_reconfigure` 界面刷新，或者节点 A 监听节点 B 的参数变化，靠的就是订阅这个话题。



### 参数通信的完整链路

以 `ros2 param set` 为例，当你在终端执行 `ros2 param set /my_node max_speed 2.0`，或者在节点 A 中用代码修改节点 B 的参数时，底层通信流程如下：

1. **发起请求（Service Call）**：客户端向 `/my_node/set_parameters` 发送服务请求。
2. **拦截与校验（Callback）**：`/my_node` 收到请求，触发内部注册的 `add_on_set_parameters_callback`。
   - 如果你的回调函数返回 `successful=False`，修改被拒绝，服务直接返回失败结果，**不会触发后续广播**。
3. **更新本地内存**：校验通过后，`/my_node` 更新自己内存中的参数值。
4. **发布事件广播（Topic Publish）**：`/my_node` 自动向 `/parameter_events` 话题发布一条 `ParameterEvent` 消息，通知全网“我的 `max_speed` 变成 `2.0` 了”。
5. **返回响应（Service Response）**：`/my_node/set_parameters` 返回成功响应给调用方。



### 性能与设计注意项

- **不适合高频通信**：参数通信走的是 **Service（请求-响应）** 机制，延迟和开销远高于 Topic。它只适合低频配置变更（如启动初始化、人工调参、状态机切换模式），**绝对不要**用参数通信去传输控制指令或高频传感器数据。
- **节省资源可关闭参数服务**：如果某个高频计算节点完全不需要外部动态调参，可以在实例化节点时传入 `start_parameter_services=False`（Python）或 `rclcpp::NodeOptions().start_parameter_services(false)`（C++），省去这 6 个隐藏服务的 DDS 发现和内存开销。


































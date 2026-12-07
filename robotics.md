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


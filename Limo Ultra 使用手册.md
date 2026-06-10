# Limo Ultra 使用手册

中文 | EN

Version: 1.0.0

| 版本  | 更新信息          | 责任人          |
| ----- | ----------------- | --------------- |
| 1.0.0 | [1]、第一版本开放 | Agilex ROS TEAM |
|       |                   |                 |
|       |                   |                 |

## 一、Limo Ultra产品简介

### 1.1 产品简介

松灵机器人LIMO Ultra是一款专注全向移动的高性能ROS开发平台。其核心采用革命性"四轮四转"独立转向系统，支持横向平移、零半径旋转和斜向行进等全维运动，在狭窄空间展现卓越机动性。平台继承LIMO系列优秀基因，搭载NVIDIA Jetson Orin Nano计算单元、激光雷达与深度相机，具备精准SLAM建图、自主导航、智能避障和倒车入库等完整功能。通过专业化设计的单一运动模态，为教育科研和产品开发提供更聚焦、更稳定的全向移动机器人解决方案。

### 1.2 产品列表

（1）LIMO Ultra

| 名称           | 数量                   |
| -------------- | ---------------------- |
| LIMO Ultra主体 | X1                     |
| 电池           | X1                     |
| 充电器         | X1                     |
| 遥控器         | X1                     |
| 内六角螺丝刀   | X1                     |
| 螺丝           | M3 12mm x3、M3 5mm x20 |

### 1.3 性能参数

（1）Limo Ultra主体

<table>
	<tr>
		<td>参数类型</td>
		<td>项目</td>
        <td>指标</td>
	</tr>
	<tr>
		<td rowspan="7">机械参数</td>
		<td>外形尺寸</td>
        <td>348*230*220mm</td>
	</tr>
	<tr>
		<td>轴距</td>
        <td>210mm</td>
	</tr>
    	<tr>
		<td>轮距</td>
        <td>165mm</td>
	</tr>
    	<tr>
		<td>自重</td>
        <td>6.8kg</td>
	</tr>
    	<tr>
		<td>负载</td>
        <td>5kg</td>
	</tr>
    	<tr>
		<td>最小离地间隙</td>
            <td>24mm</td>
	</tr>
    	<tr>
		<td>驱动方式</td>
            <td>轮毂电机×4、舵机电机×4</td>
	</tr>
<tr>
		<td rowspan="4">性能参数</td>
		<td>空载最高车速</td>
        <td>1m/s</td>
	</tr>
<tr>
		<td>阿克曼最小转弯半径</td>
        <td>0.4m</td>
	</tr>
<tr>
		<td>工作环境</td>
        <td>-10~+40℃</td>
	</tr>
<tr>
		<td>越障高度</td>
        <td>24</td>
	</tr>
	<td rowspan="12">系统参数</td>
		<td>电源接口</td>
        <td>DC（5.5x2.1mm)</td>
	</tr>
    	<tr>
		<td>工控机</td>
        <td>jetson orin nano</td>
	</tr>
	<tr>
		<td>系统</td>
        <td>Ubuntu22.04</td>
	</tr>
    	<tr>
		<td>IMU</td>
        <td>HI226</td>
	</tr>
    	<tr>
		<td>CPU</td>
        <td>6核 Arm® Cortex®-A78AE</td>
	</tr>
    	<tr>
	</tr>
    	<tr>
		<td>GPU</td>
        <td>1024个CUDA核心</td>
	</tr>
    	<tr>
		<td>电池</td>
            <td>15Ah 12V</td>
	</tr>
    	<tr>
		<td>工作时间</td>
            <td>5H</td>
	</tr>
    	<tr>
		<td>充电时间</td>
            <td>3h</td>
	</tr>
    	<tr>
		<td>通讯接口</td>
            <td>WIFI</td>
	</tr>
	  	<tr>
		<td>电源接口</td>
            <td>XT30</td>
	</tr>
	<td rowspan="4">传感器</td>
		<td>激光雷达</td>
        <td>EAI T-mini Pro</td>
	</tr>
	<tr>
		<td>深度相机</td>
        <td>奥比中光 DaBai</td>
	</tr>
    	<tr>
		<td>USB-HUB </td>
            <td>USB3.0 x6</td>
	</tr>
    	<tr>
		<td>后显示器</td>
            <td>7寸1024x600 IPS触控屏</td>
	</tr>
	<td rowspan="2">控制参数</td>
		<td>控制模式</td>
        <td>遥控模式、指令控制</td>
	</tr>
	<tr>
		<td>遥控器</td>
        <td>极限距离50m</td>
	</tr>
</table>


### 1.4 Nvidia Jetson Orin Nano介绍

Jetson Orin Nano是一款基于英伟达（NVIDIA）Orin芯片的嵌入式AI计算机。它是英伟达Jetson系列产品的一员，旨在为开发人员和制造商提供高性能、低功耗的AI计算平台。Jetson Orin Nano是一款小型、低功耗的计算机，被广泛应用于智能监控、机器人、自动驾驶等领域。搭载在limo pro版本，可以用于拓展机器人导航定位、图像处理、语音识别等技术的拓展。

| 名称     | 参数                                                         |
| -------- | ------------------------------------------------------------ |
| GPU      | 1024-core NVIDIA Ampere architecture GPU with 32 tensor cores |
| CPU      | 6-core Arm Cortex-A78AE v8.2                                 |
| 内存     | 8GB 128-bit LPDDR5                                           |
| 存储     | Nvme 128G                                                    |
| 视频编码 | 1080p30 supported by 1-2 CPU cores                           |
| 视频解码 | 1x 4K60 (H.265) 2x 4K30 (H.265) 5x 1080p60 (H.265) 11x 1080p30 (H.265) |
| 摄像头   | Up to 4 cameras 8 lanes MIPI CSI-2 D-PHY 2.1                 |
| 联网     | 千兆以太网，M.2 Key E 接口外扩                               |
| 显示     | DP X 1                                                       |
| USB      | 4x USB 3.2 Gen2                                              |
| 扩展接口 | 3x UART, 2x SPI, 2x I2S, 4x I2C, 1x CAN, DMIC & DSPK, PWM, GPIOs |

### 1.5 部件名称

<img src="img/车体1.svg" width="800"  height = "800" />

①　WIFI/蓝牙天线；

②　深度相机；

③　EAI Tmini PRO激光雷达；

④　USB HUB;

⑤　抽拉式电池；

⑥　电池抽拉按钮；

<img src="img/车体2.svg" width="800"  height = "800" />

⑦　轮毂电机；

⑧　后显示器；

⑨　电源开关；

⑩    电量表；

⑪　USB HUB；

### 1.6 遥控器操作说明

遥控准备：右滑开机键开机，将SWB通道拨到中间即可遥控控制，下方为指令控制，上方关闭控制；

<img src="img/遥控器-01.svg"  width="800"  height = "800" /> 

 

前后阿克曼模式：将SWD通道拨到下档位为前后阿克曼模式；

<img src="img/遥控器-前后阿克曼.svg"  width="800"  height = "800" /> 

 

斜移模式：将SWD通道拨到中档位为斜移模式；

<img src="img/遥控器-斜移模式.svg"  width="800"  height = "800" /> 

 

自转模式：SWD通道在上档位时为自转模式；

<img src="img/遥控器-自转模式.svg"  width="800"  height = "800" />  

## 二、 底盘电气信息说明

###  2.1 电池与充电

#### 2.1.1 电池基本信息

 Limo Ultra随车配备一个12V的电池，该电池有两个接口。分别为黄色的电池输出接口和黑色的电池充电接口。

该电池参数如下表：

| 项目         | 额定参数 |
| ------------ | -------- |
| 典型容量     | 15AH     |
| 最小容量10   | 14.7AH   |
| 标称电压     | 10.8V    |
| 充电截止电压 | 12.6V    |
| 放电截止电压 | 9V       |
| 放电过流保护 | 20-30A   |

##### 电池注意事项

------

- 为了保证运输存储安全，Limo Ultra配备的电池并不一定处于满电状态 。
- 请不要在电池使用殆尽以后再进行充电，当Limo Ultra提示电量低时，请及时充电。
-  Limo Ultra在关机状态下仍会产生静态待机电流，为防止电池过放，长时间不使用 Limo Ultra时请断开电池与车体的连接。
- 请勿将电池投火中，或对电池加热，请勿在高温下存储电池，电池存储的最佳温度为-25℃~45℃。
- 必须使用原厂配备或认证的电池为 Limo Ultra供电。

------

####  2.1.2 充电

 Limo Ultra默认随车配备一个12.6V 5A的充电器，可满足客户的充电需求，且充电器上设有指示灯可显示充电状态。

------

- 充电时请关机取出电池，将电池输出接口与车体分离。
- 将充电器的充电接头与电池连接，再接通充电器电源进行充电。
- 充满时请先将电池与充电器分离，再断开充电器电源。

------

充电器状态如下表：

| 充电器指示灯颜色 | 电池状态 |
| ---------------- | -------- |
| 红色             | 充电中   |
| 绿色闪烁         | 即将充满 |
| 绿色             | 已充满   |

##### 充电注意事项：

------

- 禁止使用非原装充电器对电池进行充电，请勿在0℃以下给电池充电。

- 当充电器指示灯变为绿色时表示充电完毕，但为了延长电池寿命，充电器会以0.1A的电流进行涓流充电，持续约0.5小时。
- 当前电池从9V到充满电状态大约需要2.5小时，电池充满电电压约为12.6V。

## 三、 底盘驱动程序

移动底盘需要通过程序驱动才能实现Limo Ultra的导航，Limo Ultra的底盘驱动程序目前只有C++版本

### 3.1 驱动程序文件结构

底盘驱动程序所在文件夹为~/agilex_ws/src/limo_ultra/limo_ultra_base，可以通过以下命令进入到该文件夹中

```
cd ~/agilex_ws/src/limo_ultra/limo_ultra_base
```

以下是limo_ultra_base功能包的文件列表：

```
├── CMakeLists.txt
├── include
│   └── limo_ultra_base
│       ├── kinematics_model.hpp
│       ├── limo_ultra_driver.h
│       ├── limo_ultra_protocol.h
│       └── serial_port.h
├── launch
│   └── limo_ultra_base.launch.py
├── package.xml
└── src
    ├── limo_ultra_base_node.cpp
    ├── limo_ultra_driver.cpp
    ├── __pycache__
    │   └── serial.cpython-310.pyc
    ├── read_serial_data.py
    ├── serial_hex_data.txt
    └── serial_port.cpp
```

底盘驱动程序用到的消息文件，所在文件夹为~/agilex_ws/src/limo_ultra/limo_ultra_msgs/，可以通过以下命令进入到该文件夹中

```
~/agilex_ws/src/limo_ultra/limo_ultra_msgs/
```

以下是limo_msgs功能包的文件列表：

```
├── action
│   └── LimoUltraAction.action
├── CMakeLists.txt
├── msg
│   └── LimoUltraStatus.msg
├── package.xml
└── srv
    └── LimoUltraSrv.srv
```

两个功能包下分别有include、launch、src、scripts、action、srv、msg。include文件夹下存放着驱动程序所调用的库文件；launch文件夹下存放着驱动程序的启动文件；scripts文件夹下存放着Python代码；action文件夹下存放着action动作消息文件；srv文件夹下存放着server消息文件；msg文件夹下存放着msg消息文件；src文件夹下存放着驱动程序C++源代码。

| 文件夹  | 存放文件                 |
| ------- | ------------------------ |
| include | 驱动程序所调用的库文件   |
| launch  | 驱动程序的启动文件       |
| msg     | 驱动程序所需要的消息文件 |
| src     | 驱动程序源代码           |
| scripts | Python代码               |
| action  | action动作消息文件       |
| srv     | server消息文件           |

### 3.2 Msg文件

在ROS 2中，Msg文件（Message文件）用于定义ROS 2中的自定义消息类型。Msg文件描述了消息的结构和字段，并且可以根据需要定义多个字段和数据类型。

以下是Limo Ultra中自定义的Msg文件，LimoUltraStatus.msg：

```
std_msgs/Header header

uint8 vehicle_state
uint8 control_mode
float64 battery_voltage
uint16 error_code
uint8 motion_mode
```

这里自定义了关于Limo Ultra状态的消息文件，每个字段的代表的意思如下：

1. std_msgs/Header header：这是一个标准消息类型std_msgs/Header，它包含了时间戳和消息的来源信息。
2. uint8 vehicle_state：这是一个无符号8位整数类型的字段，用于表示车辆状态。
3. uint8 control_mode：这是一个无符号8位整数类型的字段，用于表示控制模式。
4. float64 battery_voltage：这是一个64位浮点数类型的字段，用于表示电池电压。
5. uint16 error_code：这是一个无符号16位整数类型的字段，用于表示错误代码。
6. uint8 motion_mode：这是一个无符号8位整数类型的字段，用于表示运动模式。

可以在ROS 2节点的C++或Python代码中使用这个消息类型进行发布和订阅操作，按照定义的字段进行赋值和访问。

### 3.3 srv文件

在ROS 2中，Srv文件（Service文件）用于定义ROS 2中的自定义服务类型。Srv文件描述了服务的请求和响应的结构，以及相关的字段和数据类型。

以下是自定义的Srv文件，LimoSrv.srv：

```
# LimoSrv.srv
float32 x
float32 y
float32 z
---
std_msgs/Bool success
```

每个字段的代表的意思如下：

请求部分包含了三个字段：

- float32 x：代表请求中的 x 坐标值，类型为 32 位浮点数。
- float32 y：代表请求中的 y 坐标值，类型为 32 位浮点数。
- float32 z：代表请求中的 z 坐标值，类型为 32 位浮点数。

响应部分包含了一个字段：

- std_msgs/Bool success：代表服务执行的结果，类型为 std_msgs/Bool，用于指示服务是否成功完成。

通过定义这些字段，该服务类型可以用于在ROS 2系统中传递包含坐标值的请求，并返回执行结果。可以在ROS 2节点的C++或Python代码中使用这个服务类型，例如提供服务或调用服务。在服务提供者端，你可以接收包含 x、y 和 z 坐标的请求，并根据请求执行相应的操作。然后，将执行结果封装到 std_msgs/Bool 类型的响应中，并将响应发送回请求方。在服务调用者端，你可以创建一个请求，填充 x、y 和 z 坐标的值，然后发送该请求给服务提供者。然后，等待接收到响应，并解析响应中的 success 字段以获取执行结果。

### 3.4 action文件

在ROS 2中，Action文件用于定义ROS 2中的自定义Action类型。Action类型允许在节点之间进行长期的异步通信，并通过在请求和响应之间进行交互来实现更复杂的行为。

以下是自定义的Action文件，LimoUltraAction.action：

```
float32 x
float32 y
float32 z
---
std_msgs/Bool success
---
uint32 status
```

每个字段的代表的意思如下：

目标（Goal）部分包含了三个字段：

- float32 x：代表目标中的 x 坐标值，类型为 32 位浮点数。
- float32 y：代表目标中的 y 坐标值，类型为 32 位浮点数。
- float32 z：代表目标中的 z 坐标值，类型为 32 位浮点数。

结果（Result）部分包含了一个字段：

- std_msgs/Bool success：代表Action执行的结果，类型为 std_msgs/Bool，用于指示Action是否成功完成。

反馈（Feedback）部分包含了一个字段：

- uint32 status：代表Action执行的状态，类型为无符号32位整数。

通过定义这些字段，该Action类型可以用于在ROS 2系统中传递包含坐标值的目标，并返回执行结果和执行状态的反馈。然后，你可以在ROS 2节点的C++或Python代码中使用这个Action类型，例如创建Action客户端和服务器。

在Action客户端端，你可以创建一个目标，填充 x、y 和 z 坐标的值，并发送该目标给Action服务器。然后，等待接收到结果和反馈，并解析结果和反馈中的字段以获取执行结果和执行状态。

在Action服务器端，你可以接收包含 x、y 和 z 坐标的目标，并根据目标执行相应的操作。然后，将执行结果和执行状态封装到结果和反馈中，并发送给Action客户端。

### 3.5 Limo Ultra的话题

在ROS 2中，话题（Topic）是一种常用的通信机制，用于在ROS 2节点之间传输消息。话题采用发布-订阅（Publish-Subscribe）模型，其中一个节点发布（Publish）消息到特定的话题，而其他节点订阅（Subscribe）该话题以接收消息。

启动Limo底盘驱动程序：

```
ros2 launch limo_ultra_base limo_ultra_base.launch.py
```

启动Limo底盘驱动程序的时候会发布以下话题：

```
/cmd_vel
/imu
/limo_ultra_status
/odom
/parameter_events
/rosout
/tf
/tf_static
```


以下是对这些ROS 2话题的简要解释：

1. /cmd_vel：
   - 作用：用于控制机器人的速度和方向。
   - 消息类型：geometry_msgs/msg/Twist
2. /imu：
   - 作用：发布惯性测量单元（Inertial Measurement Unit，IMU）的数据，如加速度、角速度和姿态。
   - 消息类型：sensor_msgs/msg/Imu。
3. /limo_ultra_status：
   - 作用：发布关于机器人状态的信息，如电池电量、错误码等。
   - 消息类型：自定义消息类型，根据具体的应用而定。
4. /parameter_events：
   - 作用：发布与ROS参数服务器相关的事件，如参数修改、添加或删除。
   - 消息类型：rcl_interfaces/ParameterEvent。
5. /rosout：
   - 作用：用于记录ROS节点的日志消息。
   - 消息类型：rosgraph_msgs/Log。
6. /tf：
   - 作用：发布机器人的坐标变换信息，用于实现坐标系之间的转换。
   - 消息类型：tf2_msgs/msg/TFMessage。
7. /tf_static：
   - 作用：发布静态的坐标变换信息，与/tf话题类似，但这些变换不会随时间而改变。
   - 消息类型：tf2_msgs/msg/TFMessage。
8. /odom：
   - 作用：发布机器人轮式里程计数据，用于估计机器人在地面上的运动。
   - 消息类型：nav_msgs/msg/Odometry。

## 四、雷达建图

### 4.1 雷达介绍和使用

YDLIDAR T-mini Pro 激光雷达是深圳玩智商科技有限公司（EAI）研发的一款 360°2D 激光雷达（以下简称：T-mini Pro）。本产品基于脉冲 ToF 测距原理，并配以相关光学、电 学、算法设计，实现高频高精度的距离测量，同时，机械结构 360 度旋转，不断获取角度信 息，从而实现了 360 度扫描测距，输出扫描环境的点云数据。

| 项目       | 最小值 | 默认值 | 最大值 | 单位 | 备注                                 |
| ---------- | ------ | ------ | ------ | ---- | ------------------------------------ |
| 测距频率   | /      | 4000   | /      | Hz   | 每秒测距 4000 次                     |
| 扫描频率   | 6      | 6      | 12     | Hz   | 需要接入 PWM 信号，推荐 使用转速 6Hz |
| 测距范围   | 0.02   | /      | 12     | m    | 室内环境，80%反射率物体              |
| 扫描角度   | /      | 0-360  | /      | Deg  | /                                    |
| 测距精度   | /      | 20     | /      | mm   | 0.05m <测距≤12m 时                   |
| 俯仰角     | 0      | 0.75   | 1.5    | Deg  | /                                    |
| 角度分辨率 | 0.54   |        |        | Deg  |                                      |

其使用方式如下：

打开一个新的终端，在终端中输入命令：

```
ros2 launch ydlidar_ros2_driver ydlidar_launch.py 
```

成功打开之后，终端会输出以下日志信息，如图：

![](img/lidar.png)

然后新开启一个终端，在终端中输入命令：

```
roslaunch limo_bringup lidar_rviz.launch
```

成功运行之后会看到rviz可视化工具打开，其中显示的绿色数据就是雷达扫描出来的激光数据。

![](img/lidar_rviz.png)

这时候可以把遥控器/App调为遥控模式，遥控小车进行移动，这时会看到激光的数据也会跟着变化。

### 4.2 cartographer建图

#### 4.2.1 cartographer建图算法介绍

cartographer是google推出的一套基于图优化的SLAM算法。该算法的主要目标是实现低计算资源消耗，达到实时SLAM的目的。该算法主要分为两个部分，第一个部分称为Local SLAM, 该部分通过一帧帧的Laser Scan建立并维护一系列的Submap，而所谓的submap就是一系列的Grid Map。算法的第二个部分，称为Global SLAM的部分，就是通过Loop Closure来进行闭环检测，来消除累积误差：当一个submap构建完成，也就是不会再有新的laser scan插入到该submap时，算法会将该submap加入到闭环检测中。

#### 4.2.2 cartographer建图实践操作

> 注：在运行命令之前，请确保其他终端中的程序已经终止，终止命令为：Ctrl+c

> 注：建图过程中limo的速度尽量慢点，速度太快会影响建图的效果

首先需要启动雷达，打开一个新终端，在终端中输入命令：

```
ros2 launch limo_ultra_bringup limo_start.launch.py
```

然后启动cartographer建图算法，打开另一个新终端，在终端中输入命令：

```
ros2 launch limo_ultra_bringup limo_cartographer.launch.py
```

成功启动之后会弹出rviz可视化界面，如下图：

![](img/carto.png)

在构建完地图之后需要保存地图，需要在终端中输入以下命令：

（1）进入保存地图的文件

```
cd /home/agilex/agilex_ws/src/limo_ultra/limo_ultra_bringup/maps
```

（2）在终端输入保存地图的命令

```
ros2 run nav2_map_server map_saver_cli -f map11
```

### 4.3 slam_toolbox建图

#### 4.3.1 slam_toolbox建图算法介绍

Slam Toolbox 是一套用于 2D SLAM 的工具和功能集，由[Steve Macenski](https://www.linkedin.com/in/steve-macenski-41a985101)在[Simbe Robotics](https://www.simberobotics.com/)工作期间构建，在三星研究院工作期间维护，并主要利用他的空闲时间进行维护。

该项目具备其他所有SLAM库（包括免费和付费库）的大部分功能，甚至更多。其中包括：

- 普通的二维SLAM移动机器人应用（启动、地图绘制、保存程序文件）通常具备一些便捷的内置功能，例如地图保存，并支持简单的操作步骤。
- 随时继续完善、重新映射或继续映射已保存（序列化）的姿态图
- 终身地图构建：加载已保存的姿态图，在空间中继续构建地图，同时从新添加的扫描数据中去除无关信息。
- 基于姿态图的优化定位模式。也可选择运行无先验地图的“激光雷达里程计”定位模式，并启用局部回环检测。
- 映射的同步和异步模式
- 运动学地图合并（正在开发一种弹性图操作合并技术）
- 基于插件的优化求解器，以及基于全新优化的 Google Ceres 插件
- 用于与工具交互的 RVIZ 插件
- RVIZ 中的图形操作工具可在映射过程中操作节点和连接。
- 地图序列化和无损数据存储

#### 4.3.2 slam_toolbox建图实践操作

> 注：在运行命令之前，请确保其他终端中的程序已经终止，终止命令为：Ctrl+c

> 注：建图过程中limo的速度尽量慢点，速度太快会影响建图的效果

首先需要启动雷达，打开一个新终端，在终端中输入命令：

```
ros2 launch limo_ultra_bringup limo_start.launch.py
```

然后启动slam_toolbox建图算法，打开另一个新终端，在终端中输入命令：

```
ros2 launch limo_ultra_bringup limo_slam_box.launch.py
```

成功启动之后会弹出rviz可视化界面，如下图：

![](img/slam_box.png)

在构建完地图之后需要保存地图，需要在终端中输入以下命令：

（1）进入保存地图的文件

```
cd /home/agilex/agilex_ws/src/limo_ultra/limo_ultra_bringup/maps
```

（2）在终端输入保存地图的命令

```
ros2 run nav2_map_server map_saver_cli -f map11
```

## 五、雷达导航

### 5.1 导航框架

Nav2 是 ROS 导航栈的专业支持升级版，它采用了与自动驾驶车辆相同的技术，并针对移动和地面机器人进行了优化和重构。该项目使移动机器人能够在复杂环境中导航，完成用户定义的应用任务，几乎支持任何类型的机器人运动学。它不仅可以从 A 点移动到 B 点，还可以拥有中间姿态，并执行其他类型的任务，例如目标跟踪、全覆盖导航等等。

![](./img/nav2_architecture.png)

Nav2 使用行为树，通过协调多个独立的模块化服务器来创建定制化的智能导航行为。任务服务器可用于计算路径、控制力度、行为或任何其他与导航相关的任务。这些独立的服务器通过 ROS 接口（例如动作服务器或服务）与行为树 (BT) 通信。一个机器人可以利用多种不同的行为树来执行各种独特而复杂的任务。

### 5.2 Limo Ultra导航功能

（1）首先启动雷达，在终端中输入命令：

```
ros2 launch limo_ultra_bringup limo_start.launch.py
```

（2）修改启动文件，在终端中输入命令，打开文件；将修改为刚刚保存的地图文件名

```
gedit /home/agilex/agilex_ws/src/limo_ultra/limo_ultra_bringup/launch/limo_nav2.launch.py
```

![](img/map01.png)

（3）启动导航功能，在终端中输入命令：

```
ros2 launch limo_ultra_bringup limo_nav2.launch.py
```

启动成功之后会打开rviz界面，如图 ：

![](./img/navi1.png)

（4）开启导航之后，会发现激光扫描出来的形状和地图没有重合，需要我们手动校正，在rviz中显示的地图上矫正底盘在场景中实际的位置，通过rviz中的工具，发布一个大概的位置，给limo一个大致的位置，然后通过手柄遥控limo旋转，让其自动校正，当激光形状和地图中的场景形状重叠的时候，校正完成。操作步骤如图 ：

![](img/navi2.png)

校正完成后

![](img/navi3.png)

（5）通过2D Nav Goal 设置导航目标点。

![](img/navi4.png)

地图中将会生成一条紫色的路径，手机切换至指令模式，limo将自动导航到目标点。

（6）多点导航功能

点击红色框中的按钮，进入多点导航模式

![](img/nav2_1_1.png)

点击Nav2 Goal，在地图上打点，给完点之后，点击红框中的按钮，开始导航。

![](img/nav2_3_1.png)



## 六、深度相机+雷达建图

### 6.1 ORBBEC®Dabai的介绍与使用

ORBBEC®Dabai 是基于双目结构光 3D 成像技术的深度相机，主要包括左红外相机(IR camera1)、右红外相机(IR camera2)、一个红外投影仪(IR projector)以及深度计算处理器(depth processor)。红外投影仪用于向目标场景(Scene)投射结构光图案(散斑图案)，左红外相机以及或红外相机分别采集目标的左红外结构光图像以及右红外结构光图像，深度计算处理器接收左红外结构光图像、右红外结构光图像后执行深度计算算法并输出目标场景的深度图像。

| 参数名称                         | 参数指标                                                     |
| -------------------------------- | ------------------------------------------------------------ |
| 左、右红外相机成像中心之间的距离 | 40mm                                                         |
| 深度距离                         | 0.3-3m                                                       |
| 功耗                             | 整机工作平均功耗<2W,<br/>激光开启瞬间峰值 <5W(持续时间 3ms),<br/>待机功耗典型值为<0.7W |
| 深度图分辨率                     | 640*400@30FPS<br/>320*200@30FPS                              |
| 彩色图分辨率                     | 1920X1080@30FPS<br/>1280X720@30FPS<br/>640X480@30FPS         |
| 精度                             | 6mm@1m(81%FOV区域参与精度计算*)                              |
| 深度 FOV                         | H 67.9° V 45.3°                                              |
| 彩色 FOV                         | H 71° V43.7° @1920X1080                                      |
| 延迟                             | 30-45ms                                                      |
| 数据传输                         | USB2.0 或以上                                                |
| 支持操作系统                     | Android / Linux / Windows7/10                                |
| 供电方式                         | USB                                                          |
| 工作温度                         | 10°C ~ 40°C                                                  |
| 适用场景                         | 室内 / 室外(具体以应用场景和相关算法要求为准)                |
| 防尘防水                         | 基础防尘                                                     |
| 安全性                           | Class1 激光                                                  |
| 尺寸(毫米)                       | 长59.6X宽17.4X厚11.1mm                                       |

### 6.2 启动深度相机

首先启动ORBBEC®Dabai摄像头，运行下面的命令：

```
ros2 launch orbbec_camera dabai.launch.py
```

成功打开深度相机之后，打开rqt_image_view：

```
ros2 run rqt_image_view rqt_image_view
```

![](img/rgb_1.png)

### 6.3 rtabmap算法介绍

RTAB-Map（Real-Time Appearance-Based Mapping）是一种用于同时定位与地图构建（SLAM）的算法，旨在在实时性能和地图质量之间取得平衡。RTAB-Map是基于图的SLAM系统，能够在运行时（real-time）构建稠密的3D地图。

以下是RTAB-Map的一些关键特点和组成部分：

1. **实时性能：** RTAB-Map致力于在实时应用中运行，如机器人导航或增强现实系统。其算法设计旨在最大程度地减小计算负担，以便在有限的计算资源下实现快速而准确的地图构建和定位。
2. **基于特征的SLAM：** RTAB-Map使用视觉和惯性传感器数据，通过提取关键点和描述子进行特征匹配，以便在连续的帧之间进行定位和地图构建。这使得它能够在缺乏精确运动模型的情况下执行SLAM。
3. **环境感知：** RTAB-Map通过环境感知（如深度信息、视差等）增强地图的质量。这对于处理具有纹理较少或存在重复结构的环境非常有用。
4. **循环检测和闭环优化：** RTAB-Map通过循环检测来识别之前访问过的地图区域，然后通过优化技术来校正先前的轨迹和地图。这有助于减小误差并提高地图的一致性。
5. **RGB-D传感器支持：** RTAB-Map直接支持RGB-D传感器，如Microsoft Kinect，以获取深度信息，从而提高地图的准确性和稠密程度。

### 6.4  rtabmap算法建图

> 注：在运行命令之前，请确保其他终端中的程序已经终止，终止命令为：Ctrl+c

> 注：建图过程中limo的速度尽量慢点，速度太快会影响建图的效果

（1）启动雷达，在终端中输入命令：

```
ros2 launch limo_ultra_bringup limo_start.launch.py
```

（2）启动相机，在终端中输入命令：

```
ros2 launch orbbec_camera dabai.launch.py
```

（3）启动rtabmap算法的建图模式，在终端中输入命令：

```
ros2 launch limo_ultra_bringup limo_rtab_slam.launch.py
```

当构建完地图之后，可以直接终止程序，构建的地图将自动保存在主目录下的.ros文件中，文件名称为rtabmap.db。.ros文件夹为隐藏文件夹，需要通过Ctrl+h指令显示出来。

![](img/rtab_map.png)

### 6.4 rtabmap算法导航

> 注：在运行命令之前，请确保其他终端中的程序已经终止，终止命令为：Ctrl+c

（1）启动雷达，在终端中输入命令：

```
ros2 launch limo_ultra_bringup limo_start.launch.py
```

（2）启动相机，在终端中输入命令：

```
ros2 launch astra_camera dabai.launch.py
```

（3）启动rtabmap算法的建图模式，在终端中输入命令：

```
ros2 launch limo_ultra_bringup limo_rtab_rgbd.launch.py localization:=true
```

（4）启动导航算法，在终端中输入命令：

```
ros2 launch limo_ultra_bringup limo_rtab_nav2.launch.py 
```

![](img/rtab_nav2_1.png)

当定位不准时，可以使用2D Pose Estimate校准定位；然后就可以开始导航了

![](img/rtab_nav2_2.png)

## 七、视觉功能

### 7.1 文字识别

通过获取相机的rgb图像，对图像进行灰度化、二值化处理，在利用pytesseract文字识别库对图像的英文字母或数字进行识别，把识别的结果发布到/ocr/result话题中。

启动摄像头：

```
ros2 launch astra_camera dabai.launch.py
```

启动文字识别功能：

```
cd /home/agilex/agilex_ws/src/limo_visions/scripts
python3 limo_recognition_text_read.py
```

![](./img/recognition_text.png)



### 7.2 颜色跟踪

视觉颜色跟踪是一种基于图像处理的目标检测和跟踪技术，可以实现对特定颜色的目标进行实时追踪和定位。

**代码思路**

1. 初始化ROS节点和摄像头订阅器 首先，需要使用ROS2中的rclcpp库来初始化一个ROS节点，并创建一个用于订阅图像消息的订阅器。通过OpenCV的cv_bridge库将ROS中的图像消息转换为OpenCV中的图像格式。
2. 定义颜色范围和掩模 在此代码中，我们将以蓝色目标为例进行跟踪。首先，需要在OpenCV中定义一个表示颜色范围的范围对象。然后，使用OpenCV中的inRange函数将图像转换为二进制掩模，以便在后续处理中过滤出目标区域。
3. 检测和绘制边界框 掩模中的目标区域可能包含噪声和其他非目标区域。为了识别目标区域的确切位置，可以使用OpenCV中的findContours函数查找轮廓，并使用boundingRect函数计算目标区域的边界框。然后，可以使用rectangle函数将边界框绘制在原始图像上。
4. 发布目标位置最后，可以使用ROS2中的发布器将目标位置发布到其他节点，以便进行后续的控制和导航。

**功能实现**

启动摄像头：

```
ros2 launch orbbec_camera dabai.launch.py
```

把色块放到limo的视野范围中，启动颜色跟踪功能：

```
ros2 run limo_visions object_detect
```

![](./img/object_detect.png)

### 7.3 二维码跟踪

二维码是用某种特定的几何图形按一定规律在平面（二维方向上）分布的、黑白相间的、记录数据符号信息的图形。在代码编制上巧妙地利用构成计算机内部逻辑基础的“0”、“1”比特流的概念，使用若干个与二进制相对应的几何形体来表示文字数值信息，通过图象输入设备或光电扫描设备自动识读以实现信息自动处理。它具有条码技术的一些共性：每种码制有其特定的字符集，每个字符占有一定的宽度，具有一定的校验功能等。同时还具有对不同行的信息自动识别功能，以及处理图形旋转变化点。

在ROS2中，使用aruco_ros功能包来识别二维码，aruco_ros是基于Opencv开发的功能包，由C++ 编写，并提供C++接口。

**生成二维码：**

生成二维码的网址：http://chev.me/arucogen/；可以根据自己的需求生成不同的二维码

本例子中使用的二维码为：

![](img/aruco-0.svg)

**功能实现：**

启动摄像头：

```
ros2 launch astra_camera dabai.launch.py
```

把二维码放到limo的视野范围中，启动二维码识别功能：

```
ros2 launch aruco_ros single.launch.py
```

启动二维码跟踪功能：

```
ros2 run limo_visions move_to_ar
```

### 7.4 yolo识别

使用 Ultralytics YOLO 进行实时对象检测和分割

**功能实现**：

启动摄像头：

```
ros2 launch astra_camera dabai.launch.py
```

启动yolo识别节点：

```
ros2 launch trt_yolo yolov8n_det.launch.py
```

![](./img/yolo.png)

### 7.5 人物跟踪

使用 Ultralytics YOLO 对人物实时识别跟踪

**功能实现**：

启动摄像头：

```
ros2 launch astra_camera dabai.launch.py
```

启动yolo识别节点：

```
ros2 launch limo_person_trt person_detector_trt.launch.py
```

启动人物跟随节点：

```
ros2 run limo_vision_pkg person_follow_node
```

![](./img/yolo_person.png)










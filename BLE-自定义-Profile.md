# Generic Attribute Profile (GATT)
在实现自定义配置文件（custom profile）之前，我们需要熟悉BLE交换信息的方式。 通用属性配置文件Generic Attribute Profile（GATT）定义了如何通过BLE连接交换所有profile信息和用户数据。 所有标准BLE配置文件均基于GATT，并且必须符合它才能正常运行。

GATT定义了两个通信角色：服务器和客户端。

* **GATT 服务器** 存储要传输的数据，并接受来自客户端的GATT请求，命令和确认。
* **GATT 客户端** 通过读，写，通知或指示操作访问远程GATT服务器上的数据。
<div align=center><img src="https://raw.githubusercontent.com/wiki/qdfreqchip/FR801x-SDK/Images/BLE%20Custom%20Profile/gatt_client_server.png?raw=true" width = 50% height = 50%></div>

GATT数据使用组织的属性公开，以描述GATT服务器中可访问的信息。 这些是 **Profile**, **Service**, **Characteristic** 和 **Descriptor**:
   
* **Profiles** 是高层定义，用于确定整个应用程序的行为（比如心率监视器或温度传感器）。 配置文件由一个或多个定义各个功能的服务集成（比如心率监测器需要心率传感器和电池测量单元）。  

* **Services** 由一个或多个**Characteristic**构成（比如心率传感器可能具有心率特征和其他用于传感器位置的特征）。

* **Characteristics** 保存单个传感器监测数据，控制点或其他各种数据，它们是GATT数据库中处理数据的主要元素。 

* **Descriptors** 定义必须如何访问特征，主要是notification模式或indication模式。

<div align=center><img src="https://raw.githubusercontent.com/wiki/qdfreqchip/FR801x-SDK/Images/BLE%20Custom%20Profile/gatt_database_structure.png?raw=true" width = 80% height = 80%></div>

## 定义一个自定义BLE Profile

自定义BLE profile包含自定义服务（Service）和特征值（characteristic）。 它还可以包括SIG定义标准服务和特征值。
### 服务的定义（Services）
创建自定义BLE应用程序时要分析的第一件事是应用程序所需的一组功能。这些功能中的每一个都由自定义服务表示，然后可以使用该服务获取所需的任何数据。
### 特征值的定义 （Characteristics）
接下来，您需要为每个服务定义特征值。 该定义包含以下内容：
* 数据值（Data Value）: 数据值 描述了传输数据的类型和长度。 支持的数据类型包括无符号字节，有符号字节，字，字符串和数组。
* 属性（Property）: 属性 描述了如何访问数据值. 可用选择有 Broadcast, Read, Write, WriteWithoutResponse, Notify, Indicate, SignedWrite, 还有 WritableAuxiliaries.
* 权限（Permissions）: 权限 描述了数据的访问权限。 权限可以有加密（Encryption），身份验证（Authentication）和授权（Authorization）。
* UUID: UUID（128位）是特征值的唯一标识。
### 描述符的定义 （Descriptors）
根据特征值的情况，您可以添加描述符。 这些描述符向用户提供特征值有关的信息。 GATT客户端设备也可以使用它们来启用或禁用notifications 和indications。
## 在SDK中的例程

我们以ble_simple_peripheral项目为例。 该项目包含1个配置文件（Profile），这个Profile有1个服务（Service），具有5个特征值（Characteristic）。

请注意，当使用BLE Scanner等智能手机应用程序浏览服务时，可能会报告128位的UUID，但该项目本身用的是16位UUID。

| Characteristic | UUID | Format | Properties | Profile Source |
| :------         | :--- | :----  | :------    | :------        |
| 1 | 0xFFF1 | 100 Byte | Read/Write | simple_gatt_profile.c |
| 2 | 0xFFF2 | 100 Byte	| Read       | simple_gatt_profile.c |
| 3 | 0xFFF3 | 100 Byte | Write	     | simple_gatt_profile.c |
| 4 | 0xFFF4 | 100 Byte | Notify     | simple_gatt_profile.c |
| 5 | 0xFFF5 | 100 Byte | Authenticated Read/Write | simple_gatt_profile.c |

下图显示了GATT数据库中的相应的配置文件（Profile）的结构：
<div align=center><img src="https://raw.githubusercontent.com/wiki/qdfreqchip/FR801x-SDK/Images/BLE%20Custom%20Profile/example gatt database structure.png?raw=true" width = 100% height = 100%></div>
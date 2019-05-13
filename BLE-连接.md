# BLE 连接

BLE是同步的射频（RF）协议，意味着设备之间的任何传输必须都要严格的进行时间同步。 因此，BLE连接可以被视为设备间一系列时间同步严格的会面，两个连接设备在相同的无线电频率上，同时进行发送和接收信息。 为了使其工作，两个设备必须就接下来在“哪里”（即，在什么频率上）以及何时进行信息收发达成一致。 BLE协议栈处理连接时间同步和跳频。 

BLE连接始终由两个设备组成。 启动连接的设备称为主设备。 该器件还有关于定时和跳频的最终决定权。 另一个设备称为从设备。

## 链路层（Link Layer）

链路层（Link Layer）是蓝牙低功耗协议栈的一部分，用于跟踪和控制设备是否处于连接状态（链接）。 如BLE广播和扫描中所述，为了使BLE设备能够找到彼此，他们必须扫描或做广播。 扫描设备找到可连接广播设备后可以发起连接。 链路层状态转换总结在下图中。
<div align=center><img src="https://raw.githubusercontent.com/wiki/qdfreqchip/FR801x-SDK/Images/BLE%20Connections/gap_state_diagram.png?raw=true" width = 50% height = 50%></div>

如[BLE广播和扫描](https://github.com/qdfreqchip/FR801x-SDK/wiki/BLE-%E5%B9%BF%E6%92%AD%E5%92%8C%E6%89%AB%E6%8F%8F)中所述，蓝牙低功耗设备具有GAP中定义的角色，其可以是以下中的一个或多个：broadcaster，scanner，peripheral或central。 因为只有peripheral和central可以进入连接。 peripheral是能够广播并作为从设备进入连接的设备。 central是可以扫描BLE设备并启动连接的设备。 Central将永远是连接中的主设备。

## BLE 连接事件 （Connection Event）
连接必须由central启动，然后由peripheral接受。 可以从central或peripheral终止连接。

只要两个BLE设备定期交换数据，它们就会保持相连。 它们彼此间的数据交换称为连接事件（Connection Event），每个连接事件都包含至少一次主从设备发送和接收数据。 每个连接事件都由主设备发送和从设备接收开始。 然后从设备发送，主设备接收。
<div align=center><img src="https://raw.githubusercontent.com/wiki/qdfreqchip/FR801x-SDK/Images/BLE%20Connections/connection_event.png?raw=true" width = 100% height = 100%></div> 
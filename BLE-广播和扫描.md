# 广播  
蓝牙设备将广播包（PDU）发送到广播数据，并允许其他设备（扫描仪）查找和连接它们。 广播数据由最多31个字节的用户可配置数据组成。 可以发送另外31个字节作为对扫描请求的扫描响应。 下表列出了四种不同类型的广播包。

| Advertising PDU | Description | Max Adv Data Len | Max Scan Res Len | Allow Connect |
| :------         | :------     | :------          | :------          | :------       |
| ADV_IND         | Used to send connectable undirected advertisement     | 31 bytes | 31 bytes | Yes |
| ADV_DIRECT_IND  | Used to send connectable directed advertisement       | N/A      | N/A      | Yes |
| ADV_SCAN_IND    | Used to send scannable undirected advertisement       | 31 bytes | 31 bytes | No  |
| ADV_NONCONN_IND | Used to send non-connectable undirected advertisement | 31 bytes | N/A      | No  |  

上表显示除了定向广播之外，所有广播模式都使用31个有效负载字节用于广播数据，定向广播使用发起设备的6字节设备地址。 定向广播具有预期的接收设备（扫描仪），而无向广播没有特定的预期接收机。 此外，除了定向和不可连接的广播之外，所有广播类型都能够发送扫描响应。 参见BT Core Spec V4.2 Vol。 6，B部分，第4.4节了解更多信息。

下表总结了可以为广播配置的参数。

| Advertising Parameter | Description | Range   |
| :------               | :------     | :------ |
| Advertising Interval  | Time between the start of two consecutive advertising events | 20ms to 10.24s |
| Advertising Types | Different PDUs are sent for different types of advertising | Connectable undirected, <br>Connectable directed, <br>Scannable undirected, <br>Non-connectable |
| Advertising Channels | Advertising packets are sent on 3 channels. <br>The 3 channels can be used as any different combinations | 37, 38, 39 |  

该设备在三个频道上进行广播宣传。 广播信道是**信道37（2402MHz）**，**信道38（2426MHz）**和**信道39（2480MHz）**。 选择这些信道以最小化来自Wi-Fi信道的干扰。 下图显示了在所有三个频道上投放广播时的广播事件。

<div align=center><img src="https://raw.githubusercontent.com/wiki/qdfreqchip/FR801x-SDK/Images/BLE%20Advertising%20and%20Scanning/adv_channels_diag.png?raw=true" width = 60% height = 60%></div>

请注意，在所有三个通道上发送相同的数据（ADV_IND）。 可以修改设备以仅在所选通道上进行通告。 在较少频道上进行广播将节省功耗，但是使用更多频道将增加对等设备接收分组的可能性。

# 扫描

当未连接时，蓝牙设备可以通过发送广播包来广播其存在，或者扫描附近的广播设备。 扫描设备的过程称为设备发现。 有两种类型的扫描; 主动和被动。 不同之处在于，主动扫描器可以发送扫描请求以请求来自广播设备的附加信息，而被动扫描器只能从广播设备接收数据。 注意，术语“发现”和“扫描”可以互换使用。 下图显示了扫描程序在广播事件期间向广播设备发送扫描请求的顺序。

<div align=center><img src="https://raw.githubusercontent.com/wiki/qdfreqchip/FR801x-SDK/Images/BLE%20Advertising%20and%20Scanning/scanning_flowchart.png?raw=true" width = 50% height = 50%></div> 

在扫描时间方面，您需要熟悉一些参数。 这些参数中的每一个都具有由蓝牙核心规范规定的范围。 时间帧间间隔（T_IFS）是同一信道索引上两个连续分组之间的时间间隔，并且由BLE规范设置为150us。

| Scan Parameter | Description | Range |
| :------        | :------     | :---- |
| Scan Interval | Interval between the start of two consecutive scan windows | 10ms to 10.24s |
| Scan Window | The duration in which the Link Layer scans on one channel | 10ms to 10.24s |
| Scan Duration | The duration in which the device stays in the scanning state |10ms to infinity |

请注意，扫描通道的顺序是不可配置的，设备将分别在通道37（2402 MHz），通道38（2426 MHz）和通道39（2480 MHz）上扫描，并按照每个扫描间隔的顺序进行扫描 由扫描窗口定义的时间。 下图直观地显示了扫描参数：
<div align=center><img src="https://raw.githubusercontent.com/wiki/qdfreqchip/FR801x-SDK/Images/BLE%20Advertising%20and%20Scanning/scanning_diagram.png?raw=true" width = 60% height = 60%></div> 
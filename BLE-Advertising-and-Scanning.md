# Advertising  
Bluetooth devices send advertising packets (PDUs) to broadcast data, and to allow other devices (scanners) to find and connect to them. The advertising data consists up to 31 bytes of user configurable data. An additional 31 bytes can be sent as a scan response to a scan request. There are four different types of advertising packets listed in the table below.  

| Advertising PDU | Description | Max Adv Data Len | Max Scan Res Len | Allow Connect |
| :------         | :------     | :------          | :------          | :------       |
| ADV_IND         | Used to send connectable undirected advertisement     | 31 bytes | 31 bytes | Yes |
| ADV_DIRECT_IND  | Used to send connectable directed advertisement       | N/A      | N/A      | Yes |
| ADV_SCAN_IND    | Used to send scannable undirected advertisement       | 31 bytes | 31 bytes | No  |
| ADV_NONCONN_IND | Used to send non-connectable undirected advertisement | 31 bytes | N/A      | No  |  

The above table shows that all the advertising modes use the 31 payload bytes for advertisement data except directed advertising, which uses the 6-byte device address of the initiating device. Directed advertisements have an intended receiving device (scanner), while undirected advertisements do not have a specific intended receiver. In addition, all the advertising types enable sending a scan response, except for the directed and non-connectable advertising. See BT Core Spec V4.2 Vol. 6, Part B, Section 4.4 for more information.

The following table summarizes the parameters that can be configured for advertising.


| Advertising Parameter | Description | Range   |
| :------               | :------     | :------ |
| Advertising Interval  | Time between the start of two consecutive advertising events | 20ms to 10.24s |
| Advertising Types | Different PDUs are sent for different types of advertising | Connectable undirected, <br>Connectable directed, <br>Scannable undirected, <br>Non-connectable |
| Advertising Channels | Advertising packets are sent on 3 channels. <br>The 3 channels can be used as any different combinations | 37, 38, 39 |  

The device advertises on three channels. The advertising channels are channel **37 (2402 MHz)**, channel **38 (2426 MHz)**, and channel **39 (2480 MHz)**. These channels are selected to minimize interference from Wi-Fi channels. The following diagram shows an advertising event when advertising on all three channels. 
<div align=center><img src="https://raw.githubusercontent.com/wiki/qdfreqchip/FR801x-SDK/Images/BLE%20Advertising%20and%20Scanning/adv_channels_diag.png?raw=true" width = 60% height = 60%></div>  

Note that the same data (ADV_IND) is sent on all three channels. The device can be modified to advertise only on selected channels. Advertising on fewer channels will save power, however using more channels will increase the likelihood of a peer device receiving the packet.

# Scanning

When not connected, Bluetooth devices can either advertise their presence by transmitting advertisement packets or scan for nearby devices that are advertising. This process of scanning for devices is called device discovery. There are two types of scanning; active and passive. The difference is that an active scanner can send a scan request to request additional information from the advertiser, while a passive scanner can only receive data from advertising device. Note that the terms "discovery" and "scanning" may be used interchangeably. The figure below shows the sequence where the scanner sends a scan request to an advertiser during an advertising event.

<div align=center><img src="https://raw.githubusercontent.com/wiki/qdfreqchip/FR801x-SDK/Images/BLE%20Advertising%20and%20Scanning/scanning_flowchart.png?raw=true" width = 50% height = 50%></div>

When it comes to the timing of a scan, there are a few parameters you need to get familiar with. Each of these parameters has a range dictated by the Bluetooth Core Spec. The Time Inter Frame Space(T_IFS) is the time interval between two consecutive packets on the same channel index and is set to 150us by the BLE specification.

| Scan Parameter | Description | Range |
| :------        | :------     | :---- |
| Scan Interval | Interval between the start of two consecutive scan windows | 10ms to 10.24s |
| Scan Window | The duration in which the Link Layer scans on one channel | 10ms to 10.24s |
| Scan Duration | The duration in which the device stays in the scanning state |10ms to infinity |

Note that the order of the scanning channels are not configurable, the device will scan on channel **37 (2402 MHz)**, channel **38 (2426 MHz)**, and channel **39 (2480 MHz)** respectively and in that order on every scanning interval for the length of time defined by the scanning window. The following diagram visually shows the scanning parameters:

<div align=center><img src="https://raw.githubusercontent.com/wiki/qdfreqchip/FR801x-SDK/Images/BLE%20Advertising%20and%20Scanning/scanning_diagram.png?raw=true" width = 60% height = 60%></div> 
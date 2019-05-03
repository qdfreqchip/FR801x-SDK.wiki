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
| Advertising Types | Different PDUs are sent for different types of advertising | Connectable undirected, connectable directed, scannable undirected, non-connectable |
| Advertising Channels | Advertising packets are sent on three channels	Different combinations of channels | 37, 38, 39 |  

The device advertises on three channels. The advertising channels are channel 37 (2402 MHz), channel 38 (2426 MHz), and channel 39 (2480 MHz). These channels are selected to minimize interference from Wi-Fi channels. The following diagram shows an advertising event when advertising on all three channels. 
<div align=center><img src="https://github.com/FreqBLE/Images/blob/master/SDK/BLE%20Advertising%20and%20Scanning/adv_channels_diag.png?raw=true" width = 80% height = 80%>  

<div align=left>Note that the same data (ADV_IND) is sent on all three channels. The device can be modified to advertise only on selected channels. Advertising on fewer channels will save power, however using more channels will increase the likelihood of a peer device receiving the packet.
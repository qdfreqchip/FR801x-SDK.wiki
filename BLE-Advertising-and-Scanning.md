# Advertising  
Bluetooth devices send advertising packets (PDUs) to broadcast data, and to allow other devices (scanners) to find and connect to them. The advertising data consists up to 31 bytes of user configurable data. An additional 31 bytes can be sent as a scan response to a scan request. There are four different types of advertising packets listed in the table below.  

| Advertising PDU | Description | Max Adv Data Len | Max Scan Res Len | Allow Connect |
| :------         | :------     | :------          | :------          | :------       |
| ADV_IND         | Used to send connectable undirected advertisement     | 31 bytes | 31 bytes | Yes |
| ADV_DIRECT_IND  | Used to send connectable directed advertisement       | N/A      | N/A      | Yes |
| ADV_SCAN_IND    | Used to send scannable undirected advertisement       | 31 bytes | 31 bytes | No  |
| ADV_NONCONN_IND | Used to send non-connectable undirected advertisement | 31 bytes | N/A      | No  |
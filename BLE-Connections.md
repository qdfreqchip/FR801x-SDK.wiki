# BLE Connections

BLE is a synchronous radio frequency (RF) protocol, meaning that any transmission between devices must be scheduled. A BLE connection can thus be perceived as a series of meetings where two devices transmit and receive information at the same time, on the same radio frequency. In order for this to work, the devices must agree on where (that is, on what frequency) and when next to meet. BLE Stack handles connection timing and frequency hopping. 

A BLE connection always consists of two devices. The device that initiates the connection is called the master. This device also has the final word on timing and frequency hopping. The other device is called the slave.

## Link Layer

Link Layer is a part of a Bluetooth Low Energy application that keeps track of whether the device is in a connected state (link) or not. As described in [BLE Advertising and Scanning](https://github.com/qdfreqchip/FR801x-SDK/wiki/BLE-Advertising-and-Scanning), in order for BLE devices to find each other, they must either scan or advertise. A scanning device that has found a connectable advertiser can initiate a connection. The Link Layer states are summed up in the following figure.
<div align=center><img src="https://raw.githubusercontent.com/wiki/qdfreqchip/FR801x-SDK/Images/BLE%20Connections/gap_state_diagram.png?raw=true" width = 50% height = 50%></div>

As explained in [BLE Advertising and Scanning](https://github.com/qdfreqchip/FR801x-SDK/wiki/BLE-Advertising-and-Scanning), a Bluetooth Low Energy device has a role defined in GAP, which can be one or more of the following: _Broadcaster, Observer, Peripheral_ or _Central_. As only peripherals and centrals can enter connections. A peripheral is device with the ability to advertise, and enter a connection as the slave. A central is a device that can scan for BLE devices and initiate connections. The central will always be the master in the connection.

## BLE Connection Event
The connection must be initiated by the central and then accepted by the peripheral device. The connection can be terminated from either the master or the slave.

The two BLE devices are connected as long as they periodically exchange data. This exchange is called a _connection event_ and consists of both devices transmitting and receiving info consecutively. Each connection event starts with the master transmitting and the slave receiving. Then the slave transmits and the master receives. 
<div align=center><img src="https://raw.githubusercontent.com/wiki/qdfreqchip/FR801x-SDK/Images/BLE%20Connections/connection_event.png?raw=true" width = 100% height = 100%></div> 
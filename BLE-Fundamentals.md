# Introduction  
[Bluetooth Core Specification Version 4.2](https://www.bluetooth.com/specifications/) allows for two systems of Bluetooth technology: Basic Rate (BR: BR/EDR for Basic Rate/Enhanced Data Rate, also called "classic Bluetooth") and Bluetooth Low Energy(BLE). The Bluetooth Low Energy system was created to transmit small packets of data, while consuming significantly less power than BR/EDR devices.  

# BLE Protocol Stack Basics  
<div align=center><img src="https://github.com/FreqBLE/Images/blob/master/SDK/BLE%20Fundamentals/ble%20protocol%20basic%20structure.png?raw=true" width = 80% height = 80%>  
<div align=center>Figure 1. BLE Protocol Stack.  
<div align=left>Figure 1. shows the BLE protocol stack architecture.  
The Bluetooth Low Energy protocol stack (or protocol stack) consists of the controller and the host. This separation of controller and host derives from the implementation of classic Bluetooth BR/EDR devices, where the two sections are implemented separately. Any profiles and applications sit on top of the GAP and GATT layers of the protocol stack.

The physical layer (PHY) is a 1-Mbps adaptive frequency-hopping GFSK (Gaussian frequency-shift keying) radio operating in the unlicensed 2.4-GHz ISM (industrial, scientific, and medical) band.

The Generic Access Profile (GAP) controls the RF state of the device, with the device in one of five states:

* Standby
* Advertising
* Scanning
* Initiating
* Connected  

Advertisers transmit data without connecting, while scanners scan for advertisers. An initiator is a device that responds to an advertiser with a request to connect. If the advertiser accepts the connection request, both the advertiser and initiator enter a connected state. When a device is connected, it connects as either master or slave. The device initiating the connection becomes the master and the device accepting the request becomes the slave.
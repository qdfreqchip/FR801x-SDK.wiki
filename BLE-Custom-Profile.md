# Generic Attribute Profile
Before implementing a custom profile, we need to be familiarized with the way BLE exchanges information. The Generic Attribute Profile (GATT) establishes how to exchange all profile and user data over a BLE connection. All standard BLE profiles are based on GATT and must comply with it to operate correctly.

GATT defines two communication roles: Server and Client.

* The **GATT Server** stores the data to be transported and accepts GATT requests, commands and confirmations from the client.
* The **GATT Client** accesses data on the remote GATT server via read, write, notify or indicate operations.
<div align=center><img src="https://raw.githubusercontent.com/wiki/qdfreqchip/FR801x-SDK/Images/BLE%20Custom%20Profile/gatt_client_server.png?raw=true" width = 50% height = 50%></div>
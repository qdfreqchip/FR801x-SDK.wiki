# Generic Attribute Profile
Before implementing a custom profile, we need to be familiarized with the way BLE exchanges information. The Generic Attribute Profile (GATT) establishes how to exchange all profile and user data over a BLE connection. All standard BLE profiles are based on GATT and must comply with it to operate correctly.

GATT defines two communication roles: Server and Client.

* The **GATT Server** stores the data to be transported and accepts GATT requests, commands and confirmations from the client.
* The **GATT Client** accesses data on the remote GATT server via read, write, notify or indicate operations.
<div align=center><img src="https://raw.githubusercontent.com/wiki/qdfreqchip/FR801x-SDK/Images/BLE%20Custom%20Profile/gatt_client_server.png?raw=true" width = 50% height = 50%></div>

GATT data is exposed using attributes that are organized to describe the information accessible in a GATT server. These are **Profile**, **Service**, **Characteristic** and **Descriptor**:
   
* **Profiles** are high level definitions that determine the behavior of the application as a whole (i.e. Heart Rate Monitor, or Temperature Sensor). Profiles are integrated by one or more Services that define individual functionalities (i.e. a Heart Rate Monitor requires a Heart Rate Sensor and a Battery Measurement Unit).   

* **Services** are integrated by one or more **Characteristics** for a service (i.e. Heart Rate Sensor might have a characteristic for Heart Rate and other for Sensor Location).  

* **Characteristics** hold individual measurements, control points or other data, they are the main elements in GATT database to handle data. 

* **Descriptors** define how characteristics must be accessed.

<div align=center><img src="https://raw.githubusercontent.com/wiki/qdfreqchip/FR801x-SDK/Images/BLE%20Custom%20Profile/gatt_database_structure.png?raw=true" width = 80% height = 80%></div>
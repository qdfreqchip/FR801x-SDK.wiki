# Generic Attribute Profile (GATT)
Before implementing a custom profile, we need to be familiarized with the way BLE exchanges information. The Generic Attribute Profile (GATT) defines how to exchange all profile information and user data over a BLE connection. All standard BLE profiles are based on GATT and must comply with it to operate correctly.

GATT defines two communication roles: Server and Client.

* The **GATT Server** stores the data to be transported and accepts GATT requests, commands and confirmations from the client.
* The **GATT Client** accesses data on the remote GATT server via read, write, notify or indicate operations.
<div align=center><img src="https://raw.githubusercontent.com/wiki/qdfreqchip/FR801x-SDK/Images/BLE%20Custom%20Profile/gatt_client_server.png?raw=true" width = 50% height = 50%></div>

GATT data is exposed using attributes that are organized to describe the information accessible in a GATT server. These are **Profile**, **Service**, **Characteristic** and **Descriptor**:
   
* **Profiles** are high level definitions that determine the behavior of the application as a whole (i.e. Heart Rate Monitor, or Temperature Sensor). Profiles are integrated by one or more Services that define individual functionalities (i.e. a Heart Rate Monitor requires a Heart Rate Sensor and a Battery Measurement Unit).   

* **Services** are integrated by one or more **Characteristics** for a service (i.e. Heart Rate Sensor might have a characteristic for Heart Rate and other for Sensor Location).  

* **Characteristics** hold individual measurements, control points or other data, they are the main elements in GATT database to handle data. 

* **Descriptors** define how characteristics must be accessed, mostly notification mode, or indication mode.

<div align=center><img src="https://raw.githubusercontent.com/wiki/qdfreqchip/FR801x-SDK/Images/BLE%20Custom%20Profile/gatt_database_structure.png?raw=true" width = 80% height = 80%></div>

## Defining a Custom BLE Profile
A custom BLE profile incorporates custom services and characteristics. It can also include standard services and
characteristics. 
### Defining Services
The first thing to analyze while creating a custom BLE application is the set of functions that the application requires.
Each of these functions is represented by a custom service, which can then be used to obtain any data required. 

### Defining Characteristics
Next, you need to define characteristics for each service. This definition contains the following:
* Data Value: The data value describes the type and the length of the data transferred. Supported data types
include unsigned byte, signed byte, word, character string, and array.
* Property: The property describes how the data value is accessed. Available choices are Broadcast, Read, Write,
WriteWithoutResponse, Notify, Indicate, SignedWrite, and WritableAuxiliaries.
* Permissions: Permissions describe the access permissions for the data. Permission settings are provided for
Encryption, Authentication, and Authorization.
* UUID: The UUID value (128-bit) uniquely identifies the characteristic.
### Defining Descriptors
Depending on the characteristics, you may add descriptors. These descriptors provide information to the user about
characteristics. They can also be used by the GATT client device to enable or disable notifications and indications.

## Example in SDK

Let's take ble_simple_peripheral project as example. This project contains 1 profile, the profile has 1 service, which has 5 characteristics.

Note that when use smart phone apps like BLE Scanner to browse the service, it may report 128 bit UUIDs, but the project is generating 16 bit UUIDs.

| Characteristic | UUID | Format | Properties | Profile Source |
| :------         | :--- | :----  | :------    | :------        |
| 1 | 0xFFF1 | 100 Byte | Read/Write | simple_gatt_profile.c |
| 2 | 0xFFF2 | 100 Byte	| Read       | simple_gatt_profile.c |
| 3 | 0xFFF3 | 100 Byte | Write	     | simple_gatt_profile.c |
| 4 | 0xFFF4 | 100 Byte | Notify     | simple_gatt_profile.c |
| 5 | 0xFFF5 | 100 Byte | Authenticated Read/Write | simple_gatt_profile.c |

Below diagram shows the profile in GATT database structure:
<div align=center><img src="https://raw.githubusercontent.com/wiki/qdfreqchip/FR801x-SDK/Images/BLE%20Custom%20Profile/example gatt database structure.png?raw=true" width = 100% height = 100%></div>
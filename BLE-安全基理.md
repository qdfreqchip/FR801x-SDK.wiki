# 低功耗蓝牙的安全
为了确保通过蓝牙低功耗技术的通信始终是安全和受保护的，该技术提供了多种机制，以确保数据的可信度，完整性，隐私和加密。

## 低功耗蓝牙安全技术的概述
蓝牙规范定义了安全功能以保护用户的数据和身份。 低功耗蓝牙技术使用的安全功能符合NIST或FIPS认证。  

蓝牙低功耗技术提供三种基本安全服务：

* 身份验证和授权（Authentication and Authorization）：在设备之间建立可信关系
* 加密和数据保护（Encryption and Data Protection）：保护数据完整性和机密性
* 隐私和机密（Privacy and Confidentiality）：防止设备跟踪

蓝牙安全模型包括五个安全功能：

* 配对（Pairing）：创建共享密钥的过程
* 绑定（Bonding）：存储配对期间创建的密钥，以便以后使用
* 设备验证（Device authentication）：验证存储的密钥
* 加密（Encryption）：数据机密性
* 消息完整性（Message integrity）：防止数据更改

Security Manager 主要负责：

* 配对（Pairing）
* 密钥分发（Key distribution）
* 生成哈希和短期密钥（Generating hashes and short term keys）  

另一方面，链路层（Link Layer）负责数据加密和解密。

蓝牙低功耗安全功能可以防止无线通信中的以下常见威胁：

**中间人保护 Man-in-the-Middle Protection**  
中间人（MITM）攻击需要能够监视，更改或将消息注入通信。例如，这可以通过主动窃听来完成，其中攻击者在两方之间监听和中继消息，这两方认为通过私有连接彼此直接通信，该私有连接实际上完全由攻击者控制。如果设备通过使用密钥输入或带外配对方法配对，则蓝牙低功耗技术可提供针对MITM攻击的保护。或者，LE安全连接和数字比较配对方法可用于使用蓝牙4.2或更新标准的设备。 

**防止被动窃听 Protection against Passive Eavesdropping**  
被动窃听意味着某人被动地倾听（例如通过使用嗅探器）来与他人交流。为了防止被动窃听，LE Secure Connection使用ECDH公钥加密技术，它可以提供非常高的强度来抵御被动窃听攻击，因为它允许通过不安全的通道进行密钥交换。 

**隐私保护 Privacy Protection**  
由于大多数蓝牙低功耗设备具有与它们相关联的地址并且地址在广告包中携带，因此可以将地址与设备相关联以便跟踪它们。蓝牙低功耗技术中的隐私功能和频繁更改的地址可用于防止跟踪。

## 配对（Pairing），加密（Encryption）和隐私 （Privacy）  
### 配对 （Pairing）和绑定（Bonding）  
蓝牙配对是涉及各方交换其身份信息以建立信任关系并生成用于数据交换的加密密钥的过程。蓝牙低功耗技术提供多种配对选项，具体取决于应用的安全要求。

蓝牙低功耗标准版本4.0和4.1使用安全简单配对模型，用户可以根据设备的输入/输出功能从Just Works，Passkey Entry和带外机制中选择一种方法。

在蓝牙低能耗标准版本4.2中，安全性通过新的LE安全连接配对模型，添加数字比较方法以及引入椭圆曲线Diffie-Hellman（ECDH）密钥交换算法得到增强。

下表总结了双方之间可以使用的关联模型，具体取决于其支持的I / O功能（蓝牙规范版本4.2 [第1卷，A部分] 5.4.1关联模型）。

术语配对意味着安全密钥的生成和交换，术语绑定是指安全密钥的存储，以便以后可以使用它们。

<div align=center><img src="https://raw.githubusercontent.com/wiki/qdfreqchip/FR801x-SDK/Images/BLE%20Security%20Fundamentals/pairing method.PNG?raw=true" width = 80% height = 80%></div>
<div align=center><img src="https://raw.githubusercontent.com/wiki/qdfreqchip/FR801x-SDK/Images/BLE%20Security%20Fundamentals/pairing method 2.PNG?raw=true" width = 80% height = 80%></div>

### 加密 （Encryption）
蓝牙低功耗技术使用AES-CCM加密技术进行加密，加密由蓝牙低功耗控制器执行。此加密函数使用FIPS-1971中定义的AES-128位块密码生成128位加密。


### 隐私 （Privacy）
蓝牙低功耗技术还支持一项功能，该功能会降低在一段时间内跟踪蓝牙低功耗设备的能力。这是通过频繁更改蓝牙设备地址来实现的。更改地址称为公共地址，绑定设备可以从公共地址解析私有（不变）地址。

为了解析私有地址，设备需要先预先绑定。公共地址是使用设备的IRK（身份解析密钥）生成的。在上一个配对或绑定过程中已更换。

在蓝牙4.0和4.1标准中，私有地址在主机上解析并生成。在蓝牙4.2和更新的标准中，私有地址在控制器处被解析和生成，而不涉及主机。
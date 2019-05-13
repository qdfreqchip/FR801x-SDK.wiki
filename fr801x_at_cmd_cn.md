# 开发板IO连线及固件下载  
* UART0作为AT指令及透传通信的引脚，PC5为TX, PC4为RX； UART1作为LOG打印接口，PA3为TX, PA2为RX
* 固件可以从[SDK/examples/at_cmd/prebuilt](https://github.com/qdfreqchip/FR801x-SDK/tree/master/examples/at_cmd/prebuilt)下载

# AT指令列表及解释
* AT指令的主要列表如下图所示:
   <div align=center><img src="https://raw.githubusercontent.com/wiki/qdfreqchip/FR801x-SDK/AT_CMD_list.png" width = 100% height = 100%></div>  
* 如上图所示，如果指令后加问号，说明是Get指令，如果后面接等号，说明是Set指令。具体的指令列表及相应的解释如下：<br>
  **(设备名称)  AT+NAME** `AT+NAME=FR801x_BLE_NO1` <br><br>
  **(MAC地址)  AT+MAC**   `AT+MAC=112233AABBCC` <br><br>
  **(Mode设置)  AT+MODE**   
                * `AT+MODE=S` (Slave) <br>
                * `AT+MODE=M` (Master) <br>
                * `AT+MODE=B` (Advertising) <br>
                * `AT+MODE=U` (OTA Upgrade) 在这种模式下芯片不会睡眠<br>
                * `AT+MODE=I` (Idle) <br>
                * `AT+MODE=C` (Connecting) <br>
                * `AT+MODE=X` (Scan) <br><br>

  **(Get版本信息)  AT+CIVER**   `AT+CIVER?` 这个命令只有Get<br><br>
  **(AT串口设置)   AT+UART**    `AT+UART=115200,8,0,1` 波特率，数据位，校验位，停止位<br><br>
  **(重启设备)     AT+Z**       `AT+Z` <br><br>
  **(Get链路状态)     AT+LINK**       `AT+LINK?` <br><br>
  **(Set睡眠状态)    AT+SLEEP**       <br>
                * `AT+SLEEP=S` 进入睡眠状态 <br>
                * `AT+SLEEP=E` 退出睡眠状态 <br><br>
  **(添加连接)  AT+CONNADD** `AT+CONNADD=112233AABBDD` <br>
  **(发起连接)  AT+CONN**    `AT+CONN=112233AABBDD` <br><br>
  **(设置UUID)  AT+UUID**    <br>
                 * `AT+UUID=AA+128位UUID` <br>
                 * `AT+UUID=BB+128位UUID` <br>
                 * `AT+UUID=CC+128位UUID` <br><br>
  **(断开连接)     AT+DISCONN**       `AT+DISCONN` <br><br>
  **(保存配置)     AT+FLASH**       `AT+FLASH` <br><br>
  **(进入透传模式)     AT++++**       `AT++++` <br><br>
  **(设置自动透传)     AT+AUTO+++**       <br>
                 * `AT+AUTO+++=Y`<br>
                 * `AT+AUTO+++=N` <br><br>
  **(设置发射功率)     AT+POWER**       `AT+POWER=N` N为数组下标{0x28,0x13,0x10,0x08,0x04,0x02} <br><br>
  **(设置广播间隔)     AT+ADVINT**       `AT+ADVINT=N` N为数组下标{80,160,320,800,1600,3200}<br><br>



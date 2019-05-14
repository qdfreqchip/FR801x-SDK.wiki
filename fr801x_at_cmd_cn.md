# 开发板IO连线及固件下载  
* UART0作为AT指令及透传通信的引脚，PC5为TX, PC4为RX； UART1作为LOG打印接口，PA3为TX, PA2为RX
* 固件可以从[SDK/examples/at_cmd/prebuilt](https://github.com/qdfreqchip/FR801x-SDK/tree/master/examples/at_cmd/prebuilt)下载

# AT指令列表及解释
* AT指令的主要列表如下图所示:
   <div align=center><img src="https://raw.githubusercontent.com/wiki/qdfreqchip/FR801x-SDK/AT_CMD_list.png" width = 100% height = 100%></div>  
* 如上图所示，如果指令后加?，说明是Get指令，如果后面接等号，说明是Set指令。具体的指令列表及相应的解释如下：<br>
  **(设备名称)  AT+NAME** `AT+NAME=FR801x_BLE_NO1<CR><LF>` <br><br>
  **(MAC地址)  AT+MAC**   `AT+MAC=112233AABBCC<CR><LF>` <br><br>
  **(Mode设置)  AT+MODE**   
                * `AT+MODE=S<CR><LF>` (Slave) <br>
                * `AT+MODE=M<CR><LF>` (Master) <br>
                * `AT+MODE=B<CR><LF>` (Advertising) <br>
                * `AT+MODE=U<CR><LF>` (OTA Upgrade) 在这种模式下芯片不会睡眠<br>
                * `AT+MODE=I<CR><LF>` (Idle) <br>
                * `AT+MODE=C<CR><LF>` (Connecting) <br>
                * `AT+MODE=X<CR><LF>` (Scan) <br><br>

  **(Get版本信息)  AT+CIVER**   `AT+CIVER?<CR><LF>` 这个命令只有Get<br><br>
  **(AT串口设置)   AT+UART**    `AT+UART=115200,8,0,1<CR><LF>` 波特率，数据位，校验位，停止位<br><br>
  **(重启设备)     AT+Z**       `AT+Z<CR><LF>` <br><br>
  **(Get链路状态)     AT+LINK**       `AT+LINK?<CR><LF>` <br><br>
  **(Set睡眠状态)    AT+SLEEP**       <br>
                * `AT+SLEEP=S<CR><LF>` 进入睡眠状态 <br>
                * `AT+SLEEP=E<CR><LF>` 退出睡眠状态 <br><br>
  **(添加连接)  AT+CONNADD** `AT+CONNADD=112233AABBDD<CR><LF>` <br>
  **(发起连接)  AT+CONN**    `AT+CONN=112233AABBDD<CR><LF>` <br><br>
  **(设置UUID)  AT+UUID**    <br>
                 * `AT+UUID=AA+128位UUID<CR><LF>` <br>
                 * `AT+UUID=BB+128位UUID<CR><LF>` <br>
                 * `AT+UUID=CC+128位UUID<CR><LF>` <br><br>
  **(断开连接)     AT+DISCONN**       `AT+DISCONN<CR><LF>` <br><br>
  **(保存配置)     AT+FLASH**       `AT+FLASH<CR><LF>` <br><br>
  **(进入透传模式)     AT++++**       `AT++++<CR><LF>` <br><br>
  **(设置自动透传)     AT+AUTO+++**       <br>
                 * `AT+AUTO+++=Y<CR><LF>`<br>
                 * `AT+AUTO+++=N<CR><LF>` <br><br>
  **(设置发射功率)     AT+POWER**      `AT+POWER=N<CR><LF>` N为0：5db, 1：2.5db, 2：0db, 3：-5db, 4：-10db, 5：-17db <br><br>
  **(设置广播间隔)     AT+ADVINT**     `AT+ADVINT=N<CR><LF>` N为0：50ms, 1：100ms, 2：200ms, 3：500ms, 4：1000ms, 5：2000ms<br><br>



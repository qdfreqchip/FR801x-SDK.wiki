# 开发板IO连线及固件下载  
* UART0作为AT指令及透传通信的引脚，PC5为TX, PC4为RX； UART1作为LOG打印接口，PA3为TX, PA2为RX
* 固件可以从examples\at_cmd\prebuilt下载

# AT指令列表及解释
* AT指令的主要列表如下图所示:
<div align=center><img src="https://raw.githubusercontent.com/wiki/qdfreqchip/FR801x-SDK/AT_CMD_list.png" width = 60% height = 60%></div>  
* 如上图所示，如果指令后加问号，说明是Get指令，如果后面接等号，说明是Set指令。具体的指令列表及相应的解释如下：
** AT+NAME (设备名称)
** <div align=center>AT+NAME=FR801x_BLE_NO1</div>




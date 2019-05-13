# Setting up Building Environment  
* Download [Keil](https://www.keil.com/) v5.22 or plus and install it.
* Open exmaple code in the folder examples. For instance, examples\ble_peripheral\ble_simple_peripheral\proj\ble_simple_peripheral.uvprojx is the sample project for simple BLE Peripheral.
* Click Project->Build Target to build the project. If you want to rebuild the whole project, please click Project->Rebuild all target files.
* Binary image ble_simple_peripheral.bin is generaged in the folder examples\ble_peripheral\ble_simple_peripheral\proj\Output

# Flash Programming
* Run the programming tool in the folder tools\flash_programming. fr801x_flash_4Mb.exe is for FR8016A and FR8018A. fr801x_flash_2Mb.exe is for FR8012 and FR8017.
* This tool use UART to program the flash, Pin_PA2 is RX and Pin_PA3 is TX
* The major screen of the flashing tools is as below:
<div align=center><img src="https://raw.githubusercontent.com/wiki/qdfreqchip/FR801x-SDK/FlashProgrammingToolMain_en.PNG" width = 60% height = 60%></div>  
* Import DAT file which means the binary image file
* Choose COM Port of EVM board and baud rate can be 115200 or 57600
* Click the button “Open”, the current status is changed to be "Waiting for Connection"  
<div align=center><img src="https://raw.githubusercontent.com/wiki/qdfreqchip/FR801x-SDK/FlashProgrammingToolWaitForConnect_en.PNG" width = 60% height = 60%></div>
* Reset EVM board, it will start to flash the binary image automatically. While it's done, you'll see as below:
<div align=center><img src="https://raw.githubusercontent.com/wiki/qdfreqchip/FR801x-SDK/FlashProgrammingToolSucceeded_en.PNG" width = 60% height = 60%></div>
* Click the button "Write all the contents", while it's finished, the tool shows a succeeded message

# Structure of Directories
* drivers: All the APIs about device peripherals 
* examples: Sample codes including project and application source codes
* libs: FR801x BLE library
* osal: OS related APIs
* stack: source codes for BLE stack including the profiles and the adaptor layer between application and lower layer stack
* tools: PC tools for FR801x: flash programming tool and patch for Keil debugging on FR801x

# J-Link SWD Debugging
* Patching FR801x script: Copy tools\script\FR801X.FLM to C:\Keil_v5\ARM\Flash
* Open sample project, then choose Options->Debug
* Set J-Link type as J-LINK/J-TRACE and click the button "Settings"
* Siwtch to tab "Flash Download", then click the button "Add" to choose the Algorithm "FR8010 512kB Flash" or "FR8010 256kB Flash"
* Pin_PC6(SWCLK) and Pin_PC7(SWD) are used for SWD debugging

# UART Debugging
The same as Flash Programming, Pin_PA2(RX) and Pin_PA3(TX) are working as UART printing PINs by default.

# Function user_proj_main_before_ble_ini()
This function is run before BLE stack initialized. The recommendation is to configure BLE MAC address here.

# Function user_proj_main()
This is the entry function for the application layer. The developer implements the source codes of application layer from this function.

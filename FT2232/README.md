<img width="1187" height="556" alt="图片" src="https://github.com/user-attachments/assets/2e17572a-10cb-480d-bb5d-2338efce6371" />FT2232HQ为双通道USB转JTAG、串口、SPI、I2C、GPIO等功能
使用python库可灵活使用

https://pypi.org/project/pyftdi/

https://github.com/eblot/pyftdi

硬件设计上，
通道A引出了ADBUS0-ADBUS3共计四个引脚，可配置为JTAG、串口、SPI、I2C、GPIO等功能
I2C模式，可通过操作ACBUS7使能板载模拟开关实现TDO和TDI短接，只需连接TCK作为SCL,TDO作为SDA
UART模式，只有RTS和CTS，无DTR

通道B引出了BDBUS0-BDBUS4共计五个引脚，可配置为JTAG、串口、SPI、I2C、GPIO等功能
I2C模式，需在外部引脚短接TDO和TDI实现，需连接TCK作为SCL,TDO和TDI短接作为SDA
UART模式，只有RTS和CTS，无DTR


JTAG模式板载了EEPROM，可烧录Digilent 的xilinx 调试器信息，用于vivado识别。

<img width="341" height="755" alt="图片" src="https://github.com/user-attachments/assets/beb80e47-5a49-4919-81b5-b327144cf4bc" />



连接器定义
<img width="1187" height="556" alt="图片" src="https://github.com/user-attachments/assets/9f3498b2-f6f1-47d2-8190-234dc5cff0ae" />

部分芯片的RESET和BOOT管脚为1.8V电平
FT2232H的VCCIO配置为了3.3V电平，
先拉高或拉低BOOT，然后拉低RESET后再拉高RESET，芯片进入BOOT模式

比如K210，RESET是固定1.8V电平，BOOT管脚是3.3V或者1.8V电平
K230的RESET和BOOT管脚是固定1.8V电平。

所以连接BOOT和RESET的管脚需配置为开漏模式,释放的时候管脚电平，由目标芯片的BOOT和RESET电平决定。

为了便于其他软件或者脚本操作，使用串口模式的RTS和DTR两个管脚分别连接控制RESET和BOOT
且为了统一true和flase操作，对RTS和DTR的输出，先使用反相器进行取反，再驱动NMOS输出。

<img width="1007" height="597" alt="图片" src="https://github.com/user-attachments/assets/2ec7d669-bac4-46c9-be9e-f6d93f5ff500" />


release中上传了交互式BOM，可以便于查看3D PCB和器件信息

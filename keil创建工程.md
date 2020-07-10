### 1.创建工程  
![创建工程](https://raw.githubusercontent.com/wiki/xiayushidai/blog/keil/keil_creat.webp)  
### 2.为了工程代码简洁，建立如下目录，将工程放到pro目录中
```
init:配置文件
out:输出文件
src:源代码
pro:工程文件
```
![创建工程](https://raw.githubusercontent.com/wiki/xiayushidai/blog/keil/dir_creat.webp)  
### 3.选择cpu型号  
因为我使用的单板为mini2440,所以选择的芯片是三星的s3c2440  
![创建工程](https://raw.githubusercontent.com/wiki/xiayushidai/blog/keil/board.webp)  
### 4.工程创建完毕
![创建工程](https://raw.githubusercontent.com/wiki/xiayushidai/blog/keil/total.webp)  
### 5.编写代码  
将src下，自己写的代码添加到工程中。
![创建工程](https://raw.githubusercontent.com/wiki/xiayushidai/blog/keil/add.webp)  

以上步骤工程建立完毕，如果要编译程序，且让程序运行到单板行，还需要以下步骤。
***

### 6.option配置  
**配置outout**  
可以通过select folder for object,将生成物重定向到out目录  
![创建工程](https://raw.githubusercontent.com/wiki/xiayushidai/blog/keil/option_output.webp)  
**配置user**  
按照图片进行设置  
```
C:\Keil\ARM\ARMCC\bin\fromelf.exe --bin -o ../out/@l.bin ../out/@l.axf     //目录换成自己的。
```
![创建工程](https://raw.githubusercontent.com/wiki/xiayushidai/blog/keil/option_user.webp)

### 7.进行编译  
编译成功，在out目录下，生成led.bin和led.axf文件  
![创建工程](https://raw.githubusercontent.com/wiki/xiayushidai/blog/keil/compile.webp)  
![创建工程](https://raw.githubusercontent.com/wiki/xiayushidai/blog/keil/result.webp)  

### 8.烧写程序   
对于mini2440,一般通过minitool工具，将程序烧录到nor flash运行  
a.将switch拨到下方，上方为nand flash，下方为nor flash
b.打开单板电源开关
c.通过usb线将单板和pc机相连
这样minitool显示单板处于连接状态  
选择bin文件，执行下载运行，这时程序就在mini2440的裸机上跑起来了。  
可以看到led灯变换。  
![创建工程](https://raw.githubusercontent.com/wiki/xiayushidai/blog/keil/tools.webp)


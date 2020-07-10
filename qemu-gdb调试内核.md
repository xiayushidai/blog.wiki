### 1.编译内核源码  
 
> **a.下载内核源码**  
> 源码地址：[http://mirrors.aliyun.com/linux-kernel/](http://mirrors.aliyun.com/linux-kernel/)  
> 最好下载与当前系统内核版本相近的版本，容易编译成功。  
>       
> **b.生成.config配置文件**
> ```
> make menuconfig
> ```
> 注意一定要打开DEBUG_CONFIG_INFO开关，否则编出来的内核没有调试信息。  
> ![内核编译选项](https://raw.githubusercontent.com/wiki/xiayushidai/blog/kernel/kernel_config.png)  
>   
> **c.编译**
> ```
> make -j4
> ```
> 编译过程中，可能会遇到一些错误，可以参考另一篇文章解决。[编译内核错误解决](https://github.com/xiayushidai/blog/wiki/deepin%E4%B8%8B%E7%BC%96%E8%AF%91%E5%86%85%E6%A0%B8%E5%87%BA%E9%94%99%E8%A7%A3%E5%86%B3)

> 编译结束后，会生成bzImage和vmlinux  
> 因为有调试选项，所以生成的文件比较大。
> ```
> zhangjg@zhangjg-PC:/home/work/linux-4.19.1$ ls -lai vmlinux
> 541319 -rwxr-xr-x 1 zhangjg zhangjg 539666144 Jul  6 20:13 vmlinux
> zhangjg@zhangjg-PC:/home/work/linux-4.19.1$ ls -lai arch/x86/boot/bzImage 
> 941054 -rw-r--r-- 1 zhangjg zhangjg 5203824 Jul  6 20:13 arch/x86/boot/bzImage
>```

### 2.编译qemu
 
> **a.下载源码**  
> 地址：[https://download.qemu.org/](https://download.qemu.org/)
> 建议下载比较新的版本。  
>   
> **b.编译**
> ```
> ./configure
> sudo make
> sudo make install
> ```
> 在执行过程中，可能会遇到报错，缺少某个包，通过dpkg search和apt install命令查找和下载软件包
> 执行完make install后，在terminal输入qemu，能通过tab键补全，说明qemu安装成功。  
>  ![tab 补全qemu命令](https://raw.githubusercontent.com/wiki/xiayushidai/blog/kernel/qemu.png)
>  
### 3.下载gdb。
> 这个比较容易，可以直接下载
> ```
> apt-get install gdb
> ```
> 如果不嫌麻烦，可以下载gdb源码，自己编译。
  
### 4.通过busybox建立最小文件系统
> 这个篇幅有点长，已经放到单独的文章中介绍。[制作简单文件系统](https://github.com/xiayushidai/blog/wiki/%E5%88%B6%E4%BD%9C%E7%AE%80%E5%8D%95%E7%9A%84%E6%96%87%E4%BB%B6%E7%B3%BB%E7%BB%9F)

截止到现在，所有的准备工作已经完成。
***

### 5.qemu+gdb调试内核  
> 在之前的四个步骤中，已经准备好了全部的工具，下面就可以使用QEMU+GDB进行内核调试了。  
>    
> **运行如下命令：**  
> ```
> qemu-system-x86_64 -kernel /home/work/linux-4.19.1/arch/x86/boot/bzImage -initrd /home/work/initramfs.img -smp 2  -S -s -append nokaslr   //换成自己的路径
> ```
> 一定要添加-S -S -append nokaslr
> 参数介绍  
> ```
>-kernel 是指定一个大内核文件，当仁不让的是bzImage。
>-initrd 是指定一个 initrd.img文件，这个文件就是我们使用busybox生成的initramfs.img。
>-smp 可以从名字猜想，它是给qemu指定几个处理器，或者是几个线程<嗯，大概意思就thread吧>。
>-gdb则是启动qemu的内嵌gdbserver，监听的是本地tcp端口1234—如果这样写： -gdb tcp:192.168.1.100:1234 ，似乎也是没问题的。
>-S 就是挂起gdbserver，让gdb remote connect it
>-s 默认使用1234端口进行远程调试，和-gdb tcp::1234类似。
>-m 2048 指定内存大小为2048M
> ```
> 执行命令后，启动qemu终端，如下所示：  
> ![qemu终端](https://raw.githubusercontent.com/wiki/xiayushidai/blog/kernel/terminal.png)  
> qemu终端卡住，等待程序运行。  
>    
> **此时打开另外一个终端，执行**
> ```
> gdb /home/work/linux-4.19.1/vmlinux   //启动调试
> target remote:1234                    //默认端口1234,进行远程连接
> b start_kernel                        //内核中C语言入口
> c                                     //执行c后，上面qemu程序运行
> ```
> ![gdb](https://raw.githubusercontent.com/wiki/xiayushidai/blog/kernel/gdb.png)  

这时发现内核代码已经断在了start_kernel处。
大功告成。


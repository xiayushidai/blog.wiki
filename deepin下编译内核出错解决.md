### 一.缺少某个.h文件，如<openssl/openssl.h>文件  
> 解决方法  
> 1.通过dpkg -S 查看这个文件在哪个软件包中。  
> ```
> zjg@zjg-PC:~/Desktop$ dpkg -S opensslv.h
> libssl-dev:amd64: /usr/include/openssl/opensslv.h
> ```
> 2.安装软件包
> ```
> apt-get install libssl-dev  
> ```
> 3.查看此包中文件的安装路径，一般是/usr/include/openssl
> ```
> dpkg -L libssl-dev
> ```
> 4.将文件拷贝到内核根目录文件
> ```
> cp /usr/include/openssl/opensslv.h  内核根目录/include/openssl
> ```

***
### 二.缺少某个包
> 这种情况比较容易处理，直接通过apt-get install +软件包 解决，
> 不知道软件包的，通过apt-cache searc +key workd查找。

***

### 三.遇到证书问题
```
make[2]: *** No rule to make target 'debian/certs/benh@debian.org.cert.pem', needed by 'certs/x509_certificate_list'。 停止。
```
> 1.打开.config文件  
> 2.将下面三个CONFIG注释掉
> ```
> # CONFIG_MODULE_SIG_ALL is not set
> #CONFIG_MODULE_SIG_KEY="certs/signing_key.pem"
> #CONFIG_SYSTEM_TRUSTED_KEYS=""
```

持续更新...
## 系统安装/网络设置/权限更改<br>
-修改用户权限 /etc/group
    Wheel： *:0：root， name
-修改dns
    /etc/resolv.conf
    nameserver 180.76.76.76

## 时区/同步时间<br>
    bsdconfig 设置时区
    ntpdate 1xx.1xx.1xx.3

## 软件安装<br>
  ### apache 安装  <br>
   #pkg install apache24 <br>
  -配置文件位置：<br>
    /usr/local/etc/apache24/httpd.conf <br>
 -缺省的主目录：<br>
    /usr/local/www/apache24/data     <br>
-启动   <br>
     apachectl onestart 或<br>
     service apache24 onestart  <br>
-开机启动  <br>
    /etcrc.con    <br>
     apache24_enable="YES"  <br>
### php56  安装   <br>
    #pkg install php56 mod_php56  php56-extensions <br>
-还需要在apache的配置文件httpd.conf(文件位置见上)中加入以下语句：<br>
   {{{{
     DirectoryIndex index.php index.html <br>
    <FilesMatch "\.php$">       <br>       
        SetHandler application/x-httpd-php  <br>       
    </FilesMatch>        <br>
    <FilesMatch "\.phps$">    <br>
        SetHandler application/x-httpd-php-source  <br>
    </FilesMatch>    
}}}}
<br>



     


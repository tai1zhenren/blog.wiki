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

     


Welcome to the blog wiki!
##Centos：

###网卡

    /etc/sysconfig/network-scripts/ifcfg-eth0    (0-n)

修改项目  

     | BOOTPROTO = static  (dhcp)
      
     | ONBOOT = YES

###DNS

    /etc/resolv.conf

###网关

    /etc/syscofig/network

###ssh登录

    yum install opensssh  openssh-client

    chkconfig sshd on

###防火墙

    /etc/sysconfig/iptables


###启动级别

    cat /etc/inittab       

    chkconfig --levels 235 mysqld on


###文件操作

    tar -xzvf  xxx-yyy.tar.gz   解压文件

    rpm -iv    xxx.rpm         安装，显示安装信息

    rpm -ivh xxx.rpm          安装，显示信息进度

###smb服务器连接

    mount -o userame=name '//ip/files' /home/income   

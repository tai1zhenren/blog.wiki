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




### 网卡

    /etc/rc.conf

    ifconfig_em0="inet 192.168.x.x netmask:255.255.255.0

    hostname="name.server"

    defaultroute="192.168.1.1"

    sshd_enable = "YES"  

### DNS

    /etc/resolv.conf

###交互安装

    bsdinstall     安装

    bsdconfig      配置

###用户权限修改

    /etc/group

    wheel：* ：0 ：root,username

###软件安装

    /usr/sbin/pkg

    portsnap fetch extract

    pkg install xxx

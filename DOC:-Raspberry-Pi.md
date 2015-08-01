## 连接树莓派

### 同局域网下查看树莓派ip

```
nmap  -sP 192.168.1.0/24
```

## 基础设置

### 网络

#### 设置静态ip
打开`/etc/network/interfaces`文件，修改eth0的设置：

```
# iface eth0 inet dhcp
# 将eth0设置的static的，并设置ip与网关
iface eth0 inet static
address 192.168.1.88
netmask 255.255.255.0
gateway 192.168.1.1
```
### Begining
扫描一个ip：
```
nmap 192.168.1.1
```

然后你就能看到该地址有哪些端口是打开的了：
```
Starting Nmap 6.25 ( http://nmap.org ) at 2014-09-16 21:40 CST
Nmap scan report for 192.168.1.1
Host is up (0.014s latency).
Not shown: 996 closed ports
PORT   STATE    SERVICE
21/tcp filtered ftp
22/tcp filtered ssh
23/tcp open     telnet
80/tcp open     http

Nmap done: 1 IP address (1 host up) scanned in 4.46 seconds
```
关于端口状态(STATE)，可以参照这里的文档：http://nmap.org/man/zh/man-port-scanning-basics.html

### ip表达式
```
# 扫描192.168.1.1, 192.168.1.2, 192.168.1.3三个主机
nmap 192.168.1.1,2,3

# 扫描192.168.1.1至192.168.1.100共一百个主机
nmap 192.168.1.1-100

# 100*256
nmap 192.168.1-100.*

# 扫描整个子网络
nmap 192.168.1.0/24
```

### 使用文件内容
```
nmap -iL list.txt
```

文件格式如下：
```
192.168.1.1
192.168.1.0
```

### 排除某些ip
```
nmap 192.168.1.0/24 --exclude 192.168.1.1-10

# 排除文件
nmap 192.168.1.0/24 --excludefile list.txt
```
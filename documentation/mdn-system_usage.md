# Login info
login: root

# Syslog location
`/var/log/messages`
Usage:
`cat /var/log/messages | grep aesd`


# IP
ip addr is static 192.168.86.100
```
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST> mtu 1500 qdisc noop qlen 1000
    link/ether 88:a2:9e:ad:e4:7c brd ff:ff:ff:ff:ff:ff
3: wlan0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast qlen 1000
    link/ether 88:a2:9e:ad:e4:7e brd ff:ff:ff:ff:ff:ff
    inet 192.168.86.100/24 scope global wlan0
       valid_lft forever preferred_lft forever
    inet6 fe80::8aa2:9eff:fead:e47e/64 scope link 
       valid_lft forever preferred_lft forever
```

# SSH
`ssh root@192.168.86.100`

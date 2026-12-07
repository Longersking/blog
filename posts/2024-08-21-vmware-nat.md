---
title: VMware虚拟机nat无法联通主机
date: 2024-08-21
category: 技术文章
tags: [环境与排障]
link: https://blog.longersking.site/p/2024-08-21-vmware-nat/
source: csdn
original_url: https://blog.csdn.net/longwanlian/article/details/141403723
---
## VMware在nat模式下主机无法ping通虚拟机

### 原因：

1. 虚拟机和对应的网卡不在一个网段
2. 虚拟机开启了防火墙

### 解决方法：

1. 首先判断虚拟机的网络 ip 是否和网卡在一个网段上。

   判断虚拟机使用的网卡：

   ![在这里插入图片描述](https://blog.longersking.site/assets/b2af82fd40548d31.webp)

2. NAT 模式在 VMware 虚拟机中一般只有一个对应的网卡：

   ![在这里插入图片描述](https://blog.longersking.site/assets/bdfcb81d6cd82f60.webp)

3. 如图，笔者的 NAT 网卡为 VMnet8，ip 地址为 192.168.52.0；对应的网关 ip 在宿主机中可查（Windows 系统使用 `ipconfig`，Linux 系统为 `ifconfig`）：

   ![在这里插入图片描述](https://blog.longersking.site/assets/f7a790caa1924bf7.webp)

4. 此时可判断为在一个网段上；如果无法互通，则为上述原因二，只需关闭防火墙即可。

5. 若不在一个网段，可推测为上述原因一：手动配置虚拟机 ip 地址和网卡 ip 地址在一个网段即可，或者将网卡 ip 地址配置为与虚拟机 ip 地址同一网段。

场景：某台服务器，经常跑训练crash
解决方案：重新安装操作系统

kvm登录，独占模式，输入bmc的ip、用户名和密码：
![image](https://github.com/jianyunchao/mindlearning/assets/43231325/4369e302-c63c-4d06-9d00-f2b9917162f1)
![image](https://github.com/jianyunchao/mindlearning/assets/43231325/af858266-350d-4a8e-96c4-04579d9e15de)

ubuntu下载镜像：
https://ubuntu.com/download/server
arch看本地系统安装arm还是x86，下载对应服务器版

挂载本地镜像到服务器：
![image](https://github.com/jianyunchao/mindlearning/assets/43231325/f19be315-0c81-4fa9-8cd0-345c406e6e81)
![image](https://github.com/jianyunchao/mindlearning/assets/43231325/df9e0e69-7898-4069-b7a2-975473db0262)

浏览器登录bmc平台，设置系统启动项引导介质为光驱：
系统管理（配置）-》BIOS设置（系统启动项）
![image](https://github.com/jianyunchao/mindlearning/assets/43231325/f46f9660-cd26-4f35-b80a-ef4ed6f07562)

强制重启：
![image](https://github.com/jianyunchao/mindlearning/assets/43231325/0f268a98-a2e8-46a8-8cb2-a5cfc0c3fd37)

重启开始黑屏，等待几分钟后进入安装页面，30s选择时间，选择第一个：
![image](https://github.com/jianyunchao/mindlearning/assets/43231325/1e8b11b9-1610-4021-9e88-4068254c5ca3)

![image](https://github.com/jianyunchao/mindlearning/assets/43231325/4ff4a0a9-a0b5-4543-b9fd-cc5d07819d4c)


![image](https://github.com/jianyunchao/mindlearning/assets/43231325/d47ac267-18fa-4d28-976f-8894f9841897)

![image](https://github.com/jianyunchao/mindlearning/assets/43231325/00ea635b-9f0c-43d2-b5bf-6e9245fb3397)

![image](https://github.com/jianyunchao/mindlearning/assets/43231325/324dc738-0589-4bd5-870c-39ae966bf8b1)

![image](https://github.com/jianyunchao/mindlearning/assets/43231325/cd226a8a-9607-49eb-b54b-8a991ea8e1ff)

![image](https://github.com/jianyunchao/mindlearning/assets/43231325/75292700-e369-4442-a15b-2c1109b3a5a5)

![image](https://github.com/jianyunchao/mindlearning/assets/43231325/9a926664-e0f9-4b73-9c4c-6759d618e450)

![image](https://github.com/jianyunchao/mindlearning/assets/43231325/b7cb446e-a7c4-46c8-b3ed-e236181b7129)

![image](https://github.com/jianyunchao/mindlearning/assets/43231325/a5a68c1f-b7d8-4d32-9f40-975138c3956d)

![image](https://github.com/jianyunchao/mindlearning/assets/43231325/df7d4d3a-5714-440a-b7cd-e5d37736131e)

![image](https://github.com/jianyunchao/mindlearning/assets/43231325/98136da7-c43a-4dec-afc3-4b31cb09cd7a)

装好之后“reboot now”重启

![image](https://github.com/jianyunchao/mindlearning/assets/43231325/20acc066-858c-4068-bea9-b3a7afdbd0bd)

断开光驱，按enter键重启

用预设的username和password登录
![image](https://github.com/jianyunchao/mindlearning/assets/43231325/d9afae0a-598a-4542-954c-b45281a76a0e)

设置密码，就是root的密码，然后su root，用新设置的密码登录
sudo passwd

更新apt-get索引
apt-get update

开发配套工具安装
- 网络工具
apt install net-tools
- c/c++构建相关
apt install build-essential
apt install cmake
apt install dkms
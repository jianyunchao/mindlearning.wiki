参考：https://zhuanlan.zhihu.com/p/592432247

## 1、在浏览器上通过业务口ip进入iBMC的管理页面（自行获取自己的ip和账密）

![image](https://github.com/user-attachments/assets/acd1ad18-a524-4f9a-b9fb-bb4cc2f97e79)

## 2、在iBMC上通过虚拟控制台去管理服务器的操作系统

![image](https://github.com/user-attachments/assets/b7226a7d-cd1b-4cec-b0a8-ed91f8a9f32c)

## 3、进入虚拟控制台（HTML5网页访问）重启服务器

![image](https://github.com/user-attachments/assets/93984dd4-a881-4bf6-acd6-978166a76376)

## 4、强制重启

![image](https://github.com/user-attachments/assets/d695db0f-4e02-452a-8572-e8f9468e4df1)

## 5、进入启动项选择，没有的话在这个自检页面下方读秒后按一次“Esc”键

![image](https://github.com/user-attachments/assets/340b1262-1cd0-4567-a3d1-8c2051776daa)

![image](https://github.com/user-attachments/assets/fb2a3213-7187-4c13-a229-4b2bb3b0c259)

## 6、在启动项选择按e进入grub

![image](https://github.com/user-attachments/assets/81022256-1101-4139-b44c-c3dadea27ec6)

## 7、根据不同系统编辑配置，在linux开头那行，最后条件systemd.debug-shell=1,然后按ctrl+x进入内存文件系统

![image](https://github.com/user-attachments/assets/205bfe4e-32e0-4223-8bf2-0396d60797ee)

## 8、上一步按完ctrl+x后系统自动运行，等待自检进入操作系统，出现登录再按atl+F9进入文件系统，就是root用户了

```id```

## 9、当前已经是root用户，直接使用passwd修改root密码

```passwd```

## 10、reboot重启搞定

```reboot```



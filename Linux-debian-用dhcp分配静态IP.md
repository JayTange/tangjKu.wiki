### 第一步
- 输入 halt 
- 关机

### 第二步
- 删除其他网络适配器，只留一个
- 并选用nat模式

### 第三步
- 输入 cd/ect/network,进入到network此目录
- 输入 vim interfaces，编辑状态
- 将iface eth0 inet static 改成 iface eth0 inet dhcp 其他全部删掉
- 保存退出

### 第四步
- 输入 /etc/init.d/networking restart  重启网络

### 第五步
- 输入 ifconfig 查看分配的静态ip
1. 首先查看是否安装vsftp
* * rpm -q vsftpd
* * vsftpd-3.0.2-10.el7.x86_64 (显示也就安装成功了)
2. 没有安装进行安装
* * yum install -y vsftpd
3. 启动vsftp
* * service vsftpd start
4. 开启vsftp服务
* * systemctl start vsftpd.service 
5. 设置vsftp开机启动项
* * systemctl enable vsftpd.service
6. 建立ftp用户
* * useradd -d 目录 -s /bin/nologin 用户名  （目录自己定）
* * password 用户名 （输入两次密码即可）
7. 设置用户权限
* * chown -R 用户名 目录 （chown -R test /var/public_root）
* * service vsftpd restart (重启)
8. 修改ftp上传目录
* * 编辑/etc/vsftpd/vsftpd.conf 加入  chroot_local_user=yes ，chroot_list_enable=yes，
* * chroot_list_file=/路径/vsftpd.chroot_list，这里的路径你可以自己指定，之后你要到指定的路径下面创建vsftpd.chroot_list文件
* * 然后把用户名放在这个文件中就可以改变ftp目录了，重启。

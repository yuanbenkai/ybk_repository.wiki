## 安装mySQL
1. 在Linux/UNIX上安装Mysql
  * 检测系统是否自带安装Mysql：（Centos）
    * rpm -qa|grep mysql
  * 如果你系统有安装，那可以选择进行卸载
    * rpm -e mysql   //普通删除模式
    * rpm -e --nodeps mysql //强力删除模式，使用上面命令删除时，提示有依赖的其他文件，则用该命令可以对其进行强力删除
  * 安装mysql
    * yum install mysql
    * yum install mysql-server
    * yum install mysl-devel
  * 启动mysql
    * service mysqld start
   **注意** 
    * 如果是 CentOS 7 版本，由于 MySQL数据库已从默认的程序列表中移除，可以使用 mariadb 代替：
    * yum install mariadb-server mariadb
   * mariadb数据库的相关命令是：
     * systemctl start mariadb  #启动mariaDB
     * systemctl stop mariadb   #停止mariaDB
     * systemctl restart mariadb #重启mariaDB
     * systemctl enable mariadb  #设置开机启动
2. 验证mysql安装
   * mysql登录
     * mysql -uroot -p           #mysql初始没有密码
3. mysql权限管理
   * 创建用户
     * CREATE USER 'username'@'host' IDENTIFIED BY 'password';
       * 说明: username 你将创建的用户名
             * host 指定该用户在哪个主机上可以登录，本地是localhost，任意远程主机登录用%
             * password 该用户的登录密码，密码可以为空
   * 授权
     * GRANT privileges ON databasename.tablename TO 'username'@'host';
       * 说明: privileges 用户的操作权限，如SELECT，INSERT，UPDATE等，如果要授予所的权限则使用ALL
             * databasename 数据库名
             * tablename 表名，如果要授予该用户对所有数据库和表的相应操作权限则可用*表示，如*.*
   * 设置与更改用户密码
     * SET PASSWORD FOR 'username'@'host' = PASSWORD('newpassword');
     * 如果是当前用登录户：
       * SET PASSWORD = PASSWORD('newpassword');
   * 撤回用户的权限
     * REVOKE privileges ON databasename.tablename FROM 'username'@'host';
   * 删除用户
     * DROP USER 'username'@'host';
   * 刷新数据库权限
     * flush privileges;
  



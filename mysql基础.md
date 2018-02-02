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
3. 
  



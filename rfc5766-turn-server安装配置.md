## 1、下载
    wget http://turnserver.open-sys.org/downloads/v3.2.5.2/turnserver-3.2.5.2.tar.gz
## 2、安装
    sudo apt-get install libssl-dev
    sudo apt-get install libevent-dev
    sudo apt-get install libpq-dev
    sudo apt-get install mysql-client
    sudo apt-get install libmysqlclient-dev
    sudo apt-get install libhiredis-dev
    sudo apt-get install mysql-server
    tar -zxvf turnserver-3.2.5.2.tar.gz
    cd turnserver-3.2.5.2/`
    ./configure --prefix=/opt/turnserver-3.2.5.2
    make
    sudo make install
##  3、配置
### 3.1、db
    mysql -uroot -p123456 -e "create user 'turn'@'localhost' identified by 'turn';create database turn;grant all on turn.* to 'turn'@'localhost';flush privileges;"
    mysql -pturn -u turn turn < turndb/schema.sql
## 3.2、添加用户
    bin/turnadmin -a -M "host=localhost dbname=turn user=turn password=turn" -u gorst -r north.gov -p hero 
# 4、启动
    ./turnserver --mysql-userdb="host=localhost dbname=turn user=turn password=turn connect_timeout=30" --external-ip *.*.*.*/172.*.*.*
为了支持webrtc需要在安装包下的/home/ubuntu/turnserver-3.2.5.2/examples/etc这个目录下执行如下指令：

    /opt/turn/bin/turnserver -a -M "host=localhost dbname=turn user=turn password=turn" -X 54.*.*.*/172.*.*.* -r north.gov -o
# 5、测试
自带工具测试：

    ./turnutils_uclient -n 1000 -m 10 -y -l 170 -z 15 $@ 54.*.*.*

使用第三方的libnice测试：

    ./simple-example 0 54.*.*.*
会获取本地的信息，发给对端，填写对端发来的信息
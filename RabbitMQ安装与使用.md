rabbitmq-c

C语言的AMQP库，PHP中AMQP扩展的依赖
安装
// 下载
wget https://github.com/alanxz/rabbitmq-c/releases/download/v0.8.0/rabbitmq-c-0.8.0.tar.gz
tar zxvf rabbitmq-c-0.8.0.tar.gz
cd rabbitmq-c-0.8.0
./configure --prefix=/usr/local/rabbitmq-c-0.8.0
make
make install
amqp

PHP扩展
安装
// 下载
wget http://pecl.php.net/get/amqp-1.9.4.tgz
tar zxvf amqp-1.9.4.tgz
cd amqp-1.9.4
phpize
./configure --with-php-config=/usr/local/php/bin/php-config --with-amqp --with-librabbitmq-dir=/usr/local/rabbitmq-c-0.8.0
// mac编译可能出现amqp_ssl_socket.h not found的问题，需要从rabbitmq-c目录下直接copy过来即可
make
make install
// 将amqp.so写入php.ini
php-amqplib

PHP操作RabbitMQ的操作类，可以理解为客户端

使用方法请参考Lsf框架使用手册中的相关章节

 
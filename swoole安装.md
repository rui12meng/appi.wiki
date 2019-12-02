### 版本
PHP 7.2.9 + Swoole 4.4.7

### 下载Swoole安装包并进行编译安装
wget https://github.com/swoole/swoole-src/archive/v4.4.7.tar.gz
tar zxvf v4.4.7.tar.gz
cd swoole-src-4.4.7
phpize
./configure --with-php-config=/usr/local/php729/bin/php-config
make
make install

### 修改php.ini文件打开swoole扩展
extension=swoole.so

### 使用Swoole写一个简单的http协议的server进行测试
server.php

* <?php

$http = new swoole_http_server("127.0.0.1", 9501);

$http->on("start", function ($server) {

    echo "Swoole http server is started at http://127.0.0.1:9501\n";

});

$http->on("request", function ($request, $response) {

    $response->header("Content-Type", "text/plain");

    $response->end("Hello World\n");

});

$http->start();

### 启动server进行测试
php server.php
curl http://127.0.0.1:9501
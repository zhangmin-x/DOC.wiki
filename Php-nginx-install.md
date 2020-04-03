# Ubuntu 16.4

## 约定

* Ningx 安装目录为 /usr/local/openresty
* PHP 安装目录为 /usr/local/php{大版本}/ 如 /usr/local/php7/
* 网站用户名: www




## Nginx 安装

### 安装

1. 下载依赖包

> pcre 8.39 nginx rewrite 模块的依赖

> https://ftp.pcre.org/pub/pcre/pcre-8.39.tar.gz

```
wget https://ftp.pcre.org/pub/pcre/pcre-8.39.tar.gz

```

2. 安装依赖

```
# 安装openssl
sudo apt-get install libssl
sudo apt-get install libssl-dev
```

3. 下载openresty（nginx)

> 当前使用版本为1.11.2.5

> https://openresty.org/download/openresty-1.11.2.5.tar.gz

```
# 下载
wget https://openresty.org/download/openresty-1.11.2.5.tar.gz

#解压
tar -zvxf openresty-1.11.2.5.tar.gz

cd openresty-1.11.2.5

#配置

./configure --prefix=/usr/local/openresty/nginx --with-pcre=/home/software/web/deps/pcre-8.39 --with-http_ssl_module

# 编译
make 

# 安装
sudo make install

```

### 问题

1. you need to have ldconfig in your PATH env when enabling luajit.

> 找不到ldconfig，ldconfig有时候会在/sbin/目录下，但该目录不在环境变量中，无法执行。只需要执行  

```
whereis ldconfig
export PATH=$PATH:{whereis 返回的路径}
```


## MySql

```
# 一定要记住设置的密码

sudo apt-get install mysql-server

sudo apt-get install mysql-client

sudo apt-get install libmysqlclient-dev

```


## PHP

> PHP 环境配置  

* php-fpm
* pdo_mysql
* mysqli
* redis
* imagemagick
* zip
* gd2
* mbstring

1. 依赖安装

```
sudo apt-get install autoconf
sudo apt-get install libxml2-dev
sudo apt-get install libjpeg-dev
sudo apt-get install libpng-dev
sudo apt-get install libfreetype6-dev
sudo apt-get install libmcrypt-dev

```

2. 下载PHP

> 版本 7.1.* 使用7.1大大版本下的最新的可用版本

> http://cn2.php.net/get/php-7.1.18.tar.gz/from/this/mirror

```
wget http://cn2.php.net/get/php-7.1.18.tar.gz/from/this/mirror
```

2. 安装PHP

```
./configure --prefix=/usr/local/php7/ --with-mysqli --enable-mysqlnd --with-pdo_mysql --enable-ftp --enable-sockets --enable-calendar --enable-mbstring --with-mcrypt --with-mhash --with-libxml-dir --enable-bcmath --with-openssl --enable-zip --with-freetype-dir=/usr/lib64/ --with-jpeg-dir=/usr/lib64/ --with-png-dir=/usr/lib64/ --with-zlib --with-curl --enable-fpm --with-gd

```


### 问题及解决

1. configure: error: libxml2 not found. Please check your libxml2 installation.

> sudo apt-get install libxml2-dev

2. configure: error: jpeglib.h not found.

> sudo apt-get install libjpeg-dev

3. configure: error: png.h not found.

> sudo apt-get install libpng-dev

4. configure: error: freetype-config not found.

> sudo apt-get install libfreetype6-dev

5. configure: error: mcrypt.h not found. Please reinstall libmcrypt.

> sudo apt-get install libmcrypt-dev


## redis

```
sudo apt-get install redis-server



```

## imagemagick

```
sudo apt-get install imagemagick
sudo apt-get install libmagickcore-dev libmagickwand-dev

# 从pecl下载imagemagick扩展包

phpize 

./configure --with-php-config = {php-config PATH}

make make install

```


## 配置

1. php

> php配置文件位于 php 安装目录的 lib/php.ibi 
> 首次安装需要从php安装包中 复制到 lib/php.ini

* 修改最大上传文件大小为500M

```
# 修改这两处

upload_max_filesize = 500M

post_max_size = 500M

```

2. php-fpm


```
# 修改启动的用户和用户组

user = web
group = web

# 设置最大子进程数

max_child_process = 10

# 取消pid的注释

# 取消log的注释

```

3. nginx 配置

> 在nginx conf 目录下创建conf.d目录

* 修改nginx.conf文件为以下内容

```

user  nobody;
worker_processes  1;

#error_log  logs/error.log;
#error_log  logs/error.log  notice;
#error_log  logs/error.log  info;

#pid        logs/nginx.pid;


events {
    worker_connections  1024;
}


http {
    include       mime.types;
    default_type  application/octet-stream;

    #log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
    #                  '$status $body_bytes_sent "$http_referer" '
    #                  '"$http_user_agent" "$http_x_forwarded_for"';

    #access_log  logs/access.log  main;

    sendfile        on;
    #tcp_nopush     on;

    #keepalive_timeout  0;
    keepalive_timeout  65;

    #gzip  on;
    
   include conf.d/*.conf;

}

```


* 在conf.d目录下创建文件，如 www.example.conf ,并配置

**模板如下**：

```
server {
        # 监听的端口
        
        listen   8888;
        
        #虚拟主机域名或IP
        
        server_name 112.35.56.143;

        #charset koi8-r;

        # 日志，可配置日志级别
        access_log  logs/ip.access.log  main;
        
        # 服务器访问的根目录
        
        root   /home/web/domains/EmR_Web/public/;
        index  index.php index.html index.htm;

        # 上传文件的大小
        client_max_body_size    500m;

         
        location / {
                try_files $uri $uri/ /index.php?$query_string;
        }

        location ~ .*\.(php|php5)?$ {
              fastcgi_pass  127.0.0.1:9000;
              fastcgi_param  domain $server_name;
              fastcgi_index index.php;
              include fastcgi.conf;
        }

        location ~ .*\.(gif|jpg|jpeg|png|bmp|swf)$
        {
            expires      30d;
        }

        location ~ .*\.(js|css)?$
        {
            expires      1h;
        }
        
        # deny access to .htaccess files, if Apache's document root 
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #    deny  all;
        #}
    }

```

## Composer 安装

> Compoer 是PHP的包管理工具

**注意**：要将php的bin目录加入到环境变量中

```

## 进入 /usr/local/src 目录

sudo php -r "readfile('https://getcomposer.org/installer');" | php

#链接到/usr/bin下

sudo ln -s /usr/local/src/composer.phar /usr/bin/composer

## 加速，配置中国镜像
composer config -g repo.packagist composer https://packagist.phpcomposer.com

```

## NodeJs安装

```
## 进入 /usr/local/src 目录

## 下载Nodejs

## 解压

## 创建软连接 到 /usr/bin/
## 需要创建软连接的文件为 ： npm , node 


## 安装 Cnpm

sudo npm install -g cnpm --registry=https://registry.npm.taobao.org


## 然后将 cnpm 软连接到 /usr/bin/



```


## 运维需要输出的

1. 服务器登录方式
2. mysql 用户名及密码
3. 已经创建好的www用户及用户目录
4. 可以执行的 php、node、npm、cnpm、composer命令
5. 已经可使用的公网端口
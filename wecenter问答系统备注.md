* 1.php7.2已经放弃了mcrypt扩展，导致wecenter在7.2下无法正常使用登录功能
* 2.nginx.conf 添加rewrite index.php
* `   location / {
*             try_files $uri $uri/ /index.php$is_args$args;
*         }
* `

* 3.先创建数据库wecenter
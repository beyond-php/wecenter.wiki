1. php7.2已经放弃了mcrypt扩展，导致wecenter在7.2下无法正常使用登录功能
1.  nginx.conf 添加rewrite index.php
1.  `   location / {
1.              try_files $uri $uri/ /index.php$is_args$args;
1.          }
1.  `

1. 先创建数据库wecenter
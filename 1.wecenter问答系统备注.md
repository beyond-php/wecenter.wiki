###  php7.2已经放弃了mcrypt扩展，导致wecenter在7.2下无法正常使用登录功能 php-7.0.31下测试正常
###  nginx.conf 添加rewrite index.php
`location / {
             try_files $uri $uri/ /index.php$is_args$args;
         }`

### 先创建数据库wecenter
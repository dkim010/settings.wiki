* 이쁘고 thumbnail 때문에 사용하기 편하다.
* php
  * `yum install php php-gd`
    * php-gd가 없으면 thumbnail 표시가 안된다.
* [h5ai](https://larsjung.de/h5ai/)
  * 위 링크에서 다운 받은 후에, DocumentRoot에 넣자
* `www/_h5ai/public/index.php`
  * MIN_PHP_VERSION을 적절하게 수정
* `www/_h5ai/private/conf/options.json`
  * 적절하게 수정
* apache httpd.conf
```
LoadModule php5_module modules/libphp5.so
AddHandler php5-script .php
AddType text/html .php
<IfModule php5_module>
    php_admin_flag engine on
</IfModule>
<IfModule dir_module>
    DirectoryIndex index.html /_h5ai/public/index.php
</IfModule>
<Directory ...>
    AllowOverride FileInfo AuthConfig Limit Indexes
    Options Indexes FollowSymLinks MultiViews
</Directory>
```
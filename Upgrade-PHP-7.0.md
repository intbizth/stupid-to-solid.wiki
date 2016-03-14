How to upgrade to php 7.0

***

* brew update
* brew upgrade
* xcode-select --install
* brew unlink php55
* brew install php70 php70-intl php70-imagick php70-apcu
* php --ini
* จะเจอไฟล์ config เปิดด้วย sublime
* subl /usr/local/etc/php/7.0/php.ini
* แก้ date.timezone = Asia/Bangkok (ลบ ;)
* แก้ memory_limit = 1024M
* sudo apachectl restart 
* php -v 

 OK! 😛

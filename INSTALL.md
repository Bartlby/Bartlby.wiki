# INSTALLATION
This document tries to guide you through the installation process of bartlby.

If you have any question email: helmut@bartlby.org

## Requirements
a webserver which is able to serve php pages, i.e.: http://httpd.apache.org/

* php >= 5.0 (development box is running a php5 series)
* mysql-devel (mysql.h etc..)
* mysqlclient10-devel
* php-devel

## Getting Source Code
```
cd /usr/local/src
mkdir bartlby-X.Y.Z
cd bartlby-X.Y.Z
git clone --recursive https://github.com/Bartlby/Bartlby.git
cd Bartlby```
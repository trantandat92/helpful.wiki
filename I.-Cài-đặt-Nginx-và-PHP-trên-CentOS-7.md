# **1. Thêm repo cần thiết**

**CentOS 7/6.5/5.10 EPEL repository**

`yum install epel-release`

**CentOS 7/6.5/5.10 Nginx repository**

**> CentOS 7**

`rpm -Uvh http://nginx.org/packages/centos/7/noarch/RPMS/nginx-release-centos-7-0.el7.ngx.noarch.rpm`

**> CentOS 6**

`rpm -Uvh http://nginx.org/packages/centos/6/noarch/RPMS/nginx-release-centos-6-0.el6.ngx.noarch.rpm`

**> CentOS 5**

`rpm -Uvh http://nginx.org/packages/centos/5/noarch/RPMS/nginx-release-centos-5-0.el5.ngx.noarch.rpm`

# 2. Cài đặt Nginx, PHP
**CentOS 7/6.5/5.10**

**PHP 5.3**

yum install -y nginx php-fpm php-common

**PHP 5.4**

yum --enablerepo=remi install -y nginx php-fpm php-common

**PHP 5.5**

yum --enablerepo=remi,remi-php55 install -y nginx php-fpm php-common

**PHP 5.6**

yum --enablerepo=remi,remi-php56 install -y nginx php-fpm php-common

**PHP 7.0**

yum --enablerepo=remi,remi-php70 install -y nginx php-fpm php-common

**PHP 7.1**

yum --enablerepo=remi,remi-php71 install -y nginx php-fpm php-common
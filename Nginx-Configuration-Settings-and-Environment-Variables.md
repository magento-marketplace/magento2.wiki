# Nginx 1.1.19

Magento 2 can be installed on Nginx, and the following configuration settings are required in the "Server block". This is equivalent to "virtual hosts" in Apache.
For site a site "example.com" create file /etc/nginx/sites-available/example.com
add the following lines:

```
upstream fastcgi_backend {
   server   unix:/var/run/php5-fpm.sock;
}
server {
   listen 80;
   server_name example.com;

   set $MAGE_ROOT /path/to/magento/root/dir/;
   set $MAGE_MODE default;
  
   include /path/to/magento/root/dir/nginx.conf.sample;
}

```
If required, developer mode can be enabled using the following variable 

```
# Magento 2 Developer mode 
set $MAGE_MODE developer;
```
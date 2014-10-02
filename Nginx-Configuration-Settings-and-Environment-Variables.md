# Nginx 1.1.19
Magento 2 can be installed on Nginx, and the following configuration settings are required in the "Server block". This is equivalent to "virtual hosts" in Apache.

For site a site "example.com" create a copy of `</etc/nginx/sites-available/default as /etc/nginx/sites-available/example.com>`

Then modify the new file with text editor and modify the following lines:
```
location /setup {
try_files $uri $uri/ @setuphandler;
}

# Rewrite Setup's Internal Requests
location @setuphandler {
rewrite /setup /setup/index.php;
}

location / {
    try_files $uri $uri/ @handler;
}
```
and add the following lines:
```
 # Rewrite Internal Requests
 location @handler {
         rewrite / /index.php;
 }

 # Rewrite magento2 static files
 location /pub/static {
         rewrite ^/pub/static/(.*)$ /pub/static.php?resource=$1? last;
 }
```
In the same file, uncomment lines starting with `<location ~ .\php$ {>` as shown
```
location ~ \.php$ {
         fastcgi_split_path_info ^(.+\.php)(/.+)$;
         fastcgi_pass unix:/var/run/php5-fpm.sock;
         fastcgi_index index.php;
         include fastcgi_params;
 }
```
Also, add the following line before the end of the php section
```
fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
```
If required, developer mode can be enabled using the following environment variable
```
# Magento 2 Developer mode
fastcgi_param MAGE_MODE "developer";
```
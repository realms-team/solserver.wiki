Here is the Nginx configuration we use for the solserver:

```
server {
    listen 443 ssl;

    server_name sol.paris.inria.fr;

    ssl_certificate     /etc/ssl/certs/sol.paris.inria.fr.crt;
    ssl_certificate_key /etc/ssl/certs/sol.paris.inria.fr.key;
    ssl_protocols       TLSv1.2 TLSv1.1 TLSv1;
    ssl_ciphers         HIGH:!aNULL:!MD5;
    ssl_dhparam /etc/ssl/certs/dhparam.pem;

    location / {
        rewrite ^ https://$server_name/grafana$request_uri? permanent;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
    location /map/ {
        proxy_pass https://localhost:8081/;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
    location /dev/ {
        proxy_pass https://localhost:8082/;
        rewrite  ^/map/(.*)  /$1 break;
        proxy_set_header Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
    }
    location /grafana/ {
        proxy_pass http://localhost:3000;
        rewrite  ^/grafana/(.*)  /$1 break;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }

```
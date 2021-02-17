The recommended way to run Faraday is using SSL via Nginx
## Nginx

!!! info ""
    New Faraday release 3.14 will generate ngnix configuration automatic

#### Installing Nginx

You can find a detailed guide on how to install nginx  in the [official Nginx documentation]

#### Configurating Faraday to use Nginx

After installing and configuring Nginx, Faraday setup should be as follows:

* For Faraday Server:
  * Faraday Server on port `5985` using HTTP. You can find this configuration inside the file `/home/faraday/.faraday/config/server.ini` in section **[faraday_server]**.
  * Web UI using `https://example_domain:port/_ui`

* For Faraday Client:
  * GTK using HTTPS (`/home/faraday/.faraday/config/user.xml`) and run:

```
faraday-client --cert path_to_cert(PEM format)
```

**Note:** For both cases, Nginx on port `80` redirecting to HTTPS.

#### Generating Certificates

In order to generate self signed certificates, run the following command:

```
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/faraday.key -out /etc/ssl/faraday.crt
```

Be sure to type the Common Name of this certificate. If you don't type a Common Name, then Faraday GTK will not be launched.

For further information about certificates, follow this [link].

#### Sample Configuration Files

First, replace your nging.conf file with the following configuration example:

### /etc/nginx/nginx.conf
```
user www-data;
worker_processes auto;
pid /run/nginx.pid;
include /etc/nginx/modules-enabled/*.conf;

events {
    worker_connections 768;
}

http {
    include /etc/nginx/mime.types;
    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;

    access_log /var/log/nginx/access.log;
    default_type application/octet-stream;
    error_log /var/log/nginx/error.log;
    keepalive_timeout 65;

    tcp_nopush on;
    tcp_nodelay on;
    types_hash_max_size 2048;

    sendfile on;
    server_names_hash_bucket_size 64;
    server_name_in_redirect off;
    server_tokens off;

    ssl_protocols TLSv1.2;
    ssl_prefer_server_ciphers on;
}
```

Below you can find a sample config file for Nginx. Use this same configuration by pasting it inside the folder `/etc/nginx/sites-enabled/` and naming the file as you want.

### /etc/nginx/sites-enabled/faraday
```
map $sent_http_content_type $expires {
    default                    off;
    text/html                  max;
    text/css                   max;
    application/javascript     max;
    ~image/                    max;
}

server {
    server_name YOUR_SERVER_NAME;
    listen 443 ssl http2;
    listen [::]:443 ssl ipv6only=on;

    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
    add_header X-XSS-Protection "1; mode = block";
    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-Content-Type-Options nosniff;
    client_max_body_size 250M;

    ssl on;
    ssl_session_cache shared:SSL:50m;
    ssl_certificate           /etc/ssl/certs/nginx.crt;
    ssl_certificate_key       /etc/ssl/private/nginx.key;

    location / {
        alias /opt/faraday/lib/python3.8/site-packages/faraday/server/www/;
    }
    location /_api/ {
        proxy_pass http://localhost:5985/_api/;
        proxy_redirect http:// $scheme://;
        proxy_read_timeout 600;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Ssl on;
    }
    location /websockets {
        proxy_http_version 1.1;
        proxy_pass http://localhost:9000/websockets;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}

server {
    server_name YOUR_SERVER_NAME;
    if ($host = YOUR_SERVER_NAME) {
        return 301 https://$host$request_uri;
    }
    listen 80 ;
    listen [::]:80 ;
    return 404;
}
```


!!!info "Troubleshooting"
    To ensure that the issue is not with your certificates, test from the command line using
        ```
        curl -k -v https://127.0.0.1:5984/
        ```

    You can test your certificates separately using:
        ```
        openssl s_server -key <keyfile> -cert <certfile> -www
        ```

    Make sure that when you create the certificate the commonName field contains the name of your domain.  
    If for any chance you get an error stating "SSL certificate validation failure" when running GTK, re-generate the certificate and run again.  
    
    If you install Faraday with PyPI or GitHub the `location /` of `/etc/nginx/sites-enabled/faraday` will be different, adjust it
        ```
        location / {
                alias /opt/faraday/lib/python3.8/site-packages/faraday/server/www/;
            }
        ```

### Websocket SSL setup

When you are using Nginx with SSL, you need to configure websockets to use the same certificate as Nginx. In order to do that, you will need add the following information to the file `/home/faraday/.faraday/config/server.ini`:

```
[websocket_ssl]
keyfile = /etc/ssl/faraday.key
certificate = /etc/ssl/faraday.crt
enabled = true
```

Once you have added the information above, restart the server by running:

```
systemctl restart faraday-server
```

### Certificate signed with internal CA.

If you are using a certificate signed by a internal CA you need follow the next steps for connect the **Faraday Client** to the server using this certificate

For example, with the following CA chain:

Root CA (root.crt) -> intermediate CA (intermediate.crt) -> server cert (server.crt)

Take all three certs in PEM format and append in one file:
```
cat root.crt intermediate.crt server.crt > bundle.crt
```

Execute faraday:
```
faraday-client --cert bundle.crt
```
[official Nginx documentation]:https://www.nginx.com/resources/wiki/start/topics/tutorials/install/
[link]:https://www.digitalocean.com/community/tutorials/how-to-create-a-self-signed-ssl-certificate-for-nginx-in-ubuntu-18-04

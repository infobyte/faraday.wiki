The recommended way to run Faraday using SSL is through NGINX.
## NGINX

#### Installing NGINX

You can find a detailed guide on how to install it in the [official NGINX documentation](https://www.nginx.com/resources/wiki/start/topics/tutorials/install/).

#### Configurating Faraday to use NGINX

After installing and configuring NGINX, Faraday's setup should be as follows:

* For Faraday Server:
  * Faraday Server on port `5985` using HTTP. You can find this configuration inside the file `~/.faraday/config/server.ini` in section **[faraday_server]**.
  * Web UI using `https://example_domain:port/_ui`

* For Faraday Client:
  * GTK using HTTPS (`~/.faraday/config/user.xml`) and run:

        $ faraday-client --cert path_to_cert(PEM format)

**Note:** For both cases, NGINX on port `80` redirecting to HTTPS.

#### Generating Certificates

In order to generate self signed certificates, run the following command:

    $ sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/faraday.key -out /etc/ssl/faraday.crt

Be sure to type the Common Name of this certificate. If you don't type a Common Name, then Faraday GTK will not be launched.

For further information about certificates, follow this [link](https://www.digitalocean.com/community/tutorials/how-to-create-a-self-signed-ssl-certificate-for-apache-in-ubuntu-16-04).

#### Sample Configuration Files

Below you can find both sample config files for NGINX. You can use this same configuration by pasting it inside the folder `/etc/nginx/sites-enabled/` and naming the file as you want.          

```/etc/nginx/nginx.conf```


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

      ssl_protocols TLSv1.2; # Dropping SSLv3, ref: POODLE
      ssl_prefer_server_ciphers on;

      # https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=773332
  }

        # config to enable HSTS(HTTP Strict Transport Security) https://developer.mozilla.org/en-US/docs/Security/HTTP_Strict_Transport_Security
        # to avoid ssl stripping https://en.wikipedia.org/wiki/SSL_stripping#SSL_stripping
        add_header Strict-Transport-Security "max-age=31536000; includeSubdomains;";

        location / {
                proxy_pass http://localhost:5985/;
                proxy_redirect http:// $scheme://;
                proxy_set_header Host $host;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_set_header X-Forwarded-Ssl on;
          }
        }
```

`/etc/nginx/sites-available/faraday`
```
        server {
            listen 443 ssl; # managed by Certbot
            listen [::]:443 ssl ipv6only=on; # managed by Certbot
            server_name {__your_server_name__};
            client_max_body_size 50M;
            ssl_session_cache shared:SSL:50m;
            ssl_certificate           /etc/ssl/certs/nginx.crt;
            ssl_certificate_key       /etc/ssl/private/nginx.key;

            location / {
                proxy_pass http://localhost:5985/;
                proxy_redirect http:// $scheme://;
                proxy_set_header Host $host;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_set_header X-Forwarded-Ssl on;
            }

            location /websockets {
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_pass http://localhost:9000/websockets;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection "upgrade";
            }
        }
        server {
    
            server_name {__your_server_name__};
            if ($host = {__your_server_name__}) {
                return 301 https://$host$request_uri;
            }
            listen 80 ;
            listen [::]:80 ;
            return 404;
        }
```
### Troubleshooting

To ensure that the issue is not with your certificates, test from the command line using

    $ curl -k -v https://127.0.0.1:5984/

You can test your certificates separately using:

    $ openssl s_server -key <keyfile> -cert <certfile> -www


Make sure that when you create the certificate the commonName field contains the name of your domain.

If for any chance you get an error stating "SSL certificate validation failure" when running GTK, re-generate the certificate and run again.

### Websocket SSL setup

When you are using NGINX with SSL, you need to configure websockets to use the same certificate as NGINX. In order to do that, you will need add the following information to the file `/home/faraday/.faraday/config/server.ini`:

```
[websocket_ssl]
keyfile = /etc/ssl/faraday.key
certificate = /etc/ssl/faraday.crt
enabled = true
```

Once you have added the information above, restart the server by running:

```
$ systemctl restart faraday-server
```

### Certificate signed with internal CA.

If you are using a certificate signed by a internal CA you need follow the next steps for connect the Faraday client to the server using this certificate.

For example, with the following CA chain:

Root CA (root.crt) -> intermediate CA (intermediate.crt) -> server cert (server.crt)

Take all the three certs in PEM format and append all in one file:

touch bundle.crt

cat root.crt >> bundle.crt

cat intermediate.crt >> bundle.crt

cat server.crt >> bundle.crt

Execute faraday:
faraday-client --cert bundle.crt

### Overview

The Reverse Proxy is already installed, so these instructions are purely for reference.


#### Install Nginx as a reverse proxy

```
sudo apt-get update
sudo apt-get install nginx
sudo service nginx start
```

#### Open ports
```
sudo ufw allow http
sudo ufw allow https
```

#### Register Subdomain

- use A record
- elasticsearch.crowdbreaks.org

Nginx should be running on elasticsearch.crowdbreaks.org
Secure and open port

#### Configure Nginx for elasticsearch.crowdbreaks.org

https://www.digitalocean.com/community/tutorials/how-to-set-up-nginx-server-blocks-virtual-hosts-on-ubuntu-16-04

```
sudo mkdir -p /var/www/elasticsearch.crowdbreaks.org/html
sudo cp /var/www/html/index.nginx-debian.html /var/www/elasticsearch.crowdbreaks.org/html/index.html
vim /var/www/elasticsearch.crowdbreaks.org/html/index.html
sudo cp /etc/nginx/sites-available/default /etc/nginx/sites-available/elasticsearch.crowdbreaks.org
sudo vim /etc/nginx/sites-available/elasticsearch.crowdbreaks.org
ln -s /etc/nginx/sites-available/elasticsearch.crowdbreaks.org /etc/nginx/sites-enabled/
```

#### Configure Nginx for logstash.crowdbreaks.org


```
sudo mkdir -p /var/www/logstash.crowdbreaks.org/html
sudo cp /var/www/html/index.nginx-debian.html /var/www/logstash.crowdbreaks.org/html/index.html
vim /var/www/logstash.crowdbreaks.org/html/index.html
sudo cp /etc/nginx/sites-available/logstash.crowdbreaks.org /etc/nginx/sites-available/logstash.crowdbreaks.org
sudo vim /etc/nginx/sites-available/logstash.crowdbreaks.org
ln -s /etc/nginx/sites-available/logstash.crowdbreaks.org /etc/nginx/sites-enabled/
```

```
sudo vim /etc/nginx/nginx.conf

server_names_hash_bucket_size 64;
```

### Test configuration and restart
```
sudo nginx -t
sudo systemctl restart nginx
```

### Basic HTTP Authentication

Create password file

```
sudo apt-get install apache2-utils
sudo htpasswd -c /etc/nginx/passwd/elasticsearch.pwd elastic
chmod 0755 /etc/nginx/passwd/elasticsearch.pwd
```

Add to config
```
sudo vim /etc/nginx/sites-available/elasticsearch.crowdbreaks.org

       location / {
            rewrite ^/(.*) /$1 break;
            proxy_ignore_client_abort on;
            proxy_pass http://localhost:9200;
            proxy_redirect http://localhost:9200 https://elasticsearch.crowdbreaks.org/;
            proxy_set_header X-Real-IP  $remote_addr;
            proxy_set_header X-Forward-For $proxy_add_x_forwarded_for;
            proxy_set_header Host $http_host;
            auth_basic "Elasticsearch Authentication";
            auth_basic_user_file /etc/nginx/passwd/elasticsearch.pwd;
        }
```

http://www.minvolai.com/blog/2014/08/Setting-up-a-Secure-Single-Node-Elasticsearch-server-behind-Nginx/Setting-up-a-Secure-Single-Node-Elasticsearch-server-behind-Nginx/

https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-16-04

https://www.digitalocean.com/community/tutorials/how-to-serve-flask-applications-with-gunicorn-and-nginx-on-ubuntu-16-04
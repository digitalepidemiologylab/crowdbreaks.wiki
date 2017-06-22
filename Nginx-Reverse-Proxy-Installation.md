### Overview

The Reverse Proxy is already installed, so these instructions are purely for reference.

### Configure Firewall

Update packages

```bash
sudo apt-get update
sudo apt-get install curl git -y
sudo apt-get autoremove -y
sudo apt-get install ufw -y
```

Turn on firewall
```
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22
sudo ufw allow http
sudo ufw allow https
sudo ufw enable
```


Get a status
```
sudo ufw status numbered
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] 22                         ALLOW IN    Anywhere
[ 2] 80                         ALLOW IN    Anywhere
[ 3] 443                        ALLOW IN    Anywhere
[ 4] 22 (v6)                    ALLOW IN    Anywhere (v6)
[ 5] 80 (v6)                    ALLOW IN    Anywhere (v6)
[ 6] 443 (v6)                   ALLOW IN    Anywhere (v6)
```


Restart server
```
sudo shutdown -r now
```

### Install Nginx as a reverse proxy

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

#### Register Subdomains

- At namecheap
- use A record
- elasticsearch.crowdbreaks.org
- logstash.crowdbreaks.org

Nginx should now be running on elasticsearch.crowdbreaks.org and logstash.crowdbreaks.org

#### Configure Nginx for elasticsearch.crowdbreaks.org


```
sudo mkdir -p /var/www/elasticsearch.crowdbreaks.org/html
sudo cp /var/www/html/index.nginx-debian.html /var/www/elasticsearch.crowdbreaks.org/html/index.html
sudo vim /var/www/elasticsearch.crowdbreaks.org/html/index.html
( Edit the index.html to indicate we are on elasticsearch.crowdbreaks.org)

sudo cp /etc/nginx/sites-available/default /etc/nginx/sites-available/elasticsearch.crowdbreaks.org
sudo vim /etc/nginx/sites-available/elasticsearch.crowdbreaks.org
sudo ln -s /etc/nginx/sites-available/elasticsearch.crowdbreaks.org /etc/nginx/sites-enabled/
```

#### Configure Nginx for logstash.crowdbreaks.org


```
sudo mkdir -p /var/www/logstash.crowdbreaks.org/html
sudo cp /var/www/html/index.nginx-debian.html /var/www/logstash.crowdbreaks.org/html/index.html
sudo vim /var/www/logstash.crowdbreaks.org/html/index.html
( Edit the index.html to indicate we are on logstash.crowdbreaks.org)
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
sudo mkdir /etc/nginx/passwd
sudo htpasswd -c /etc/nginx/passwd/elasticsearch.pwd elasticsearch
sudo chmod 0755 /etc/nginx/passwd/elasticsearch.pwd
```

Add to config
```
sudo vim /etc/nginx/sites-available/elasticsearch.crowdbreaks.org

       location / {
            rewrite ^/(.*) /$1 break;
            proxy_ignore_client_abort on;
            proxy_pass search-crowdbreaks-prd-orwuhh6oylaqcwcwq456ksdecq.eu-central-1.es.amazonaws.com;
            proxy_redirect search-crowdbreaks-prd-orwuhh6oylaqcwcwq456ksdecq.eu-central-1.es.amazonaws.com  https://elasticsearch.crowdbreaks.org/;
            proxy_set_header X-Real-IP  $remote_addr;
            proxy_set_header X-Forward-For $proxy_add_x_forwarded_for;
            proxy_set_header Host $http_host;
            auth_basic "Elasticsearch Authentication";
            auth_basic_user_file /etc/nginx/passwd/elasticsearch.pwd;
        }
```

#### References

https://www.digitalocean.com/community/tutorials/how-to-set-up-nginx-server-blocks-virtual-hosts-on-ubuntu-16-04

http://www.minvolai.com/blog/2014/08/Setting-up-a-Secure-Single-Node-Elasticsearch-server-behind-Nginx/Setting-up-a-Secure-Single-Node-Elasticsearch-server-behind-Nginx/

https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-16-04

https://www.digitalocean.com/community/tutorials/how-to-serve-flask-applications-with-gunicorn-and-nginx-on-ubuntu-16-04

https://serverfault.com/questions/723940/nginx-https-reverse-proxy-set-up-in-amazon-ec2
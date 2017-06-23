[[ AWS Elasticsearch Cluster ]]   



[[ EC2 Logstash / Reverse Proxy ]]   

#### Monitoring

- LogDNA - console is in the Heroku addon

#### Security 

- Whitelisted to EPFL IPs, posts 22, 80 and 443 open. 
- AWS Security group: **crowdbreaks-security**
- Security Keypair: **crowdbreaks** (it is in 1Password)

#### Whitelisting

- EPFL all IPS(CIDR): **128.178.0.0/15**
- Heroku crowdbreaks-prd: **79.125.110.199/32**

### Heroku

- Domain **crowdbreaks.org**
- SSL Cert via SSL Mate [Instructions](https://github.com/salathegroup/documentation_web/wiki/SSL-on-Heroku-(with-SSL-mate))
- Static IP: **79.125.110.199**
- CIDR: **79.125.110.199/32**

[[ AWS Elasticsearch Cluster ]]   



[[ EC2 Logstash / Reverse Proxy ]]   

- Name **crowdbreaks-logstash-prd**
- **t2.small**, 30GB root drive (no EBS) 
- AWS Region: **Frankfurt**
- IP **35.156.47.70**
- Domain: logstash.crowdbreaks.

#### Monitoring

- LogDNA - console is in the Heroku addon

#### Security 

- Whitelisted to EPFL IPs, posts 22, 80 and 443 open. 
- AWS Security group: **crowdbreaks-security**
- Security Keypair: **crowdbreaks** (it is in 1Password)

### Heroku

- Domain **crowdbreaks.org**
- SSL Cert via SSL Mate [Instructions](https://github.com/salathegroup/documentation_web/wiki/SSL-on-Heroku-(with-SSL-mate))

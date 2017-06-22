[[ AWS Elasticsearch Cluster ]]   

* Elasticsearch domain: crowdbreaks-prd
* AWS Region: Frankfurt

#### IP Whitelisting

All of EPFL IP addresses are whitelisted: **128.178.0.0/15**

The public ip addresses range available at EPFL is 128.178.0.0/15 which cover ip addresses 128.178.0.0 to 128.179.255.255.

Geneva Campus Biotech only addresses were not chosen so the cluster can be accessed via EPFL VPN.

128.178.51.0/24 (128.178.51.0 to 128.178.51.255)
128.178.84.0/24 (128.178.84.0 to 128.178.84.255)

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

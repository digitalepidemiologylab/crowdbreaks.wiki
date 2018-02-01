### Logstash Production Server 

Ubuntu 16.04.2 LTS   

- Download the pem files from 1Password to ~/.ssh/
- Change the permissions 
```
chmod 600 crowdbreaks.pem 
```
- Create a config file at  ~/.ssh/config
```
host crowdbreaks-stg
  Hostname ec2-18-196-133-75.eu-central-1.compute.amazonaws.com
  User ubuntu
  IdentityFile ~/.ssh/crowdbreaks-stg.pem
  ForwardX11 yes
  ForwardX11Trusted yes

host crowdbreaks-prd
  Hostname ec2-35-156-47-70.eu-central-1.compute.amazonaws.com
  User ubuntu
  IdentityFile ~/.ssh/crowdbreaks.pem
  ForwardX11 yes
  ForwardX11Trusted yes
```

Connect
```
ssh crowdbreaks-prd
``` 



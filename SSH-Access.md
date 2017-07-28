### Logstash Production Server 

Ubuntu 16.04.2 LTS   

- Download the **crowdbreaks.pem** file from One Password to ~/.ssh/
- Change the permissions 
```
chmod 600 crowdbreaks.pem 
```
- Create a config file at  ~/.ssh/config
```
host crowdbreaks-logstash-prd
  Hostname ec2-35-156-47-70.eu-central-1.compute.amazonaws.com
  User ubuntu
  IdentityFile ~/.ssh/crowdbreaks.pem
```

Connect
```
ssh crowdbreaks-logstash-prd
``` 

### Logstash Development Server 

Ubuntu 16.04.2 LTS   

- Download the **crowdbreaks-logstash-dev.pem** file from One Password to ~/.ssh/
- Change the permissions 
```
chmod 600 crowdbreaks-logstash-dev.pem 
```
- Create a config file at  ~/.ssh/config
```
host crowdbreaks-logstash-dev
  Hostname ec2-52-59-13-228.eu-central-1.compute.amazonaws.com
  User ubuntu
  IdentityFile ~/.ssh/crowdbreaks-logstash-dev.pem
  ForwardX11 yes
  ForwardX11Trusted yes
```

Connect
```
ssh crowdbreaks-logstash-dev
``` 



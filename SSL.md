Go to the letsencrypt folder and execute the command with your domain

**Ubuntu 14.04**
Download and install it. Make it executable
```
cd /usr/local/sbin
sudo wget https://dl.eff.org/certbot-auto
sudo chmod a+x /usr/local/sbin/certbot-auto
```

```
./certbot-auto certonly --standalone --rsa-key-size 4096 -d WWW.TLD.TLD

```
Renew
```
./certbot-auto renew
```

**Ubuntu 16.04**
Install
```
sudo apt-get install letsencrypt
```
Add Cert
```
sudo letsencrypt certonly --standalone --rsa-key-size 4096 -d WWW.TLD.TLD
```
Renew
```
# m h  dom mon dow   command  
43 2 * * * certbot renew --nginx --quiet
```

Go to the letsencrypt folder and execute the command with your domain

**Ubuntu 14.04**
```
./certbot-auto certonly --standalone --rsa-key-size 4096 -d WWW.TLD.TLD

```

**Ubuntu 16.04**
```
letsencrypt certonly --standalone --rsa-key-size 4096 -d WWW.TLD.TLD
```

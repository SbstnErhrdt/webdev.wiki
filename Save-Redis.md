For Ubuntu

```
#!/usr/bin/env bash

# redis_secure.sh

# should be run with localhost first

IPADDRESS="$1"
if ! test "$IPADDRESS"; then
    echo "Please enter the IP Address you want to be able to connection to Redis."
    exit 1
fi

sudo iptables -A INPUT -s $IPADDRESS -p tcp -m tcp --dport 6379 -j ACCEPT
sudo bash -c 'iptables-save > /etc/iptables/rules.v4'

```

## Run

`sh save_redis.sh localhost`
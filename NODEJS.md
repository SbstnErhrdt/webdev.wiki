Run Nodejs on Port 80

1. Set port to 1338 or 3000, ...
2. Add the following entries to the iptable
```
sudo iptables -t nat -I PREROUTING -p tcp --dport 80 -j REDIRECT --to-ports 1338
sudo iptables -t nat -I OUTPUT -p tcp -o lo --dport 80 -j REDIRECT --to-ports 1338
```
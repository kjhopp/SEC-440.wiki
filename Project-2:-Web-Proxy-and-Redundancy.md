# Project 2: Web Proxy and Redundancy

## Project Plan
1. Add Web02 -- 10.0.5.101 address
2. Set up OPT network -- opt to vrrp group C
3. Set up ha1 and ha1 - virutal ip 10.0.6.10 - listen on port 8080
4. keepalived on ha1 and ha2

- vyos1 and 2 modifications to support ha.  Upload the configuration in git and link to it in your wiki
- ha1 and ha2 proxy/load balancer and virtual ip configurations if used.  - Again upload your configs that support this and link to them from your wiki.
- Any ha specific modifications to web01, web02 (if you choose to do so)

## Sources
- [Apache Web Server](https://www.digitalocean.com/community/tutorials/how-to-install-the-apache-web-server-on-centos-7)
- [Keepalived](https://tecadmin.net/setup-ip-failover-on-ubuntu-with-keepalived/)
- [Haproxy on Ubuntu](https://upcloud.com/resources/tutorials/haproxy-load-balancer-ubuntu)
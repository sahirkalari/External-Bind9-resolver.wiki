# Welcome to the External-Bind9-resolver wiki!

This book contains below topics

1. Installation and setup BIND9 Server
2. Installation and setup Nginx Load Balancer Server
3. Configuration of Bind9
4. Configuration of Load Balancer
5. Services in action
6. Log-rotation
7. cron job addition


1. Installation and setup BIND9 Server

Install Bind9:

We are using Ubuntu 20.04 LTS operating System for this purpose, in order to start we need to install bind9 packages along with its dependencies.

# apt install bind9.......
<image>

Configure BIND 9

Update the configuration files to connect to the External DNS providers (We are using cloud-fare IP to resolve externally)

....... 1.1.1.1

# Test resolution locally

Run below command to test the resolution locally

Enable Logging in BIND 9

Configure Log rotation

Load Balancer preparation:
Install nginx and keepalived pakcages
apt install nginx keepalive

Configuraiton of nginx Load Balancer

vi /etc/nginx/conf/nginx.conf
vi /etc/keepalived.conf

Enable Virtual IP

Test Load Balancer
shutdown keepalived 

DNS Logging

We need to keep logrotation enabled to keep the necessary logs at certain amount of size and cleanup periodically. 
/etc/logrotate.d/dns.conf

Add this in cronjob to periodically restart services and enable log management efficiently. 

crontab -e





 
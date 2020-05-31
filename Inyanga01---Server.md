
## xwiki

Stop & start : 
```
max@inyanga01:~$ sudo systemctl start tomcat9
max@inyanga01:~$ sudo systemctl stop tomcat9
max@inyanga01:~$ sudo systemctl status tomcat9
```

Logs are in : 
- /var/log/tomcat9
- /var/log/syslog

### Setup

```
sudo wget "http://maven.xwiki.org/stable/xwiki-stable.list" -P /etc/apt/sources.list.d/
wget -q "http://maven.xwiki.org/public.gpg" -O- | sudo apt-key add -
sudo apt-get update
sudo apt-get install xwiki-tomcat9-mysql
```
__Extend Memory Heap__

__Configure hibernate__
Otherwise you'll get the error : `Cannot create PoolableConnectionFactory (Public Key Retrieval is not allowed)`
- cd /etc/xwiki
- sudo vi hibernate.cfg.xml
- Replace : `<property name="hibernate.connection.url">jdbc:mysql://localhost/xwiki?useSSL=false</property>`
- By :  `<property name="hibernate.connection.url">jdbc:mysql://localhost/xwiki?allowPublicKeyRetrieval=true&amp;useSSL=false</property>`

### Simpleproxy

#sudo apt-get install simpleproxy

Firewall rules : 
- 3sudo ufw allow 51235/tcp

Create a startup script : 

sudo vi /etc/systemd/system/simpleproxy.service

Content : 
```

```

Then : 
```
sudo systemctl daemon-reload
sudo systemctl start simpleproxy
sudo systemctl status simpleproxy
sudo systemctl stop simpleproxy
```
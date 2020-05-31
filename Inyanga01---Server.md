
## xwiki

Stop & start : 
```
max@inyanga01:~$ sudo systemctl start tomcat9
max@inyanga01:~$ sudo systemctl stop tomcat9
max@inyanga01:~$ sudo systemctl status tomcat9
```

### Setup

Configure hibernate 
- cd /etc/xwiki
- Replace : 
`<property name="hibernate.connection.url">jdbc:mysql://localhost/xwiki?allowPublicKeyRetrieval=true&amp;useSSL=false</property>`
- By : 
 `<property name="hibernate.connection.url">jdbc:mysql://localhost/xwiki?allowPublicKeyRetrieval=true&amp;useSSL=false</property>`

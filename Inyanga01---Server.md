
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

Principaux folder /files
- Fichier de conf  : /etc/xwiki/xwiki.cfg
- Données xwiki (pièces jointe) *à confirmer* : /var/lib/xwiki/data

### Customization

Disable comment and history for user

- edit /usr/lib/xwiki/templates/layoutExtraVars.vm
```
#if (!$hasAdmin)
  ## Hide tabs
  #set($displayDocExtra = false)
  ## Hide viewer shortcuts in the menu
  #set ($displayShortcuts = false)
#end
```

Disable last modification header
- edit /usr/lib/xwiki/skins/flamingo/contentheader.vm
- commenter la section suivante , rappel pour commenter un bloc on utilis #* et *#
```
#*
    #if (!$doc.isNew())
      <div class="xdocLastModification">
        #if (!$doc.isMostRecent())
          $services.localization.render(
            'core.document.modificationWithVersion',
            ["<a href='$tdoc.getURL('view', ""rev=$tdoc.version"")'>$tdoc.version</a>",
            $xwiki.getUserName($tdoc.author),
            $xwiki.formatDate($tdoc.date)
          ])
        #else
          $services.localization.render('core.footer.modification', [$xwiki.getUserName($tdoc.author), $xwiki.formatDate($tdoc.date)])
        #end
      </div>
    #end
*#
```
### Setup

```
sudo wget "http://maven.xwiki.org/stable/xwiki-stable.list" -P /etc/apt/sources.list.d/
wget -q "http://maven.xwiki.org/public.gpg" -O- | sudo apt-key add -
sudo apt-get update
sudo apt-get install xwiki-tomcat9-mysql
```
__Extend Memory Heap__

Modifier les options de démarrage:
```
export JAVA_OPTS="${JAVA_OPTS} -Djava.awt.headless=true"
CATALINA_OPTS="-Xmx1024m -XX:MaxPermSize=192m"
```

1) soit en ajoutant un fichier setenv.sh dans /usr/share/tomcat9/bin
- situation actuelle

2) Soit (non testé) dans : /etc/default/tomcat9

__Configure hibernate__

Otherwise you'll get the error : `Cannot create PoolableConnectionFactory (Public Key Retrieval is not allowed)`
- cd /etc/xwiki
- sudo vi hibernate.cfg.xml
  - Replace : `<property name="hibernate.connection.url">jdbc:mysql://localhost/xwiki?useSSL=false</property>`
  - By :  `<property name="hibernate.connection.url">jdbc:mysql://localhost/xwiki?allowPublicKeyRetrieval=true&amp;useSSL=false</property>`

## Simpleproxy
```
sudo apt-get install simpleproxy
sudo ufw allow 51235/tcp
```
Create a startup script : 

`sudo vi /etc/systemd/system/simpleproxy.service`

Content : 
```
[Unit]
Description=Simpleproxy daemon
Requires=network.target
After=network.target

[Service]
Type=forking
ExecStart=/usr/bin/simpleproxy -d -L 176.58.97.107:51235 -R 10.8.0.6:51235
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Then : 
```
sudo systemctl daemon-reload
sudo systemctl start simpleproxy
sudo systemctl status simpleproxy
sudo systemctl stop simpleproxy
```

## Linode Ubuntu Setup

As root :
```
adduser max
adduser max sudo
```

__Ssh setup :__ 
disable root login in sshd config :
```
cd /etc/ssh
sudo vi sshd_config
sudo systemctl restart sshd
```

Ssh public added via the webinterface : 
```
sudo cp /root/.ssh/authorized_keys .
sudo chown max:max authorized_keys
```

__Firewalling__ : 
```
sudo apt-get install ufw
sudo ufw allow ssh
sudo ufw default allow outgoing
sudo ufw default deny incoming
sudo ufw allow from <workstation IP addr> to any port 8080 proto tcp
sudo ufw status
sudo ufw enable
```
 
changement de regle pour remplacement IP :
 `sudo ufw status numbered`
 Identifier le numero de la règle à changer.
 
```
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] 22/tcp                     ALLOW IN    Anywhere
[ 2] 8080/tcp                   ALLOW IN    92.184.112.79
[ 3] 22/tcp (v6)                ALLOW IN    Anywhere (v6)
```
Suppression puis remplacement
```
sudo ufw delete 2
sudo ufw allow from <new IP> to any port 8080 proto tcp
```
 
__Other tools__ :
sudo apt-get install fail2ban

## Openvpn

Stop & Start : 
```
systemctl stop openvpn@server
systemctl start openvpn@server
systemctl status openvpn@server
```

Suivre le tuto : https://www.digitalocean.com/community/tutorials/how-to-set-up-an-openvpn-server-on-ubuntu-18-04
- archivé dans : C:\Users\maxime.feroul\Documents\PersoStuff\linodeServer\SetUpOpenVPN_Ubuntu18.04.pdf

En cas d'expiration de la ca, il faut refaire le process ;)
- Repondre _inyanga01 _pour le CN de chaque cert (ca, server et client1).

Check de la date du cert de la ca : 
```
openssl x509 -noout -text -in ca.crt`
```

Synthèse des step : 
```
cd /etc/openvpn/easyrsa
./easyrsa gen-req server nopass
cp pki/private/server.key /etc/openvpn/
./easyrsa import-req pki/reqs/server.req
./easyrsa import-req pki/reqs/server.req server
./easyrsa sign-req server server
cp pki/issued/server.crt /etc/openvpn/
cp pki/ca.crt /etc/openvpn/
./easyrsa gen-dh
openvpn --genkey --secret ta.key
cp ta.key /etc/openvpn/
cp pki/dh.pem /etc/openvpn/
./easyrsa gen-req client1 nopass
cp pki/private/client1.key /home/max/client-configs/keys/
./easyrsa sign-req client client1
cp pki/issued/client1.crt /home/max/client-configs/keys/
cp ta.key /home/max/client-configs/keys/
cp pki/ca.crt /home/max/client-configs/keys/
```

Puis refaire la config openvpn : 
```
cd /home/max/client-configs/
./make_config.sh client1
```
Et copier le fichier de conf (/home/max/client-configs/client1.ovpn) sur la workstation pour le charger dans le client openvpn

Faire un restart du service openvpn.

## Debug client maptool

1) Verifier que _inyanga01 _arrive bien à joindre le GM Host
```
tcptraceroute <ip interne vpn GM Host> 51235
```
Si echec, vérifer que la regle parefeu windows est en place sur le GM Host.

2) vérifier que les cnx du client maptool arrive bien sur inyanga01
```
tcpdump -i any port 51235 -n
```
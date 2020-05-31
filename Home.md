Welcome to the rptoolsRQ wiki!

## IT infra & Env
* [Inyanga01 Server](Inyanga01---Server) : linode server used to host the Rq wiki and to be used as a proxy to my internal maptool servr

Principle to proxy from Inyanga01 to internal GM workstation : 
- Check that openvpn is up on Inyanga01
- Mount VPN from workstation
- Check that workstation VPN IP is the same as the one defined in /etc/systemd/system/simpleproxy.service (on Inyanga01)
- Start MapTool on workstation (port 51235)

Then on Inyanga : 
- Add fw rule : ufw allow 51235/tcp
- Start proxy : sudo systemctl start simpleproxy

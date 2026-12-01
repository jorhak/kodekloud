```
Some users of the monitoring app have reported issues with `xFusionCorp Industries` mail server. They have a mail server in `Stork DC` where they are using `postfix` mail transfer agent. `Postfix` service seems to fail. Try to identify the root cause and fix it.
```
# Ingresar al servidor
```bash
ssh groot@stmail01
```
# Ver estado del servicio
```bash
sudo systemctl status postfix
sudo systemctl restart postfix
sudo systemctl enable --now postfix
sudo journalctl -u postfix -n 20 --no-pager
```
# Configurar servicio
```bash
sudo vi /etc/postfix/main.cf
```
#### Before
```bash
132 inet_interfaces = all
133 #inet_interfaces = $myhostname
134 #inet_interfaces = $myhostname, localhost
135 inet_interfaces = localhost
```
#### After
```bash
132 inet_interfaces = all
133 #inet_interfaces = $myhostname
134 #inet_interfaces = $myhostname, localhost
135 #inet_interfaces = localhost
```
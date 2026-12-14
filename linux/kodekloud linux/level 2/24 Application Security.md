```
We have a backup management application UI hosted on `Nautilus's` backup server in `Stratos DC`. That backup management application code is deployed under Apache on the backup server itself, and Nginx is running as a reverse proxy on the same server. Apache and Nginx ports are `8086` and `8091`, respectively. We have to install the iptables firewall on the server. Make the appropriate changes to fulfill the requirements mentioned below:  
  

  

We want to open all incoming connections to Nginx's port and block all incoming connections to Apache's port. Also make sure rules are permanent.
```
# Ingresar al servidor
```bash
ssh clint@stbkp01
```
# Ver estado de iptables
```bash
sudo systemctl status iptables
# o
journalctl -xeu iptables
```
Output
```text
     Loaded: loaded (/usr/lib/systemd/system/iptables.service; disabled;>
     Active: inactive (dead)
```
# Habilitar iptables
```bash
sudo systemctl enable --now iptables
```
Output
```text
Created symlink /etc/systemd/system/multi-user.target.wants/iptables.service → /usr/lib/systemd/system/iptables.service.
Job for iptables.service failed because the control process exited with error code.
See "systemctl status iptables.service" and "journalctl -xeu iptables.service" for details.
```
Volvemos a ejecutar los comandos **Ver estado de iptables**.
# Instalar binario de iptables
```bash
sudo yum install -y iptables iptables-nft
```
# Habilitar e inicializar de iptables
```bash
sudo systemctl enable --now iptables
sudo systemctl start iptables
```
### Ver estado de iptables
```bash
sudo systemctl status iptables
# o
journalctl -xeu iptables
```
# Configurar Iptables
```bash
sudo iptables -I INPUT -p tcp --dport 8091 -j ACCEPT
# 
sudo iptables -I INPUT -p tcp --dport 8086 -j DROP
```
### Guardar configuracion
```bash
sudo cat /etc/sysconfig/iptables
sudo systemctl restart iptables 
sudo iptables -L INPUT -n -v
```
# Verificar configuracion
```bash
sudo iptables -L INPUT -n -v --line-numbers
```

```bash
curl -I localhost:8091
curl -I localhost:8086
```

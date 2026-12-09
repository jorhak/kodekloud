```
`xFusionCorp Industries` uses some monitoring tools to check the status of every service, application, etc running on the systems. Recently, the monitoring system identified that Apache service is not running on some of the `Nautilus Application Servers` in `Stratos Datacenter`.  
  

  

1. Identify the faulty `Nautilus Application Server` and fix the issue. Also, make sure Apache service is up and running on all `Nautilus Application Servers`. Do not try to stop any kind of firewall that is already running.  
  
  
2. Apache is running on `6000` port on all `Nautilus Application Servers` and its document root must be `/var/www/html` on all app servers.  
  
  
3. Finally you can test from `jump host` using curl command to access Apache on all app servers and it should be reachable and you should get some static page. E.g. `curl http://stapp01:6000/`.
```
# Ingresar al servidor
```bash
ssh tony@stapp01
ssh steve@stapp02
ssh banner@stapp03
```
# Inspeccionar servicio
```bash
sudo systemctl status httpd
sudo systemctl start httpd
journalctl -xeu httpd
```

```text
Dec 09 12:54:26 stapp01 httpd[30880]: AH00526: Syntax error on line 47 of /etc/httpd/conf/httpd.conf:
Dec 09 12:54:26 stapp01 httpd[30880]: Invalid command 'Listen 6000', perhaps misspelled or defined by a module not included in t>
Dec 09 12:54:26 stapp01 systemd[1]: httpd.service: Main process exited, code=exited, status=1/FAILURE
```
Vemos que hay un error en el puerto.
```text
Dec 09 13:16:07 stapp03 httpd[36264]: httpd: Syntax error on line 34 of /etc/httpd/conf/httpd.conf: ServerRoot must be a valid d>
Dec 09 13:16:07 stapp03 systemd[1]: httpd.service: Main process exited, code=exited, status=1/FAILURE
```
Vemos que hay error en **ServerRoot**.
# Error puerto
```bash
cat /etc/httpd/conf/httpd.conf | grep -E "Listen"
```
## Modificar fichero
```bash
sudo sed -i.bak -E '/^[[:space:]]*"?[[:space:]]*Listen[[:space:]]+6000[[:space:]]*"?[[:space:]]*$/ s/"//g' /etc/httpd/conf/httpd.conf
```
#### Before
```text
"Listen 6000"
```
#### After
```text
Listen 6000
```
### Reiniciamos el servicio
```bash
sudo systemctl restart httpd
journalctl -xeu httpd
```

```text
Dec 09 13:02:58 stapp01 httpd[33103]: AH00526: Syntax error on line 124 of /etc/httpd/conf/httpd.conf:
Dec 09 13:02:58 stapp01 httpd[33103]: DocumentRoot '/var/www/html;' is not a directory, or is not readable
Dec 09 13:02:58 stapp01 systemd[1]: httpd.service: Main process exited, code=exited, status=1/FAILURE
```
Nos da un nuevo error y nos dice que tenemos un error en **DocumentRoot '/var/www/html'**.
```bash
sudo vi /etc/httpd/conf/httpd.conf
```
#### Before
```text
DocumentRoot /var/www/html;
```
#### After
```text
DocumentRoot "/var/www/html"
```
### Reiniciar servicio
```bash
sudo systemctl restart httpd
journalctl -xeu httpd
```
# Error ServerRoot
```bash
sudo vi /etc/httpd/conf/httpd.conf
```
#### Before
```text
ServerRoot "/etc/httpd;"
```
#### After
```text
ServerRoot "/etc/httpd"
```
## Reinicar servicio
```bash
sudo systemctl restart httpd
journalctl -xeu httpd
```
### Verificar
```bash
curl localhost:6000
exit
```
Nos salimos del servidor y ingresamos al siguiente.
# Verificacion
Nos vamos a **Servidor Jump Server**
```bash
curl stapp01:6000
curl stapp02:6000
curl stapp03:6000
```
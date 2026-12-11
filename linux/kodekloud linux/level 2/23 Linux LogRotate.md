```
The `Nautilus` DevOps team is ready to launch a new application, which they will deploy on app servers in `Stratos Datacenter`. They are expecting significant traffic/usage of `httpd` on app servers after that. This will generate massive logs, creating huge log files. To utilise the storage efficiently, they need to compress the log files and need to rotate old logs. Check the requirements shared below:  
  

  

a. In all app servers install `httpd` package.  
  

b. Using `logrotate` configure `httpd` logs rotation to monthly and keep only 3 rotated logs.  
  

(If by default log rotation is set, then please update configuration as needed)
```
# Ingresar al servidor
```bash
ssh tony@stapp01
ssh steve@stapp02
ssh banner@stapp03
```
# Instalar httpd
```bash
sudo yum install -y httpd
```
# Habilitar, inicializar y ver estado del servicio
```bash
sudo systemctl enable --now httpd
sudo systemctl start httpd
sudo systemctl status httpd
# Opcional
journalctl -xeu httpd
```
# Configurar rotacion
```bash
sudo vi /etc/logrotate.d/httpd
```
#### Before
```text
# Note that logs are not compressed unless "compress" is configured,
# which can be done either here or globally in /etc/logrotate.conf.
/var/log/httpd/*log {
    missingok
    notifempty
    sharedscripts
    delaycompress
    postrotate
        /bin/systemctl reload httpd.service > /dev/null 2>/dev/null || true
    endscript
}
```
#### After
```text
# Note that logs are not compressed unless "compress" is configured,
# which can be done either here or globally in /etc/logrotate.conf.
/var/log/httpd/*log {
    monthly 
    rotate 3
    missingok
    notifempty
    sharedscripts
    delaycompress
    postrotate
        /bin/systemctl reload httpd.service > /dev/null 2>/dev/null || true
    endscript
}
```
### Instalar logrotate
```bash
sudo yum install -y logrotate
```
### Verificar sintaxis
```bash
sudo logrotate -d /etc/logrotate.d/httpd
```
### Recargar servicio
```bash
sudo systemctl reload --now httpd
```
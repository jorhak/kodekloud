```
We are working on hardening Apache web server on all app servers. As a part of this process we want to add some of the Apache response headers for security purpose. We are testing the settings one by one on all app servers. As per details mentioned below enable these headers for Apache:

  

1. Install `httpd` package on `App Server 3` using yum and configure it to run on `6300` port, make sure to start its service.  
      
    
2. Create an `index.html` file under Apache's default document root i.e `/var/www/html` and add below given content in it.  
      
    
    `Welcome to the xFusionCorp Industries!`  
      
    
3. Configure Apache to enable below mentioned headers:  
      
    
    `X-XSS-Protection` header with value `1; mode=block`  
      
    
    `X-Frame-Options` header with value `SAMEORIGIN`  
      
    
    `X-Content-Type-Options` header with value `nosniff`  
      
    

`Note:` You can test using curl on the given app server as LBR URL will not work for this task.
```
# Ingresar a servidor
```bash
ssh tony@stapp01
```
# Instalar httpd
```bash
sudo yum install -y httpd
```
### Habilitar y inicar servicio
```bash
sudo systemctl enable --now httpd
sudo systemctl start httpd
sudo systemctl status httpd
```
### Configurar puerto
Vamos a ver que puerto esta utilizando
```bash
cat /etc/httpd/conf/httpd.conf | grep -E "Listen"
```

```bash
sudo sed -i.bak 's/^\s*Listen 80\b/Listen 8082/' /etc/httpd/conf/httpd.conf
```
### Reiniciamos servicio
```bash
sudo systemctl restart httpd
```
### Modificar index.html
```bash
sudo su
sudo cat << 'EOF' >> /var/www/html/index.html
Welcome to the xFusionCorp Industries!
EOF
exit
cat /var/www/html/index.html
```
# Agregar Headers
```bash
sudo tee /etc/httpd/conf.d/headers.conf << 'EOF' > /dev/null
<IfModule mod_headers.c>
    Header always set X-XSS-Protection "1; mode=block"
    Header always set X-Frame-Options "SAMEORIGIN"
    Header always set X-Content-Type-Options "nosniff"
</IfModule>
EOF
```

```bash
cat /etc/httpd/conf.d/headers.conf
```

Verificar que **mod_headers** esta activo:
```bash
httpd -M | grep headers
```
output
```text
headers_module (shared)
```

Validar la sintaxis y reiniciar servicio:
```bash
sudo apachectl configtest && sudo systemctl reload httpd
```
# Verificar
```bash
curl -I localhost:8083
```
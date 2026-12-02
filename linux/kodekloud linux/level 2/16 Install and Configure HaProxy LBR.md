```
There is a static website running in `Stratos Datacenter`. They have already configured the app servers and code is already deployed there. To make it work properly, they need to configure `LBR` server. There are number of options for that, but team has decided to go with `HAproxy`. FYI, apache is running on port `6100` on all app servers. Complete this task as per below details.  
  

  

a. Install and configure `HAproxy` on `LBR` server using `yum` only and make sure all app servers are added to `HAproxy` load balancer. `HAproxy` must serve on default `http` port (`Note`: Please do not remove `stats socket /var/lib/haproxy/stats` entry from haproxy default config.).  
  
b. Once done, you can access the website using `curl http://localhost:80` on the `LBR` server.
```
# Verificar que Apache
Vamos a verificar que **Apache** se esta ejecutando en todos los servidores
```bash
ssh tony@stapp01
ssh steve@stapp02
ssh banner@stapp03
```
Vamos abrir una terminal para cada servidor
```bash
sudo systemctl status httpd
journalctl -n30 -xu httpd
```

```bash
cat /etc/httpd/conf/httpd.conf | grep -E "Listen"
curl localhost:6100
```

```bash
sudo tail -f /var/log/httpd/access_log
```
Esto lo vamos a dejar ejecutandose para verificar despues cuando se realice un peticion desde **Load Balancer Server**.
# Load Balancer Server
Abrimos un terminal y instalamos HAproxy
```bash
ssh loki@stlb01
```

```bash
sudo yum update -y
sudo yum install haproxy -y
```
## Inicializar y habilitar servicio
```bash
sudo systemctl start haproxy
sudo systemctl enable haproxy
sudo systemctl status haproxy
journalctl -n10 -xu haproxy
```
## Configurar HAproxy
Antes vamos sacar un backup
```bash
sudo cp /etc/haproxy/haproxy.cfg /etc/haproxy/haproxy.cfg.bak
```
Vamos a configurar HAproxy para que cuando se ejecute una peticion al servidor **Load Balancer Server** este se rediriga al pool de servidores que hemos agregado y se ejecute la peticion.
```bash
sudo vi /etc/haproxy/haproxy.cfg
```
#### Before
```
frontend main
    bind *:5000
    acl url_static       path_beg       -i /static /images /javascript /stylesheets
    acl url_static       path_end       -i .jpg .gif .png .css .js

    use_backend static          if url_static
    default_backend             app

#---------------------------------------------------------------------
# static backend for serving up images, stylesheets and such
#---------------------------------------------------------------------
backend static
    balance     roundrobin
    server      static 127.0.0.1:4331 check

#---------------------------------------------------------------------
# round robin balancing between the various backends
#---------------------------------------------------------------------
backend app
    balance     roundrobin
    server  app1 127.0.0.1:5001 check
    server  app2 127.0.0.1:5002 check
    server  app3 127.0.0.1:5003 check
    server  app4 127.0.0.1:5004 check
```
#### After
```
frontend main
    bind *:80

    default_backend             app

#---------------------------------------------------------------------
# static backend for serving up images, stylesheets and such
#---------------------------------------------------------------------
backend static
    balance     roundrobin
#---------------------------------------------------------------------
# round robin balancing between the various backends
#---------------------------------------------------------------------
backend app
    balance     roundrobin
    server web1 stapp01:6100 check
    server web2 stapp02:6100 check
    server web3 stapp03:6100 check
```

#### Validar sintaxis
```bash
sudo haproxy -c -f /etc/haproxy/haproxy.cfg
```
#### Reiniciar servicio
```bash
sudo systemctl restart haproxy
```
# Verificar
#### Verificar conexion
```bash
curl stapp01:6100
curl stapp02:6100
curl stapp03:6100
```
#### Verificar HAproxy
```bash
curl localhost:80
```
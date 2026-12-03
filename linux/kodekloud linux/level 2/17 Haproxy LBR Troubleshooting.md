```
`xFusionCorp Industries` has an application running on `Nautlitus` infrastructure in `Stratos Datacenter`. The monitoring tool recognised that there is an issue with the `haproxy` service on the `LBR` server. That needs to fixed to make the application work properly.  
  

  

Troubleshoot and fix the issue, and make sure `haproxy` service is running on the `Nautilus LBR` server. Once fixed, make sure you are able to access the website by running the command `curl http://stlb01:80/` in the terminal.
```
# Ingresar al servidor
```bash
ssh loki@stlb01
```
# Ver estado del servicio
```bash
sudo systemctl status haproxy
journalctl -n30 -xu haproxy
```
# Validar sintaxis
```bash
sudo haproxy -c -f /etc/haproxy/haproxy.cfg
```

```text
[NOTICE]   (3687) : haproxy version is 2.8.14-c23fe91
[NOTICE]   (3687) : path to executable is /sbin/haproxy
[ALERT]    (3687) : config : parsing [/etc/haproxy/haproxy.cfg:39] : please use the 'bind' keyword for listening addresses.
[ALERT]    (3687) : config : parsing [/etc/haproxy/haproxy.cfg:40] : 'listen' or 'defaults' expected.
[ALERT]    (3687) : config : parsing [/etc/haproxy/haproxy.cfg:41] : 'listen' or 'defaults' expected.
[ALERT]    (3687) : config : parsing [/etc/haproxy/haproxy.cfg:43] : 'listen' or 'defaults' expected.
[ALERT]    (3687) : config : parsing [/etc/haproxy/haproxy.cfg:44] : 'listen' or 'defaults' expected.
[ALERT]    (3687) : config : parsing [/etc/haproxy/haproxy.cfg:60]: Missing LF on last line, file might have been truncated at position 36.
[ALERT]    (3687) : config : Error(s) found in configuration file : /etc/haproxy/haproxy.cfg
[ALERT]    (3687) : config : Fatal errors found in configuration.
```
# Inspeccionar  fichero
```bash
sudo vi /etc/haproxy/haproxy.cfg
```
# Verificar conectividad con los servidores
```bash
curl -i stapp01:5000
curl -i stapp02:5000
curl -i stapp03:5000
```
No hay conectividad con los servidores en esos puertos.
# Ingresar a los servidores
Inspeccionar que puerto son los que tienen abiertos y que servicio los esta exponiendo. Abrir tres terminales
```bash
ssh tony@stapp01
ssh steve@stapp02
ssh banner@stapp03
```

```bash
ss -nltp
cat /etc/httpd/conf/httpd.conf | grep -E "Listen"
curl localhost:8080
```
Vamos a dejar a los logs en ejecucion
```bash
sudo tail -f /var/log/httpd/access_log
```

Podemos ver que estan corriendo en otros puertos que no coinciden con los de HAproxy, nos vamos al servidor **`Load Balancer Server`** y modificamos los puertos.
```bash
sudo vi /etc/haproxy/haproxy.cfg
```
#### Before
```text
frontend  main *:80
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
#backend app
    balance     roundrobin
    server  app1 stapp01:5000 check
    server  app2 stapp02:5000 check
    server  app3 stapp03:5000 check
```
#### After
```text
frontend  main 
    bind *:80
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
    server  app1 stapp01:8080 check
    server  app2 stapp02:8080 check
    server  app3 stapp03:8080 check
```
Lo que modificamos fue:
- bind \*:80, agregamos esta linea
- backend app, la descomentamos
- server, modificamos los puertos
#### Reiniciar servicio
```bash
sudo systemctl restart haproxy
```
# Verificar
```bash
curl http://stlb01:80/
```
Podemos ver que si se registran las peticiones en los logs de los servidores.
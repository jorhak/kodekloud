```
There is a critical issue going on with the Nautilus application in Stratos DC. The production support team identified that the application is unable to connect to the database. After digging into the issue, the team found that mariadb service is down on the database server.



Look into the issue and fix the same.
```
# Ingresar al servidor
```bash
ssh peter@stdb01
```
# Ver el estado del servicio
```bash
sudo systemctl status mariadb
```
El servicio esta apagado lo vamos a encender para ver el problema.
```bash
sudo systemctl start mariadb
```
Volvemos a ver el estado del servicio para que nos de alguna idea de lo que esta pasando.
Vamos a ver si con habilitar el servicio se soluciona:
```bash
sudo systemctl enable --now mariadb
sudo journalctl -xeu mariadb
```

```text
 The job identifier is 47299.
Dec 05 14:13:48 stdb01 mariadb-check-socket[18953]: Socket file /var/lib/mysql/mysql.sock exists.
Dec 05 14:13:48 stdb01 mariadb-check-socket[18953]: No process is using /var/lib/mysql/mysql.sock, which means it is a garbage, >
Dec 05 14:13:48 stdb01 mariadb-prepare-db-dir[18985]: Database MariaDB is probably initialized in /var/lib/mysql already, nothin>
Dec 05 14:13:48 stdb01 mariadb-prepare-db-dir[18985]: If this is not the case, make sure the /var/lib/mysql is empty before runn>
Dec 05 14:13:48 stdb01 systemd[1]: mariadb.service: Main process exited, code=exited, status=1/FAILURE
```
Vamos a elimnar el fichero **`mysql.sock`**
```bash
sudo rm /var/lib/mysql/mysql.sock
```
# Reiniciamos el servicio
```bash
sudo systemctl restart mariadb
```
Vamos a detener el servicio y eliminar el fichero mysql.sock y luego vamos a habiltar, inicializar servicio.
### Detener servicio
```bash
sudo systemctl disable --now mariadb
sudo systemctl stop mariadb
sudo rm /var/lib/mysql/mysql.sock
sudo systemctl status mariadb
```
### Habilitar y inicializar servicio
```bash
sudo systemctl start mariadb
sudo systemctl enable --now mariadb
sudo systemctl status mariadb
```
# Inspecionar los logs
Ya que no da mucha informacion para determinar el problema vamos a ver los logs de mariadb
```bash
sudo tail -n 50 /var/log/mariadb/mariadb.log
```

```text
2026-12-05 14:33:08 0 [ERROR] mariadbd: Can't create/write to file '/run/mariadb/mariadb.pid' (Errcode: 13 "Permission denied")
2026-12-05 14:33:08 0 [ERROR] Can't start server: can't create PID file: Permission denied
```
Al parecer hemos encontrado el error, vamos a ver que permisos **mariadb**
```bash
ls -ld /run/mariadb
```

```text
drwxr-xr-x 2 root mysql 40 Dec  5 13:10 /run/mariadb
```
Le vamos a cambiar el usuario
```bash
sudo chown -R mysql:mysql /run/mariadb
```
### Reiniciamos el servicio
```bash
sudo systemctl restart mariadb
sudo systemclt status mariadb
```

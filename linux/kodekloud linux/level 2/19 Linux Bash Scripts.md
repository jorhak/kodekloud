```
The production support team of `xFusionCorp Industries` is working on developing some bash scripts to automate different day to day tasks. One is to create a bash script for archiving website content files. They have a static website running on `App Server 1` in `Stratos Datacenter`, and they need to create a bash script named `blog_archive.sh` which should accomplish the following tasks. (Also remember to place the script under the `/scripts` directory on `App Server 1`).  
  

  

a. Create a zip archive named `xfusioncorp_blog.zip` of `/var/www/html/blog` directory.  
  

b. Save the archive in the `/archives/` directory on the `App Server 1`. This is a temporary storage, as archives from this location will be cleaned on a weekly basis. Therefore, the archive should also be copied to the `Nautilus Storage Server` so it can be retrieved later for validation purposes.  
  

c. Copy the created archive to the `Nautilus Storage Server` (`ststor01`, user `natasha`) in the `/archives/` location.  
  

d. Please make sure script won't ask for password while copying the archive file: set up passwordless SSH (a key) from the respective server user (for example, `tony` in case of `App Server 1`) to the Storage Server. That user must be able to run the script; the check deletes both archives and runs the script once as that user.  
  

e. Do not use sudo inside the script.

**Note:**  
The zip package must be installed on given App Server before executing the script. This package is essential for creating the zip archive of the website files. Install it manually outside the script. The `/scripts` and `/archives` directories already exist. Any path layout inside the zip is fine as long as it contains the website files.
```
# Ingresar al servidor
```bash
ssh tony@stapp01
```
## Ir al directorio
```bash
cd /scripts
```
## Crear script
```bash
vi blog_archive.sh
```

```bash
#!/bin/bash
# Description: Backup de sitio web estatico
# Filename: blog_archive.sh

zip -r /archives/xfusioncorp_blog.zip /var/www/html/blog

scp /archives/xfusioncorp_blog.zip natasha@ststor01:/archives/
```
## Dar permisos de ejecucion
```bash
sudo chmod 700 /scripts/blog_archive.sh
```
# Crear Key Pair
Como nos pide que no utilicemos la contrasena para autenticarnos vamos a crear un par de llaves para poder ingresar al servidor **ststor01**.
```bash
ssh-keygen -t ed25519 -C "ststro01"
```
## Copiar la llave al servidor
```bash
ssh-copy-id natasha@ststor01
```
# Ingresar a ststor01
```bash
ssh natasha@ststor01
exit
```
# Ejecutar script
```bash
./blog_archive.sh
```
# Verificar
### stapp01
Vamos a verificar que se hayan creado los ficheros correspondientes
```bash
ls ~/.ssh
ls /scripts
ls /archives
```
### ststor01
Vamos a ingresar al servidor y ver que se haya copiado el fichero
```bash
ssh natasha@ststor01
ls /archives
```
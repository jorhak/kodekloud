```
`xFusionCorp Industries` has planned to set up a common email server in `Stork DC`. After several meetings and recommendations they have decided to use `postfix` as their `mail transfer agent` and `dovecot` as an `IMAP/POP3` server. We would like you to perform the following steps:  
  

  

1. Install and configure `postfix` on `Stork DC` mail server.  
  

2. Create an email account `ravi@stratos.xfusioncorp.com` identified by `Rc5C9EyvbU`.  
  

3. Set its mail directory to `/home/ravi/Maildir`.  
  

4. Install and configure `dovecot` on the same server.
```
# Ingresar al servidor
```bash
ssh groot@stmail01
```
# Instalar posfix
```bash
sudo yum update -y
sudo yum install -y postfix dovecot s-nail
```
# Crear usuario
```bash
sudo useradd -m kareem
echo "kareem:8FmzjvFU6S" | sudo chpasswd
```
# Habilitar, inicilizar y ver estado del servicio
```bash
sudo systemctl enable --now postfix
sudo systemctl start postfix
sudo systemctl status postfix
journalctl -xeu postfix.service
```
# Configurar Postfix
```bash
sudo cp /etc/postfix/main.cf /etc/postfix/main.cf.bak
sudo vi /etc/postfix/main.cf
```

```text
mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain
myhostname = stmail01.stratos.xfusioncorp.com
mydomain = stratos.xfusioncorp.com
myorigin = $mydomain
home_mailbox = Maildir/
```

```bash
sudo systemctl restart postfix
```
# Configurar Dovecot
```bash
sudo vi /etc/dovecot/dovecot.conf
```
#### Before
```bash
#protocols = imap pop3 lmtp submission
```
#### After
```bash
protocols = imap pop3 lmtp submission
```

```bash
sudo vi /etc/dovecot/conf.d/10-mail.conf
```
#### Before
```bash
#   mail_location = maildir:~/Maildir
# mail_privileged_group =
```
#### After
```bash
   mail_location = maildir:~/Maildir
 mail_privileged_group = mail
```

```bash
sudo vi /etc/dovecot/conf.d/10-auth.conf
```
#### Before
```text
#disable_plaintext_auth = yes
auth_mechanisms = plain
```
#### After
```text
disable_plaintext_auth = no
auth_mechanisms = plain login
```
## Habilicar, inicializar y ver estado de servicio
```bash
sudo systemctl enable --now dovecot
sudo systemctl start dovecot
sudo systemctl status dovecot
sudo systemctl restart dovecot
```
# Verificar
```bash
echo "Correo de prueba para Kareem" | mail -s "Prueba Lab" kareem@stratos.xfusioncorp.com

sudo journalctl -u postfix -n 20 --no-pager

sudo ls -la /home/kareem/Maildir/new/
sudo cat /home/kareem/Maildir/new/1796071495.V1000a5Ie437fbM287261.stmail01
```
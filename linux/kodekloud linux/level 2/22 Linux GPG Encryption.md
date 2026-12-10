```
We have confidential data that needs to be transferred to a remote location, so we need to encrypt that data.We also need to decrypt data we received from a remote location in order to understand its content.  
  

  

On `storage server` in `Stratos Datacenter` we have private and public keys stored at `/home/*_key.asc`. Use these keys to perform the following actions.  
  
  
- Encrypt `/home/encrypt_me.txt` to `/home/encrypted_me.asc`.  
  
  
- Decrypt `/home/decrypt_me.asc` to `/home/decrypted_me.txt`. (Passphrase for decryption and encryption is `kodekloud`).  
  
  
- The user ID you can use is `kodekloud@kodekloud.com`.
```
# Ingresar al servidor
```bash
ssh natasha@ststor01
```
# Listar Keys
```bash
ls -l /home/*_key.asc
```
# Importamos llaves
```bash
gpg --import /home/public_key.asc

gpg --import /home/private_key.asc
# Ingresamos el phassphrase
```
# Obtener ID o correo de la clave
```bash
gpg --list-secret-keys --keyid-format LONG
# Caputramos el identificador
```
# Encriptar
```bash
sudo gpg --homedir /home/natasha/.gnupg --trust-model always -a -e -r kodekloud@kodekloud.com -o /home/encrypted_me.asc /home/encrypt_me.txt
```
# Desencriptar
```bash
sudo gpg --homedir /home/natasha/.gnupg --pinentry-mode loopback -o /home/decrypted_me.txt -d /home/decrypt_me.asc
# Ingresamos el phassphrase
```
# Verificar
```bash
cat /home/encrypted_me.asc
```

```bash
cat /home/decrypted_me.txt
```

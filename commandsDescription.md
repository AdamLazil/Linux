### 1. Virtual Machine & Network Setup

- VM connected to **private network**
- Static IP assigned manually

Example network configuration:

```text
IP address: 192.168.10.21
Netmask:    255.255.255.0
Gateway:    192.168.10.20
```

Verification commands

```bash
ip a
ip route
ping
```

### 2. Initial System setup

```bash
sudo apt update && sudo apt upgrade -y
```

### 3. User management

```bash
sudo adduser sysadmin
sudo usermod -aG sudo sysadmin

groups sysadmin
```

### 4. SSH Key

generation of RSA key on **Host machine**

```bash
ssh-keygen -t rsa -b 4096
# copy public key for VM
cat ~/.ssh/id_rsa.pub
```

insert manualy public key from host machine to **VM**

```bash
# if folder exists
sudo nano ~/sysadmin/.ssh/authorized_keys
# if not exists
mkdir -p ~/.ssh
sudo nano ~/.ssh/authorized_keys
# set folder permissions
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
chown -R sysadmin:sysadmin ~/.ssh

```

setting SSH configuration

```bash
sudo nano /etc/ssh/sshd_config

#set rules
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes

```

### 5. Apache & PHP Installation

```bash
sudo apt install apache2 php libapache2-mod-php -y

#check service status
sudo systemctl status apache2
```

### 6. Apache custom port configuration

```bash
sudo nano /etc/apache2/ports.conf

#set port
Listen 8081
```

### 7. Web root setup

```bash
sudo mkdir ~/sysadmin/srv

# set permission
sudo chmod -R 755 /srv
```

### 8. VirtualHost Configuration

new site configuration

```bash
sudo nano /etc/apache2/sites-available/engeto.conf
```

engeto.conf

```apache
<VirtualHost *:8081>
    ServerName sysadmin@localhost
    DocumentRoot /srv

    <Directory /srv>
        AllowOverride none
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/engeto_error.log
    CustomLog ${APACHE_LOG_DIR}/engeto_access.log combined
</VirtualHost>
```

enable site

```bash
sudo a2ensite engeto.conf
sudo a2dissite 000-default.conf
sudo systemctl reload apache2
```

### 9. PHP Deployment

```bash
sudo wget https://raw.githubusercontent.com/ENGETO-Academy/Linux-public/main/files/Engeto_Projekt_3.php -P /srv

#check
ls -l /srv
```

### 10. Check configuration

```bash
sudo apachectl configtest
sudo ss -tulpn | grep apache
```

### 11. Final result

```bash
http://192.168.10.21:8081/Engeto_Projekt_3.php
```

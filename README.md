# Wordpress 
 Wordpress is Most Popular open Souce blogging system and Content Management System which uses LAMP(Linux,Apache,MYSQL,PHP) stack  
# Wordpress Website Deployment (Manually) with Vagrant

## 📋 Prerequisites
 Tool are Required to be installed on host machine:
- Vagrant (VM Automation tool) 
- Oracle Virtual Box (hypervisor) with box Ubuntu/Jammy64
- Internet connection (to download base box and website templates)
- Git bash (CLI(Command line Interface) in Windows which let us use Unix/Linux like commands)
---

## ⚙️ Vagrant Configuration
- **Base Box:** `Ubuntu/jammy64`
- **Private Network:** `192.168.56.32`
- **Public Network:** Bridged mode
- **Memory:** 2 GB RAM

---

## 🚀 Setup Instructions

### 1️⃣ Start the Virtual Machine
```bash
vagrant up
```

### 2️⃣ Access the VM:
```bash
vagrant ssh
```

### 3️⃣ Install Dependencies

Inside the VM:
```bash
ip addr show ##Check Ip address of machine
sudo hostnamectl set-hostname wordpress ##Set hostname of machine
sudo apt update
sudo apt install apache2 \
                 ghostscript \
                 libapache2-mod-php \
                 mysql-server \
                 php \
                 php-bcmath \
                 php-curl \
                 php-imagick \
                 php-intl \
                 php-json \
                 php-mbstring \
                 php-mysql \
                 php-xml \
                 php-zip   ##Installing Dependencies for Wordpress 
```

### 4️⃣ Download WordPress:
**WordPress:**
```bash
sudo mkdir -p /srv/www
sudo chown www-data: /srv/www
curl https://wordpress.org/latest.tar.gz | sudo -u www-data tar zx -C /srv/www
```

### 5️⃣ Configure Apache for WordPress
```bash
cat >/etc/apache2/sites-available/wordpress.conf <<EOF
<VirtualHost *:80>
    DocumentRoot /srv/www/wordpress
    <Directory /srv/www/wordpress>
        Options FollowSymLinks
        AllowOverride Limit Options FileInfo
        DirectoryIndex index.php
        Require all granted
    </Directory>
    <Directory /srv/www/wordpress/wp-content>
        Options FollowSymLinks
        Require all granted
    </Directory>
</VirtualHost>
EOF
sudo a2ensite wordpress 
sudo a2enmod rewrite
sudo a2dissite 000-default
sudo service apache2 reload
```
### 6️⃣ Configure WordPress DATABASE
```bash
$ sudo mysql -u root
mysql> CREATE DATABASE wordpress
mysql> CREATE USER wordpress@localhost IDENTIFIED BY '<your-password>';
mysql>GRANT ALL PRIVILEGES ON wordpress.* TO 'wordpress'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```
### 6️⃣ Configure WordPress to connect the DATABASE

```bash
sudo -u www-data cp /srv/www/wordpress/wp-config-sample.php /srv/www/wordpress/wp-config.php

sudo -u www-data sed -i 's/database_name_here/wordpress/' /srv/www/wordpress/wp-config.php
sudo -u www-data sed -i 's/username_here/wordpress/' /srv/www/wordpress/wp-config.php
sudo -u www-data sed -i 's/password_here/<your-password>/' /srv/www/wordpress/wp-config.php
```

### 6️⃣ Restart Apache and Mysql
```bash
systemctl restart mysql
systemctl restart apache2
   
```
---
## 🌐 Access the Websites
- **WordPress:** [http://192.168.56.22/](http://192.168.56.32/)
---
## 🛑 Stopping and Removing the VM
Stop the VM:
```bash
vagrant halt
```
Destroy the VM:
```bash
vagrant destroy
```

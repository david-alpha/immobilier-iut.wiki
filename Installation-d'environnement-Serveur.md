**Installation du Serveur**

- apache2
- php > 7.3
- mysql (maria db)
   - 1 base de données
- phpmyadmin
- Composer
- Symfony

Pour Windows en local, vous pouvez utiliser un des logiciels suivants 
- EasyPhp
- Wamp
- Laragon

Pour debian 10 : 
su root
apt-get update
apt-get upgrade


Installation d'apache
apt-get install apache2

apt-get install apt-transport-https lsb-release ca-certificates

wget -O /etc/apt/trusted.gpg.d/php.gpg https://packages.sury.org/php/apt.gpg
echo "deb https://packages.sury.org/php/ $(lsb_release -sc) main" > /etc/apt/sources.list.d/php.list
apt-get update

pt install php8.0 libapache2-mod-php8.0 php8.0-mysql php8.0-curl php8.0-gd php8.0-intl php8.0-sqlite3 php8.0-gmp php8.0-mbstring php8.0-xml php8.0-zip

apt-get upgrade
systemctl reload apache2

installation phpmyadmin
#########################
wget https://files.phpmyadmin.net/phpMyAdmin/5.0.4/phpMyAdmin-5.0.4-all-languages.zip
unzip phpMyAdmin-4.9.0.1-all-languages.zip -d /opt  -> remplmacer la version de phpmyadmin
ls -lh /opt
mv -v /opt/phpMyAdmin-4.9.0.1-all-languages /opt/phpMyAdmin
chown -Rfv www-data:www-data /opt/phpMyAdmin

nano /etc/apache2/sites-available/phpmyadmin.conf
recopier les lignes ci dessous
<VirtualHost *:9000>
ServerAdmin webmaster@localhost
DocumentRoot /opt/phpMyAdmin
 
<Directory /opt/phpMyAdmin>
Options Indexes FollowSymLinks
AllowOverride none
Require all granted
</Directory>
ErrorLog ${APACHE_LOG_DIR}/error_phpmyadmin.log
CustomLog ${APACHE_LOG_DIR}/access_phpmyadmin.log combined
</VirtualHost>

nano /etc/apache2/ports.conf
puis rajouter une ligne listen 9000

ln -s /etc/apache2/sites-available/phpmyadmin.conf /etc/apache2/sites-enabled/
systemctl restart apache2

installation de composer
###########################
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php -r "if (hash_file('sha384', 'composer-setup.php') === '756890a4488ce9024fc62c56153228907f1545c228516cbf63f885e036d37e9a59d27d63f46af1d4d07ee0f76181c7d3') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
php composer-setup.php
php -r "unlink('composer-setup.php');"
mv composer.phar /usr/local/bin/composer

lien :
https://linuxhint.com/install_phpmyadmin_debian_10/
http://jc.etiemble.free.fr/abc/index.php/trucs-astuces/lamp/debian10php8x
https://getcomposer.org/doc/00-intro.md#downloading-the-composer-executable





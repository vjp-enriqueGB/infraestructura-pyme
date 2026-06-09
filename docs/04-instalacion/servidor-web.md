# 04. GuÃ­a de InstalaciÃ³n: Servidor Web Apache y PHP

## InstalaciÃ³n del Servidor Apache
Para instalar el servidor web Apache junto con los paquetes necesarios para PHP, ejecutamos:
```bash
sudo apt update
sudo apt install -y apache2 php8.2 libapache2-mod-php8.2 php8.2-mysql
```

## ConfiguraciÃ³n del Virtual Host
Creamos el archivo `/etc/apache2/sites-available/pyme-web.conf`:
```apache
<VirtualHost *:80>
    ServerAdmin webmaster@pyme.com
    DocumentRoot /var/www/html/pyme-web
    ServerName pyme.com
    ErrorLog ${APACHE_LOG_DIR}/pyme_error.log
    CustomLog ${APACHE_LOG_DIR}/pyme_access.log combined
</VirtualHost>
```
Habilitamos el sitio y reiniciamos:
```bash
sudo a2ensite pyme-web.conf
sudo a2dissite 000-default.conf
sudo systemctl restart apache2
```

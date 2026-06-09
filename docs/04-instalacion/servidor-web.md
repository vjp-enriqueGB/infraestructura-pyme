# 04. GuÃ­a de InstalaciÃ³n: Servidor Web Apache y PHP

## InstalaciÃ³n del Servidor Apache
Para instalar el servidor web Apache junto con los paquetes necesarios para PHP, ejecutamos:
```bash
sudo apt update
sudo apt install -y apache2 php8.2 libapache2-mod-php8.2 php8.2-mysql
```

## ConfiguraciÃ³n de Puertos y Virtual Host de Apache
Dado que el balanceador HAProxy escucharÃ¡ en los puertos externos estÃ¡ndar (80 y 443), configuramos Apache para que atienda las peticiones en el puerto local **8080**.

1. Editamos el archivo `/etc/apache2/ports.conf` para cambiar el puerto de escucha:
   ```apache
   Listen 8080
   ```
2. Modificamos nuestro Virtual Host `/etc/apache2/sites-available/pyme-web.conf` para vincularlo al puerto 8080:
   ```apache
   <VirtualHost *:8080>
       ServerAdmin webmaster@pyme.com
       DocumentRoot /var/www/html/pyme-web
       ServerName pyme.com
       ErrorLog ${APACHE_LOG_DIR}/pyme_error.log
       CustomLog ${APACHE_LOG_DIR}/pyme_access.log combined
   </VirtualHost>
   ```
3. Reiniciamos Apache:
   ```bash
   sudo systemctl restart apache2
   ```

---

## ConfiguraciÃ³n del Balanceador de Carga HAProxy
1. Instalamos el balanceador en el sistema:
   ```bash
   sudo apt install -y haproxy
   ```
2. Editamos su archivo de configuraciÃ³n general en `/etc/haproxy/haproxy.cfg` para enrutar el trÃ¡fico HTTP entrante hacia el backend local de Apache:
   ```haproxy
   frontend http_front
       bind *:80
       stats uri /haproxy?stats
       default_backend apache_backend

   backend apache_backend
       balance roundrobin
       server web_local 127.0.0.1:8080 check
   ```
3. Reiniciamos el servicio de HAProxy:
   ```bash
   sudo systemctl restart haproxy
   ```

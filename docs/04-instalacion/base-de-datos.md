# 04. GuÃ­a de InstalaciÃ³n: Base de Datos MySQL

## InstalaciÃ³n de MySQL Server
Instalamos el motor relacional mediante los repositorios oficiales de Ubuntu:
```bash
sudo apt install -y mysql-server
sudo mysql_secure_installation
```

## CreaciÃ³n de Bases de Datos y Usuarios
Accedemos a MySQL y ejecutamos el aprovisionamiento de las dos bases de datos requeridas:
```sql
CREATE DATABASE web_publica CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE DATABASE gestion_interna CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

CREATE USER 'web_user'@'localhost' IDENTIFIED BY 'PasswordSeguro123!';
CREATE USER 'internal_user'@'localhost' IDENTIFIED BY 'InternalSeguro456!';

GRANT SELECT, INSERT, UPDATE, DELETE ON web_publica.* TO 'web_user'@'localhost';
GRANT ALL PRIVILEGES ON gestion_interna.* TO 'internal_user'@'localhost';

FLUSH PRIVILEGES;
```

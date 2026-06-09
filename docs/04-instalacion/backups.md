# 04. PolÃ­tica y ConfiguraciÃ³n de Copias de Seguridad (Backups)

## Estrategia de Respaldo
- **Base de Datos:** Copia lÃ³gica diaria automatizada.
- **Archivos Web:** Copia incremental de directorios pÃºblicos.
- **Almacenamiento:** Los backups se guardarÃ¡n localmente en `/backup` y se sincronizarÃ¡n con un servidor de almacenamiento externo.

## Script Automatizado de Copias de Seguridad (`/opt/backup.sh`)
El administrador del sistema utilizarÃ¡ el siguiente script bash programado de forma automÃ¡tica:

```bash
#!/bin/bash
# ConfiguraciÃ³n de variables del sistema
BACKUP_DIR="/backup/diario"
FECHA=$(date +%Y-%m-%d)
RETENCION=7

# Crear el directorio si no existe
mkdir -p $BACKUP_DIR

# 1. Copia lÃ³gica de bases de datos
mysqldump -u web_user -p'PasswordSeguro123!' --all-databases | gzip > $BACKUP_DIR/mysql_backup_$FECHA.sql.gz

# 2. SincronizaciÃ³n incremental del directorio web mediante rsync
rsync -avz --delete /var/www/html/ $BACKUP_DIR/www_files_backup/

# 3. Limpieza de respaldos anteriores a 7 dÃ­as para optimizar almacenamiento
find $BACKUP_DIR/ -name "mysql_backup_*" -mtime +$RETENCION -exec rm {} \;

echo "Backup completado correctamente el $FECHA"
```

## PlanificaciÃ³n de la Tarea Cron
Configuramos la ejecuciÃ³n automÃ¡tica diaria a las **02:00 AM** editando el crontab global (`sudo crontab -e`):
```cron
0 2 * * * /bin/bash /opt/backup.sh >> /var/log/backup_cron.log 2>&1
```

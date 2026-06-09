# 05. Manual de Operaciones y Mantenimiento Diario

Este documento detalla las rutinas periÃ³dicas recomendadas para el administrador de sistemas.

## VerificaciÃ³n del Estado de Servicios
Es indispensable comprobar el correcto estado operacional de los demonios principales del sistema:
```bash
systemctl status apache2
systemctl status mysql
systemctl status netdata
systemctl status haproxy
```

## EstadÃ­sticas del Balanceador HAProxy
Es posible verificar las conexiones activas y la carga del balanceador analizando el archivo de estadÃ­sticas o mediante consola ejecutando:
```bash
echo "show info" | sudo socat stdio /var/run/haproxy.stat
```
TambiÃ©n se puede acceder vÃ­a navegador a la URL `http://<IP_servidor>/haproxy?stats` configurada en el archivo general de frontend.

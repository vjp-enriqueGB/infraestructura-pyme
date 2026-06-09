# 05. Manual de Operaciones y Mantenimiento Diario

Este documento detalla las rutinas periÃ³dicas recomendadas para el administrador de sistemas.

## VerificaciÃ³n del Estado de Servicios
Es indispensable comprobar el correcto estado operacional de los demonios principales del sistema:
```bash
systemctl status apache2
systemctl status mysql
systemctl status netdata
```

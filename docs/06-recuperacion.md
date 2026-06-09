# 06. Plan de RecuperaciÃ³n ante Desastres (DRP)

Procedimientos paso a paso para recuperar la operatividad de los sistemas ante fallos crÃ­ticos.

## RestauraciÃ³n de Base de Datos
Para restaurar la base de datos a partir de una exportaciÃ³n lÃ³gica previa (`mysqldump`):
```bash
mysql -u root -p web_publica < /backup/mysql/web_publica_backup.sql
```

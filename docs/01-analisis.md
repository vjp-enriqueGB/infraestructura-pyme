# 01. AnÃ¡lisis de Requisitos del Cliente

## Requerimientos del Negocio
El cliente es una pequeÃ±a empresa (PYME) que requiere establecer su presencia en la web corporativa y disponer de una herramienta web de gestiÃ³n interna para sus empleados.

## Requisitos No Funcionales de Sistemas
1. **Disponibilidad:** El portal web debe tener un tiempo de actividad del 99.5%.
2. **Seguridad:** Los datos deben viajar cifrados por HTTPS. El acceso administrativo remoto al servidor debe estar restringido.
3. **Resiliencia:** Copias de seguridad automÃ¡ticas diarias y un plan documentado de restauraciÃ³n.
4. **MonitorizaciÃ³n:** El administrador debe ver en tiempo real el consumo de CPU, memoria y salud general del sistema.

## Stack TecnolÃ³gico Propuesto
- **Sistema Operativo:** Ubuntu Server 22.04 LTS (Soporte a largo plazo).
- **Servidor Web:** Apache HTTP Server.
- **Base de Datos:** MySQL Server.
- **Motor Backend:** PHP 8.2.

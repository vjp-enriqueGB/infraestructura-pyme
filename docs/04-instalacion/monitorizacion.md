# 04. MonitorizaciÃ³n del Sistema (Netdata)

## Requisitos de MonitorizaciÃ³n
Para asegurar un rendimiento Ã³ptimo, el sistema recogerÃ¡ mÃ©tricas clave del sistema operativo con un intervalo de actualizaciÃ³n de un segundo.

## Herramienta Seleccionada: Netdata
Se selecciona Netdata debido a su ligereza, visualizaciÃ³n en tiempo real y nula sobrecarga en entornos de pocos recursos.

## InstalaciÃ³n Automatizada
Ejecutamos el script oficial de instalaciÃ³n de Netdata en modo Kickstart:
```bash
wget -O /tmp/netdata-kickstart.sh https://get.netdata.cloud/kickstart.sh && sh /tmp/netdata-kickstart.sh --non-interactive
```

## VerificaciÃ³n de MÃ©tricas
Una vez completado el instalador, la consola web estarÃ¡ disponible en el puerto local 19999. Permite inspeccionar en tiempo real:
- Porcentaje de carga del procesador (CPU) y picos de consumo.
- Espacio libre de almacenamiento en disco `/var/www` y `/backup`.
- Ancho de banda y consumo de red de interfaces virtuales.
- Consultas activas y latencia en base de datos MySQL.

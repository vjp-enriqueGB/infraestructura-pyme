# 02. DiseÃ±o de Arquitectura e Infraestructura

## Arquitectura de Red y Capas
El sistema se diseÃ±a en una estructura clÃ¡sica de tres capas alojada en un Ãºnico servidor de producciÃ³n para optimizar costes iniciales, manteniendo el aislamiento de red en los puertos.

## Tabla de Componentes de Software (Versiones)

| Componente | Rol en el Sistema | VersiÃ³n Base |
| :--- | :--- | :---: |
| Ubuntu Server | Sistema Operativo AnfitriÃ³n | 22.04 LTS |
| Apache | Servidor HTTP | 2.4.60 |
| MySQL | Motor de Base de Datos | 8.0 |
| PHP | IntÃ©rprete del Backend | 8.2 |
| Certbot | SSL/TLS automÃ¡tico (aÃ±adido) | 2.9 |

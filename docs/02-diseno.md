# 02. DiseÃ±o de Arquitectura e Infraestructura

## Arquitectura de Red y Capas
El cliente ha solicitado la incorporaciÃ³n de un balanceador de carga HTTP delante del servidor de aplicaciones web. Esto permite aislar el servidor Apache y preparar el sistema para una futura escalabilidad mediante mÃºltiples nodos redundantes.

```mermaid
graph TD
    Cliente[Cliente Web] -->|Puertos 80/443 HTTPS| Balanceador[Balanceador HAProxy]
    Balanceador -->|Puerto 8080 HTTP| Apache[Servidor Apache]
    Apache -->|MÃ³dulo PHP| PHP[Motor PHP 8.2]
    PHP -->|Puerto 3306| MySQL[(Base de Datos MySQL)]
```

## Tabla de Componentes de Software (Versiones)

| Componente | Rol en el Sistema | VersiÃ³n Base |
| :--- | :--- | :---: |
| Ubuntu Server | Sistema Operativo AnfitriÃ³n | 22.04 LTS |
| HAProxy | Balanceador de Carga HTTP | 2.6 |
| Apache | Servidor HTTP Backend | 2.4.60 |
| MySQL | Motor de Base de Datos | 8.0 |
| PHP | IntÃ©rprete del Backend | 8.2 |
| Certbot | SSL/TLS automÃ¡tico | 2.9 |

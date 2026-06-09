# Proyecto de DocumentaciÃ³n: Despliegue de Infraestructura LAMP con HAProxy y MonitorizaciÃ³n

Este repositorio contiene la planificaciÃ³n detallada, el diseÃ±o fÃ­sico, las guÃ­as tÃ©cnicas de aprovisionamiento, seguridad y el manual operativo de la plataforma de red del cliente.

## Integrantes del Equipo (Pareja de Trabajo)
- **Documentalista de plataforma / Sistemas:** Enrique GonzÃ¡lez Bueno (Miembro A)
- **Documentalista de operaciones / Redes:** Alejandro Ruiz (Miembro B)

---

## Estructura de DocumentaciÃ³n del Repositorio

A continuaciÃ³n se indexan los archivos de entrega que forman el proyecto de infraestructura de sistemas:

1. **PlanificaciÃ³n y DiseÃ±o Inicial**:
   - [AnÃ¡lisis de Requisitos del Cliente](file:///docs/01-analisis.md): EvaluaciÃ³n de necesidades operativas de la PYME y elecciÃ³n del stack de software.
   - [DiseÃ±o de Arquitectura](file:///docs/02-diseno.md): Diagrama en bloques e infraestructura web con versiones detalladas de los componentes.
   - [PlanificaciÃ³n temporal (Gantt)](file:///docs/03-planificacion.md): Plan de entrega temporal estructurado por etapas.

2. **GuÃ­as TÃ©cnicas de InstalaciÃ³n y Aprovisionamiento**:
   - [InstalaciÃ³n del Servidor Web](file:///docs/04-instalacion/servidor-web.md): Pasos de instalaciÃ³n de Apache, integraciÃ³n con el motor PHP 8.2 y balanceador HAProxy.
   - [Base de Datos Relacional](file:///docs/04-instalacion/base-de-datos.md): CreaciÃ³n de bases de datos de producciÃ³n corporativa e interna de gestiÃ³n y configuraciÃ³n de permisos de usuarios MySQL.
   - [Seguridad del Servidor y Firewall](file:///docs/04-instalacion/ssh-firewall.md): Endurecimiento de SSH y reglas de cortafuegos restrictivas con UFW.
   - [MonitorizaciÃ³n en Tiempo Real](file:///docs/04-instalacion/monitorizacion.md): InstalaciÃ³n de Netdata para comprobar la salud de los servicios.
   - [Copias de Seguridad (Backups)](file:///docs/04-instalacion/backups.md): Script automatizado en bash y programaciÃ³n cron para la salvaguarda de datos.

3. **Mantenimiento y Soporte Post-InstalaciÃ³n**:
   - [Manual de Operaciones y Mantenimiento](file:///docs/05-operacion.md): Comprobaciones diarias para el administrador.
   - [Plan de RecuperaciÃ³n ante Desastres](file:///docs/06-recuperacion.md): Pautas de recuperaciÃ³n y despliegue rÃ¡pido desde copias de seguridad.
   - [RevisiÃ³n y ReflexiÃ³n final](file:///REVISION.md): Lecciones aprendidas por los alumnos sobre el control de versiones en Git y la resoluciÃ³n de conflictos.
   - [Seguimiento de Tareas](file:///tareas.md): Cuadro de control de la evoluciÃ³n del proyecto.
   - [Registro de Versiones](file:///CHANGELOG.md): Cambios estructurados aplicados al proyecto.

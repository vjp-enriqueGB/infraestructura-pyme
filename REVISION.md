# Informe de RevisiÃ³n y Reflexiones del Proyecto

**Integrantes del Equipo:** Enrique GonzÃ¡lez Bueno y Alejandro Ruiz  
**Curso:** 2Âº DAM  

---

## 1. Conflictos de Control de Versiones Enfrentados

### Conflicto 1: EdiciÃ³n de la Tabla de Versiones en `02-diseno.md` (SesiÃ³n 2)
- **Causa:** Ambos miembros modificamos la misma secciÃ³n del archivo `02-diseno.md` de forma simultÃ¡nea. El Miembro A actualizÃ³ el servidor Apache a la versiÃ³n de seguridad `2.4.60` en su rama, mientras que el Miembro B modificÃ³ el servidor Apache a la versiÃ³n `2.4.59` y aÃ±adiÃ³ la fila correspondiente a `Certbot` en su rama paralela.
- **ResoluciÃ³n:** Al integrar la rama del Miembro B, Git reportÃ³ el conflicto. Se realizÃ³ un merge local en la rama del Miembro B para unificar las aportaciones: se decidiÃ³ conservar la versiÃ³n mÃ¡s moderna del servidor HTTP (Apache `2.4.60`) propuesta por A e incorporar la nueva herramienta de SSL (Certbot `2.9`) aportada por B.

### Conflicto 2: ConfiguraciÃ³n del Cortafuegos en `ssh-firewall.md` (SesiÃ³n 3)
- **Causa:** Tras el intercambio de roles, modificamos el mismo rango en el archivo `ssh-firewall.md`. El Miembro A definiÃ³ reglas especÃ­ficas del comando `ufw allow` para las IPs de desarrollo, mientras que el Miembro B aÃ±adiÃ³ directivas globales del cortafuegos y el comando `ufw enable`.
- **ResoluciÃ³n:** Para consolidar esta uniÃ³n, optamos por utilizar la estrategia de **Rebase** (`git pull --rebase`). Al realizar el rebase, Git detuvo la aplicaciÃ³n de commits informando de colisiones de lÃ­neas. Abrimos el archivo, eliminamos los marcadores de Git (`<<<<<<<`, `=======`, `>>>>>>>`) y combinamos ordenadamente ambos enfoques: configuramos la polÃ­tica restrictiva predeterminada, aÃ±adimos los accesos especÃ­ficos por IP y habilitamos finalmente el servicio. Completamos con `git rebase --continue`.

---

## 2. Comandos Git mÃ¡s Utilizados y Flujo de Trabajo
Durante las sesiones de trabajo, los comandos que mÃ¡s pusimos en prÃ¡ctica fueron:
1. `git checkout -b <nombre-rama>`: Para aislar el desarrollo de nuevas guÃ­as y no pisar la rama de producciÃ³n `main`.
2. `git pull --rebase origin main`: Fundamental para actualizar nuestra rama de trabajo aplicando nuestras modificaciones locales sobre los commits recientes de `main`, logrando un Ã¡rbol grÃ¡fico de commits lineal.
3. `git status` y `git diff`: Constante chequeo para revisar los cambios de los archivos antes de confirmar.
4. `git push --force-with-lease`: Empleado por el Miembro B para subir la rama tras realizar la resoluciÃ³n de conflictos por rebase, de manera segura sin sobreescribir commits accidentales en el remoto.

---

## 3. Lecciones Aprendidas y EvaluaciÃ³n de Roles
- **Intercambio de Roles:** El intercambio de roles a mitad del proyecto (Sistemas <--> Redes y Operaciones) nos ayudÃ³ a que ambos integrantes conociÃ©ramos todas las Ã¡reas del proyecto. EvitÃ³ la especializaciÃ³n exclusiva y nos forzÃ³ a leer, comprender y validar la sintaxis de las guÃ­as redactadas por nuestro compaÃ±ero.
- **Merge frente a Rebase:** Entendimos que `git merge` registra la bifurcaciÃ³n histÃ³rica real mediante un commit de fusiÃ³n (Ãºtil para auditar integraciones de ramas completas), mientras que `git rebase` reescribe el historial de commits situando nuestro trabajo encima de la rama base, lo que da como resultado un historial mucho mÃ¡s limpio, ordenado y fÃ¡cil de rastrear.

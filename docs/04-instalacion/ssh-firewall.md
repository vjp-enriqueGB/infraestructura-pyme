# 04. ConfiguraciÃ³n de Seguridad: SSH y Cortafuegos UFW

El acceso remoto y la seguridad a nivel de puertos de red se gestionan mediante las siguientes directivas de endurecimiento del servidor.

## ConfiguraciÃ³n de Acceso SSH Administrativo
Para evitar ataques de fuerza bruta, editamos `/etc/ssh/sshd_config`:
- Cambiar puerto estÃ¡ndar: `Port 2222`
- Bloquear acceso a root: `PermitRootLogin no`
- Forzar acceso por llaves criptogrÃ¡ficas: `PubkeyAuthentication yes`

## ConfiguraciÃ³n del Firewall Cortafuegos con UFW
Establecemos la polÃ­tica restrictiva predeterminada y definimos las reglas de entrada seguras:

```bash
# Denegar todo el trÃ¡fico entrante de forma predeterminada
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Permitir SSH Ãºnicamente desde la subred interna de la oficina de desarrollo
sudo ufw allow from 192.168.1.0/24 to any port 2222 comment 'SSH Oficina'

# Permitir trÃ¡fico web HTTP y HTTPS para producciÃ³n
sudo ufw allow 80/tcp comment 'Web HTTP'
sudo ufw allow 443/tcp comment 'Web HTTPS Secure'

# Activar el firewall del sistema
sudo ufw enable
```

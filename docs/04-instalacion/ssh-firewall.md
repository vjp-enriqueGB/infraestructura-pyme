# 04. ConfiguraciÃ³n de Seguridad: SSH y Cortafuegos UFW

El acceso remoto y la seguridad a nivel de puertos de red se gestionan mediante las siguientes directivas.

## Reglas UFW
- Permitir SSH solo desde IP de la oficina: `ufw allow from 192.168.1.0/24 to any port 22`
- Permitir trÃ¡fico web: `ufw allow 80/tcp` y `ufw allow 443/tcp`

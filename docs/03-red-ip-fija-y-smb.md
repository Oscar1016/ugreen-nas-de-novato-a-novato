# 03. Red local y carpetas compartidas: IP fija y SMB

Antes de instalar aplicaciones o mapear carpetas del NAS en tu ordenador, hay dos pasos básicos en la red local de casa: **darle una IP fija al NAS** y activar **SMB**.

---

## 1. ¿Por qué asignar una IP fija (estática) al NAS?

Por defecto, el router asigna direcciones IP dinámicas mediante **DHCP** (por ejemplo `192.168.1.45`). Si se va la luz o reinicias el router, el NAS puede recibir otra IP distinta (`192.168.1.62`) y dejarían de funcionar tus accesos directos, unidades de red SMB y marcadores.

### Dos formas de fijarla

1. **Reserva DHCP en el router (recomendado para empezar):**
   - Entras en la configuración de tu router y vinculas la dirección **MAC** del NAS a una IP concreta (por ejemplo `192.168.1.100`).
   - Ventaja: aunque cambies ajustes del NAS, el router siempre le dará la misma IP y nunca habrá conflictos con otro dispositivo.
2. **IP manual en UGOS Pro:**
   - Configuras directamente la IP estática, máscara de subred (`255.255.255.0`), puerta de enlace (la IP de tu router, normalmente `192.168.1.1`) y DNS.
   - Si la pones manual, elige una IP fuera del rango automático DHCP del router para evitar colisiones con móviles o portátiles.

---

## 2. ¿Qué es SMB y para qué sirve?

**SMB (*Server Message Block*)** es el protocolo estándar para compartir carpetas en red local. Permite ver las carpetas de tu NAS dentro del explorador de archivos de Windows, macOS o Linux como si estuvieran conectadas por cable.

### Cómo conectarte desde tu ordenador

Suponiendo que tu NAS tiene la IP fija `192.168.1.100` y una carpeta compartida llamada `Documentos`:

- **En Windows (Explorador de archivos):**
  - Escribe en la barra de direcciones:
    ```text
    \\192.168.1.100\Documentos
    ```
  - También puedes hacer clic derecho sobre *Este equipo* → **Conectar a unidad de red** para asignarle una letra (por ejemplo `Z:`).
- **En Linux (gestor de archivos como Nautilus / Dolphin / Thunar):**
  - En *Conectar con el servidor*, escribe:
    ```text
    smb://192.168.1.100/Documentos
    ```

### Buenas prácticas de novato con SMB

- **No uses la cuenta administradora principal para todo:** crea un usuario específico en UGOS Pro con permisos solo en las carpetas que necesite ese ordenador.
- **Usa SMB solo en tu red local** (o a través de VPN como Tailscale si estás fuera); nunca expongas los puertos de SMB directamente a internet.

---

⬅️ [Anterior: Almacenamiento, ext4 y RAID](02-almacenamiento-ext4-raid.md) | ➡️ [Siguiente: Docker y YAML fácil](04-docker-y-yaml-facil.md)

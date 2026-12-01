# 03. Red local y carpetas compartidas: IP fija (DHCP estático) y SMB

Una vez instalados los discos y creado el almacenamiento, el siguiente paso fundamental es asegurarte de que tu NAS sea siempre fácil de localizar dentro de casa y poder usar sus carpetas cómodamente desde el ordenador.

---

## 1. Por qué asignar una IP fija mediante DHCP estático

Por defecto, los routers domésticos reparten direcciones IP de forma dinámica cada vez que un dispositivo se conecta o se reinicia el router. Eso significa que hoy tu NAS puede estar en la `192.168.1.45` y mañana cambiar a la `192.168.1.83`.

Para evitar este problema, lo más recomendable es entrar en la configuración de tu router, ir al apartado de **DHCP estático** (también llamado *Reserva DHCP* o *IP estática por MAC*) y **vincular la dirección física (MAC) del NAS a una IP fija** (por ejemplo, `192.168.1.100`).

### Ventajas prácticas de hacerlo desde el principio

- **Acceso inmediato al escritorio web del NAS:** Puedes guardar en favoritos la dirección web de **UGOS Pro** y entrar siempre a la primera, sin tener que abrir el panel del router o usar apps de escaneo de red para averiguar qué IP le ha tocado ese día.
- **Conexiones de red estables:** Las unidades de red montadas en tus ordenadores y las rutas hacia servicios Docker no se romperán tras un corte de luz o reinicio del router.
- **Sin conflictos de IP:** Al gestionarlo desde el propio DHCP del router, te aseguras de que ningún móvil o portátil reciba esa misma IP por error.

---

## 2. El protocolo SMB explicado de forma sencilla

**SMB (*Server Message Block*)** es el protocolo de red estándar que permite compartir carpetas entre equipos dentro de una misma red local. Dicho de manera simple, es el "idioma" que hace que un ordenador vea las carpetas de tu NAS como si estuvieran conectadas físicamente a él.

Gracias a SMB puedes **añadir el almacenamiento del NAS a tu PC como si fuese un disco duro interno o externo más**, conectándolo como una **unidad de red**.

### Cómo conectarte según tu sistema

Suponiendo que la IP fija de tu NAS es `192.168.1.100` y tienes una carpeta llamada `Documentos`:

- **En Windows (Unidad de red):**
  1. Abre el *Explorador de archivos* → haz clic derecho sobre **Este equipo** → **Conectar a unidad de red**.
  2. Elige una letra de unidad (por ejemplo, `Z:`) y escribe la ruta:
     ```text
     \\192.168.1.100\Documentos
     ```
  3. Introduce el usuario y contraseña del NAS y marca recordar credenciales si es tu equipo personal. A partir de ese momento verás esa carpeta junto a tu disco `C:`.
- **En Linux:**
  - También puedes usar SMB sin problema desde el gestor de archivos (Nautilus, Dolphin, Thunar…) en *Conectar con el servidor* usando su protocolo:
    ```text
    smb://192.168.1.100/Documentos
    ```
  - Si prefieres integrarlo de forma permanente en el sistema de archivos, también se puede montar mediante `cifs-utils` (el cliente SMB/CIFS de Linux).

---

## 3. Usuarios y permisos: no hace falta compartir todo el NAS

Una de las grandes ventajas de gestionar el almacenamiento desde un NAS (como **UGOS Pro**) frente a un disco USB suelto es el **control de acceso por usuario**.

En el panel del NAS puedes **crear varias cuentas de usuario** y definir con precisión qué carpetas puede **leer, modificar o ni siquiera ver** cada una:

- No es necesario dar acceso completo a todo el contenido del NAS en todos los ordenadores.
- Puedes **montar únicamente ciertas carpetas concretas como unidades de red** según quién use el equipo (por ejemplo: tu PC con acceso a `Proyectos` y `Multimedia`, y el ordenador de otra persona de casa con acceso solo de lectura a `Peliculas` o a su propia carpeta personal).
- Es una buena práctica crear un usuario específico para usar SMB en el día a día y reservar la cuenta de administrador exclusivamente para gestionar el sistema del NAS.

> [!WARNING]
> **Seguridad básica:** Utiliza **SMB únicamente dentro de tu red local** (o encapsulado dentro de una VPN privada como **Tailscale** cuando estés fuera de casa). Nunca abras los puertos de SMB directamente hacia internet en el router.

---

⬅️ [Anterior: Sistemas de archivos y RAID](02-almacenamiento-ext4-raid.md) | ➡️ [Siguiente: Docker y YAML fácil](04-docker-y-yaml-facil.md)

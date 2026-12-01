# 04. Docker y cómo entender un YAML de manera sencilla

Una de las mejores ventajas de tener un NAS moderno como el **UGREEN DXP2800 GT** es que no sirve solo para guardar archivos: puedes ejecutar **contenedores Docker** con servicios propios 24/7.

---

## 1. ¿Qué es Docker sin tecnicismos?

Imagina que quieres montar 4 programas distintos en el NAS. Si los instalas directamente encima del sistema operativo, cada uno pide versiones distintas de librerías, ensucia carpetas del sistema y puede romper al de al lado al actualizar.

**Docker mete cada programa en una caja aislada ("contenedor")** que ya trae todo lo necesario para funcionar.
- Si borras el contenedor, el sistema base del NAS queda intacto.
- Si actualizas una app, sustituyes la "caja" manteniendo tus datos a salvo en una carpeta aparte (**volumen**).

---

## 2. Posibles usos prácticos de Docker en un NAS

| Categoría | Qué puedes montar en tu NAS | Para qué te sirve |
| :--- | :--- | :--- |
| **Fotos y nube personal** | Alternativas autoalojadas a Google Photos / Drive | Guardar fotos del móvil automáticamente sin depender de cuotas mensuales |
| **Multimedia** | Servidor de películas, series o música | Ver tu biblioteca local desde la tele, móvil o tablet |
| **Seguridad y contraseñas** | Gestor de contraseñas propio | Guardar tus claves cifradas bajo tu propio control |
| **Red y utilidades** | Bloqueador de publicidad DNS, paneles de control (*dashboard*), proxies | Quitar rastreadores en red local o centralizar accesos a tus servicios |
| **Productividad / apuntes** | Wikis personales, gestores de documentos PDF/facturas | Tener tus apuntes de la carrera y documentos ordenados y buscables |

---

## 3. Qué es un archivo `YAML` explicado fácil

Para no tener que escribir comandos larguísimos en la terminal cada vez que arrancas un contenedor, usamos **Docker Compose**, que lee un archivo llamado `compose.yaml` (o `docker-compose.yml`).

**YAML** es simplemente un archivo de texto con **listas y pares `clave: valor`**, donde la **jerarquía se marca con espacios al principio de la línea**.

### Las 3 reglas de oro de YAML (para que no te dé error)

1. **Usa SIEMPRE espacios, nunca tabuladores (`Tab`)**: normalmente 2 espacios por nivel.
2. **Después de los dos puntos `:` va un espacio**: `image: nginx:alpine` (bien), `image:nginx:alpine` (error).
3. **Los guiones `- ` indican una lista** de elementos dentro de un bloque.

---

## 4. Anatomía de un `compose.yaml` línea a línea

```yaml
services:                        # 1. Lista de contenedores que queremos levantar
  mi-web:                        # 2. Nombre interno del servicio (lo eliges tú)
    image: nginx:alpine          # 3. Qué programa descargar de Docker Hub
    container_name: mi-web       # 4. Nombre visible del contenedor en Docker / UGOS Pro
    restart: unless-stopped      # 5. Si se reinicia el NAS, vuelve a arrancar solo
    ports:                       # 6. Conexión de red: "PUERTO_NAS:PUERTO_DENTRO_DEL_CONTENEDOR"
      - "8085:80"
    volumes:                     # 7. Carpetas persistentes: "CARPETA_EN_TU_NAS:CARPETA_INTERNA"
      - ./html:/usr/share/nginx/html
    environment:                 # 8. Variables de ajuste (idioma, zona horaria, usuario...)
      - TZ=Europe/Madrid
```

### Cómo leer `ports` y `volumes` sin liarse

En ambos casos la regla visual es siempre: **`IZQUIERDA (tu NAS) : DERECHA (el contenedor)`**.

- **`"8085:80"`**: Dentro del contenedor la web escucha en el puerto `80`, pero tú entras desde tu navegador usando el `8085` del NAS (`http://IP_DEL_NAS:8085`). Así dos apps distintas no chocan por el mismo puerto.
- **`"./html:/usr/share/nginx/html"`**: Lo que guardes en la carpeta `./html` de tu NAS sobrevive aunque borres o actualices el contenedor.

---

⬅️ [Anterior: IP fija y SMB](03-red-ip-fija-y-smb.md) | ➡️ [Siguiente: Tailscale y TSDProxy](05-tailscale-y-tsdproxy.md)

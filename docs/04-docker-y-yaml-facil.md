# 04. Docker, casos de uso, archivos YAML y gestión de puertos

Un NAS moderno como el **UGREEN DXP2800 GT** no sirve únicamente para guardar carpetas en red: al incluir soporte para **Docker**, puedes convertirlo en un pequeño servidor doméstico capaz de alojar todo tipo de aplicaciones funcionando las 24 horas en local.

---

## 1. ¿Qué es Docker y por qué es tan útil?

**Docker** es una herramienta que permite ejecutar aplicaciones dentro de **contenedores**: pequeños entornos aislados que incluyen todo lo necesario para que un programa funcione de manera local en tu NAS, sin tener que instalar dependencias manualmente sobre el sistema operativo.

La mayor ventaja de este enfoque es la **independencia**:

- Cada servicio vive en su propio contenedor, aislado del sistema base de **UGOS Pro** y del resto de aplicaciones.
- Si una aplicación se configura mal, falla tras una prueba o se rompe algún ajuste interno, **no estropea el NAS ni afecta a los demás servicios**. Basta con borrar el contenedor y volver a crearlo desde cero en segundos (manteniendo tus archivos personales intactos si los guardaste en una carpeta/volumen aparte).

---

## 2. Posibles usos de Docker en un NAS (posibilidades casi infinitas)

Al ejecutar contenedores en local puedes montar prácticamente cualquier servicio que imagines y adaptarlo a tus necesidades:

| Uso habitual | Ejemplo conocido | Qué consigues en local |
| :--- | :--- | :--- |
| **Streaming multimedia** | **Jellyfin** | Tu propio "Netflix" privado para ver películas, series o música en la tele, móvil o PC |
| **Gestión de fotos** | **Immich** | Tu propio "Google Fotos" gratuito para guardar copias automáticas de las fotos del móvil |
| **Servidores de videojuegos** | **Minecraft, Terraria, ARK…** | Tus propios servidores dedicados para jugar con amigos sin pagar hosting mensual |
| **Utilidades y productividad** | Gestores de contraseñas, paneles web, bloqueadores DNS… | Control total sobre tus datos, servicios sin suscripciones y aprendizaje práctico |

---

## 3. ¿Qué es un archivo `YAML`? (Explicado por encima)

Para poner en marcha estos contenedores de forma ordenada (mediante **Docker Compose**), se utilizan archivos de configuración en formato **YAML** (normalmente llamados `compose.yaml` o `docker-compose.yml`).

> [!IMPORTANT]
> **YAML no es un lenguaje de programación.** No tiene bucles, condiciones ni lógica de programación; es simplemente un **formato de texto para escribir configuraciones** de forma legible mediante pares `clave: valor` y listas ordenadas con espacios.

Dicho de forma sencilla: es la "ficha de instrucciones" donde le dices a Docker qué aplicación descargar, en qué puerto quieres abrirla y en qué carpeta del NAS debe guardar tus datos.

### ¿De dónde saco el código YAML si estoy empezando?

No hace falta inventar ni memorizar los archivos YAML desde cero:

1. **Documentación oficial de cada aplicación:** Casi todos los proyectos pensados para autoalojamiento (*self-hosting*) publican en su web oficial o en su repositorio de GitHub un bloque `compose.yaml` listo para copiar y pegar. Solo tienes que cambiar tu carpeta local o tu zona horaria.
2. **Apoyo con IA:** En mi caso, mientras aprendía, me apoyaba en **Gemini** para pedirle ejemplos de `compose.yaml` adaptados a mis carpetas, entender qué hacía cada línea o corregir errores de formato antes de lanzarlo en el NAS.

---

## 4. Qué mirar en un `compose.yaml` antes de arrancarlo

Cuando copies un archivo YAML de una web oficial o generado con ayuda de la IA, fíjate principalmente en estos bloques:

```yaml
services:                        # Lista de contenedores que se van a crear
  mi-app:                        # Nombre del servicio dentro de este archivo
    image: nombre/aplicacion     # Imagen oficial que descargará Docker
    container_name: mi-app       # Nombre visible del contenedor en UGOS Pro
    restart: unless-stopped      # Se inicia solo si reinicias el NAS
    ports:                       # "PUERTO_EN_TU_NAS:PUERTO_INTERNO"
      - "8085:80"
    volumes:                     # "CARPETA_EN_TU_NAS:CARPETA_INTERNA"
      - ./datos:/config
    environment:                 # Ajustes básicos (zona horaria, idioma...)
      - TZ=Europe/Madrid
```

### Entender los puertos fácil: la calle y el portal

Para no liarse con los puertos (`ports`), funciona muy bien esta analogía:

- **El enlace / IP del NAS es la calle** (por ejemplo, `http://192.168.1.100`).
- **El puerto es el portal del edificio** (`:8085`, `:8096`, `:2283`…). Todas tus aplicaciones Docker viven en la misma calle (la IP de tu NAS), pero cada una tiene su propio portal para que el tráfico sepa a qué puerta llamar.

En la línea `ports` de un YAML (`"IZQUIERDA:DERECHA"`, por ejemplo `"8085:80"`):

- **A la izquierda (`8085`) va el puerto que tú eliges en el NAS:** es el portal por el que entrarás desde el navegador (`http://IP_DEL_NAS:8085`). Puedes poner el número libre que quieras; si otra aplicación ya usa ese portal, simplemente lo cambias por otro distinto.
- **A la derecha (`80`) va el puerto interno asignado a la aplicación dentro del contenedor:** es el puerto que viene predefinido en la imagen oficial del programa. Ese número de la derecha **no se suele cambiar**, porque es donde el contenedor espera recibir las conexiones internamente.

> [!WARNING]
> **Solo funciona en red local (a menos que abras puertos):**
> Mientras no abras puertos en tu router, estas aplicaciones únicamente serán accesibles dentro de tu propia red doméstica (cuando estás en casa) y **no se comunicarán con el exterior**. Aunque es posible abrir puertos en el router para salir a internet, **hacerlo al azar o sin medidas de seguridad es peligroso**, ya que equivale a dejar abierta la puerta de tu red doméstica frente a posibles ataques externos. En el siguiente módulo verás cómo conectarte desde fuera de casa sin abrir puertos mediante **Tailscale**.

### Reglas mínimas para que no dé error

- **Respeta siempre los espacios al principio de línea** (en YAML no se usan tabuladores `Tab`, normalmente 2 espacios por nivel).
- En **`volumes`** ocurre igual con las carpetas (`"CARPETA_EN_TU_NAS:CARPETA_INTERNA"`): a la izquierda eliges en qué carpeta de tu NAS se guardan tus archivos (`./datos`) y a la derecha va la ruta interna que espera la aplicación (`/config`). Así, si actualizas o recreas el contenedor, tus datos no se pierden.

---

⬅️ [Anterior: IP fija y SMB](03-red-ip-fija-y-smb.md) | ➡️ [Siguiente: Tailscale y TSDProxy](05-tailscale-y-tsdproxy.md)

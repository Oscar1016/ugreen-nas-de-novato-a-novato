# 04. Docker, casos de uso, archivos YAML y gestión de puertos

Mucha gente compra un NAS pensando únicamente en guardar fotos y archivos, pero equipos actuales como el **UGREEN DXP2800 GT** van mucho más allá: gracias a **Docker**, tu NAS puede funcionar también como un pequeño servidor doméstico donde ejecutar aplicaciones útiles las 24 horas del día en tu red local.

---

## 1. ¿Qué es Docker y por qué resulta tan cómodo para empezar?

Para entender **Docker** sin tecnicismos, imagina que quieres instalar diez programas distintos en un mismo ordenador. Si los instalas de forma tradicional uno encima de otro, comparten carpetas del sistema, pueden chocar entre sí y, si uno falla tras una actualización, puede complicarte el resto del equipo.

**Docker** soluciona esto metiendo cada aplicación dentro de un **contenedor**: una especie de caja independiente que ya trae todo lo que ese programa necesita para funcionar de manera local en tu NAS.

La gran ventaja para alguien que está aprendiendo es precisamente esa **independencia**:

- Cada aplicación funciona aislada de **UGOS Pro** y del resto de contenedores.
- **Puedes experimentar sin miedo:** si tocas un ajuste de más, algo deja de funcionar o se rompe una prueba, **borras ese contenedor, lo vuelves a crear de nuevo y listo**, sin afectar a nada más del NAS y conservando tus archivos personales a salvo si los guardaste en una carpeta aparte.

---

## 2. Usos posibles de Docker en un NAS (casi infinitos)

Al poder ejecutar contenedores locales en tu propia casa, las aplicaciones posibles son prácticamente infinitas y suelen sustituir servicios de pago o plataformas externas por alternativas privadas:

| Qué quieres hacer | Ejemplo conocido | Qué consigues en tu NAS |
| :--- | :--- | :--- |
| **Tu propio "Netflix"** | **Jellyfin** | Organiza tus películas, series y música para verlos desde la Smart TV, el móvil o el PC dentro de casa |
| **Tu "Google Fotos" gratuito** | **Immich** | Sube automáticamente las fotos y vídeos del móvil a tu propio almacenamiento sin pagar cuotas ni depender de límites en la nube |
| **Servidores de videojuegos** | **Minecraft, Terraria, ARK…** | Levanta mundos privados para jugar con amigos a tu ritmo sin alquilar servidores externos cada mes |
| **Muchas otras utilidades** | Gestores de contraseñas, apuntes, paneles de control… | Tener tus propias herramientas privadas bajo tu control, funcionando en local |

---

## 3. ¿Qué es un archivo `YAML`? (Explicado por encima)

Para crear y arrancar estos contenedores de forma ordenada en Docker (a través de Docker Compose), verás que casi siempre se utiliza un archivo llamado `compose.yaml` o `docker-compose.yml`.

> [!IMPORTANT]
> **YAML no es un lenguaje de programación.** No hay código complejo, funciones ni lógica matemática: es simplemente un **archivo de texto para configurar opciones**, parecido a rellenar una ficha donde indicas qué programa descargar, en qué carpeta guardar sus datos y qué puerto usar.

### ¿Cómo consigo el YAML si estoy empezando?

No tienes que saber escribir estos archivos desde cero ni memorizar sus parámetros:

1. **En las páginas web oficiales de cada aplicación:** Casi todas las herramientas pensadas para instalar en casa (como Jellyfin, Immich o servidores de juegos) incluyen en su documentación oficial el código YAML listo para copiar y pegar.
2. **Con ayuda de la IA:** En mi caso, cuando quería probar alguna aplicación o adaptar una plantilla a mis carpetas del NAS, **le preguntaba directamente a Gemini** para que me generara o explicara el archivo YAML paso a paso antes de lanzarlo en UGOS Pro.

### Qué pinta tiene un YAML sencillo

Solo tienes que fijarte en cuatro ideas básicas cuando veas uno:

```yaml
services:
  mi-aplicacion:
    image: nombre/aplicacion     # Qué programa va a descargar Docker
    restart: unless-stopped      # Hace que arranque solo si reinicias el NAS
    ports:
      - "8085:80"                # Qué puerto usarás para entrar desde el navegador
    volumes:
      - ./datos:/config          # En qué carpeta de tu NAS se guardan tus archivos
```

*(Un detalle importante al editarlo: en YAML los niveles se ordenan usando **espacios al principio de cada línea**, nunca la tecla de tabulador `Tab`, para que Docker pueda leerlo sin errores).*

---

## 4. Cómo funcionan los puertos: la analogía de la calle y el portal

Al configurar varios servicios en el mismo NAS, es muy normal hacerse un lío con líneas como `- "8085:80"`. Una forma muy fácil de entenderlo para siempre es imaginar una dirección postal:

- **El enlace o IP de tu NAS es la calle** (por ejemplo, `http://192.168.1.100`).
- **El puerto es el portal del edificio** (`:8085`, `:8096`, `:2283`…). Como todas tus aplicaciones Docker viven en la misma "calle" (tu NAS), cada una necesita entrar por un "portal" distinto para no confundirse unas con otras.

Cuando ves `ports` en un YAML (`"IZQUIERDA:DERECHA"`):

- **A la izquierda (`8085`) pones el puerto que tú quieras:** es el "portal" que escribirás en el navegador para abrir esa aplicación (`http://192.168.1.100:8085`). Si otro programa ya está ocupando ese número, simplemente eliges otro distinto que esté libre.
- **A la derecha (`80`) va el puerto que ya trae asignado el programa por dentro:** es la puerta interna con la que viene configurada la aplicación dentro de su contenedor. Ese lado derecho normalmente **no se cambia**.

> [!WARNING]
> **Importante — Solo funciona en tu red local salvo que abras puertos:**
> Si no abres puertos en tu router, todas estas aplicaciones **solo funcionan dentro de tu red local (en casa) y no se comunican con el exterior**. Aunque técnicamente es posible abrir puertos en el router para acceder desde internet, **hacerlo al azar o sin conocimientos es peligroso**, porque equivale a dejar la puerta de tu casa abierta hacia posibles ataques o *hackers*.
>
> En el siguiente apartado verás cómo resolver el acceso desde fuera de casa de forma segura **sin abrir ningún puerto**, usando **Tailscale** y **TSDProxy**.

---

⬅️ [Anterior: IP fija y SMB](03-red-ip-fija-y-smb.md) | ➡️ [Siguiente: Tailscale y TSDProxy](05-tailscale-y-tsdproxy.md)

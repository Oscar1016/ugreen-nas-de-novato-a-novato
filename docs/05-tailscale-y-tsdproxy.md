# 05. Acceso remoto sin abrir puertos: Tailscale y TSDProxy

Hasta este punto todo funciona de maravilla cuando estás sentado en casa conectado al Wi-Fi o por cable a tu router. El problema aparece en cuanto sales por la puerta y quieres entrar a tus archivos o servicios desde otro lugar.

---

## 1. El límite de la red local: por qué fuera de casa pierdes la conexión

Como el NAS se comunica a través de la **red local de tu casa** (por ejemplo, usando la IP `192.168.1.100`), en el momento en que te llevas el portátil a la universidad, al trabajo o de viaje, **ya no estás conectado a esa red**.

Por ese motivo, al escribir la dirección local de tu NAS desde fuera de casa no cargará el escritorio web, no funcionarán tus unidades de red ni podrás abrir Jellyfin o Immich.

Como vimos en el apartado anterior, abrir puertos en el router hacia internet sin saber bien cómo protegerlos supone un riesgo innecesario porque expones tu red doméstica al exterior. Por suerte, hay una forma mucho más sencilla y segura de hacerlo.

---

## 2. La solución: simular una VPN privada con Tailscale en Docker

Para conectarte desde cualquier sitio sin abrir puertos en el router, utilizamos **Tailscale**, que se puede ejecutar fácilmente mediante un **contenedor Docker** en el propio NAS (y con la app oficial de Tailscale instalada en tu portátil o móvil).

Explicado de forma simple, **Tailscale crea una VPN privada exclusivamente entre tus dispositivos**:

- Cuando activas Tailscale en tu portátil lejos de casa, establece un túnel cifrado directo con tu NAS.
- **Simula que sigues conectado a la misma red local de tu casa**, permitiéndote volver a acceder a tu almacenamiento y a tus aplicaciones desde cualquier lugar.
- Todo ello **sin tener que abrir ni un solo puerto en el router**: desde internet tu NAS sigue siendo completamente invisible para cualquier desconocido que no forme parte de tu cuenta privada de Tailscale.

---

## 3. Simplificar los enlaces con otro contenedor: TSDProxy

Al conectar tus dispositivos con Tailscale, tu NAS pasa a tener una **nueva dirección IP privada dentro de la red de Tailscale** (una dirección numérica distinta a la de casa, como `100.x.y.z`).

Funciona perfectamente, pero en el día a día surge una pequeña molestia: **acordarse de esa IP nueva junto con el puerto de cada servicio** (tener que recordar cuál era el `:8096`, cuál el `:2283`, cuál el `:8085`…) resulta incómodo si manejas varias aplicaciones.

Para evitar memorizar números, se añade **un segundo contenedor Docker llamado TSDProxy**:

1. **Vigila tus contenedores:** cuando creas o arrancas una app en Docker, basta con añadirle un par de líneas indicando que quieres exponerla en Tailscale y qué nombre quieres darle.
2. **Convierte IPs y puertos en enlaces fáciles de recordar:** en lugar de escribir números largos y portales, **TSDProxy** genera automáticamente un enlace limpio y seguro con nombre propio para cada servicio, por ejemplo:
   ```text
   https://jellyfin.tu-red-tailscale.ts.net
   https://immich.tu-red-tailscale.ts.net
   ```
3. **Más cómodo y seguro:** entras directamente con un nombre fácil de recordar y con conexión cifrada HTTPS privada dentro de tu propia red Tailscale.

---

## 4. Qué necesitas preparar para usarlo

En la carpeta [`stacks/tsdproxy/`](../stacks/tsdproxy/compose.yaml) tienes una plantilla base lista para empezar con TSDProxy, y en [`stacks/ejemplo-app-nas/`](../stacks/ejemplo-app-nas/compose.yaml) verás cómo se añaden estas etiquetas simples a cualquier aplicación:

```yaml
    labels:
      tsdproxy.enable: "true"
      tsdproxy.name: "mi-app"
```

### Checklist rápido antes de subir nada a GitHub

- [ ] Para que TSDProxy pueda conectar servicios a tu cuenta, necesitarás generar una **clave de autorización (*Auth Key*)** desde el panel web de Tailscale.
- [ ] Guarda esa clave privada únicamente en tu NAS (por ejemplo, dentro de `./config/authkey`).
- [ ] Comprueba que tu archivo `.gitignore` ignora tus claves y configuraciones privadas para no publicar por error ningún acceso a tu red privada en GitHub.

---

⬅️ [Anterior: Docker, YAML y puertos](04-docker-y-yaml-facil.md) | 🏠 [Volver al README principal](../README.md)

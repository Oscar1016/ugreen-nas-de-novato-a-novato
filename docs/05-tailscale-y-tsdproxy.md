# 05. Acceso remoto seguro: Tailscale y TSDProxy

Tener el NAS funcionando en casa está genial, pero tarde o temprano quieres acceder a tus archivos o servicios Docker desde la universidad, el trabajo o de viaje.

---

## 1. El problema de abrir puertos en el router

La forma clásica ("abrir puertos" o *port forwarding* en el router) tiene dos pegas importantes para quien empieza:

1. Expones servicios directamente a internet, donde hay bots escaneando puertos continuamente.
2. Si tu operador de internet usa **CGNAT**, abrir puertos en el router ni siquiera funciona porque compartes IP pública con otros clientes.

---

## 2. ¿Qué resuelve Tailscale?

**Tailscale** crea una **red privada virtual (VPN tipo malla)** cifrada entre tus propios dispositivos (móvil, portátil, NAS), llamada **tailnet**.

- Funciona incluso detrás de **CGNAT** sin tocar la configuración de puertos del router.
- Nadie que no esté autenticado en tu cuenta de Tailscale puede ver ni alcanzar tus servicios.
- Te da nombres legibles (**MagicDNS**), por lo que no tienes que recordar IPs raras.

---

## 3. ¿Y para qué sirve TSDProxy?

Si tienes 5 contenedores en Docker dentro del NAS, entrar por IP y puerto (`http://ugreen-nas:8085`, `:3000`, `:9090`...) acaba siendo incómodo y sin candado HTTPS limpio.

**TSDProxy** (`almeidapaulopt/tsdproxy`) se conecta al socket de Docker del NAS y hace de puente automático con Tailscale:

1. Vigila tus contenedores Docker buscando etiquetas (*labels*) como `tsdproxy.enable: "true"`.
2. Para cada contenedor etiquetado, crea automáticamente su propio nodo dentro de tu red Tailscale.
3. Te permite entrar a cada aplicación con su propio subdominio privado y certificado **HTTPS** automático:
   ```text
   https://nombre-app.tu-tailnet.ts.net
   ```
4. No necesitas añadir un contenedor de Tailscale distinto al lado de cada aplicación: **un solo contenedor de TSDProxy gestiona todos**.

---

## 4. Cómo funciona en un `compose.yaml`

En la carpeta [`stacks/tsdproxy/`](../stacks/tsdproxy/compose.yaml) tienes la configuración base de TSDProxy, y en [`stacks/ejemplo-app-nas/`](../stacks/ejemplo-app-nas/compose.yaml) cómo se añaden estas 3 líneas a cualquier app:

```yaml
    labels:
      tsdproxy.enable: "true"
      tsdproxy.name: "mi-app"
      # Opcional si el contenedor usa un puerto distinto al estándar:
      # tsdproxy.port.1: "443/https:80/http"
```

### Checklist rápido de seguridad

- [ ] Genera una **Auth Key** en el panel de Tailscale (*Settings → Keys*) con la opción **Reusable** si vas a exponer varios servicios.
- [ ] Guarda esa clave en un archivo local apartado (por ejemplo `./config/authkey`) o dentro de tu `tsdproxy.yaml` **excluido en `.gitignore`**.
- [ ] Nunca subas a GitHub archivos reales con `tskey-auth-...`.

---

⬅️ [Anterior: Docker y YAML fácil](04-docker-y-yaml-facil.md) | 🏠 [Volver al README principal](../README.md)

# 05. Acceso remoto sin abrir puertos: Tailscale y TSDProxy

Tener el NAS funcionando dentro de casa resuelve el almacenamiento y los servicios en red local, pero surge una limitación evidente en cuanto sales por la puerta.

---

## 1. El problema: fuera de casa ya no estás en tu red local

Como tu NAS se comunica a través de la red local doméstica (por ejemplo, usando `192.168.1.100`), **si te llevas el portátil lejos de casa** (a la universidad, al trabajo o de viaje), ya no formas parte de esa red. Como resultado, no podrás acceder ni a tus carpetas compartidas en red ni a los servicios que tengas corriendo en Docker.

La alternativa tradicional consiste en abrir puertos directamente en el router hacia internet, pero **exponer puertos sin control o al azar supone un riesgo de seguridad serio** (dejas puntos de entrada visibles para escaneos automáticos y posibles atacantes), además de fallar si tu operadora utiliza **CGNAT**.

---

## 2. La solución: simular una VPN privada con Tailscale en Docker

Para conectarte desde cualquier lugar manteniendo tu red cerrada al exterior, la solución es desplegar **Tailscale** (por ejemplo, mediante su **contenedor Docker** en el NAS o como cliente en UGOS Pro).

**Tailscale** crea una red privada virtual (**VPN**) cifrada exclusivamente entre tus dispositivos autorizados (tu NAS, tu móvil, tu portátil…):

- **Simula que sigues conectado a la misma red local de casa**, incluso estando a cientos de kilómetros.
- Te permite seguir utilizando el escritorio del NAS, tus carpetas de red y tus aplicaciones Docker **sin tener que abrir ni un solo puerto en el router**.
- Ningún usuario externo que no esté autenticado en tu red privada de Tailscale puede ver ni alcanzar tu equipo.

---

## 3. Simplificar las direcciones: por qué añadir un contenedor con TSDProxy

Al conectar tus dispositivos a Tailscale, el NAS recibe una nueva **IP privada de Tailscale** (del estilo `100.x.y.z`). Sin embargo, en la práctica **recordar IPs numéricas largas junto con el número de puerto de cada contenedor** resulta incómodo en el día a día (por ejemplo, tener que memorizar qué servicio estaba en `:8096`, `:2283` o `:8085`).

Para resolver esto, se utiliza **un segundo contenedor con TSDProxy** (`almeidapaulopt/tsdproxy`):

1. **Vigila tus otros contenedores Docker** leyendo las etiquetas (`labels`) que añades en cada `compose.yaml`.
2. **Simplifica cada enlace:** en lugar de memorizar IPs y puertos, asigna a cada aplicación un nombre claro y fácil de recordar dentro de tu red Tailscale, con certificado **HTTPS** automático:
   ```text
   https://jellyfin.tu-tailnet.ts.net
   https://immich.tu-tailnet.ts.net
   ```
3. **Centralizado en un único proxy:** un solo contenedor de TSDProxy gestiona los accesos de todos los demás servicios que marques con sus etiquetas.

---

## 4. Cómo se activa en cualquier `compose.yaml`

En la carpeta [`stacks/tsdproxy/`](../stacks/tsdproxy/compose.yaml) tienes la plantilla base de TSDProxy, y en [`stacks/ejemplo-app-nas/`](../stacks/ejemplo-app-nas/compose.yaml) cómo se añaden estas líneas al servicio que quieras exponer con nombre propio:

```yaml
    labels:
      tsdproxy.enable: "true"
      tsdproxy.name: "mi-app"
      # Opcional si el contenedor usa un puerto distinto al estándar:
      # tsdproxy.port.1: "443/https:80/http"
```

### Checklist rápido de seguridad

- [ ] Genera una **Auth Key** en el panel de Tailscale (*Settings → Keys*) con la opción **Reusable** si vas a publicar varios servicios.
- [ ] Guarda esa clave en un archivo local apartado (por ejemplo `./config/authkey`) o dentro de tu `tsdproxy.yaml` **excluido en `.gitignore`**.
- [ ] Nunca subas a GitHub archivos reales con `tskey-auth-...`.

---

⬅️ [Anterior: Docker y YAML fácil](04-docker-y-yaml-facil.md) | 🏠 [Volver al README principal](../README.md)

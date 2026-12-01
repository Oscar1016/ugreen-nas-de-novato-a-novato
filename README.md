# Ugreen NAS: de novato a novato (DXP2800 GT + Docker + Tailscale)

![Hardware](https://img.shields.io/badge/NAS-UGREEN%20DXP2800%20GT-1f6feb?style=for-the-badge)
![OS](https://img.shields.io/badge/OS-UGOS%20Pro-2ea44f?style=for-the-badge)
![RAM](https://img.shields.io/badge/RAM-24GB%20DDR4%20SODIMM-informational?style=for-the-badge)
![Containers](https://img.shields.io/badge/Docker-Compose%20%2F%20YAML-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![VPN](https://img.shields.io/badge/Remote-Tailscale%20%2B%20TSDProxy-4B32C3?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

> Guía práctica de homelab y almacenamiento en red escrita **de novato a novato**, documentando paso a paso cómo entender, configurar y exponer de forma segura un **NAS UGREEN DXP2800 GT (UGOS Pro)** sin abrir puertos en el router.

Soy estudiante de **Ingeniería de Computadores** y este repositorio reúne los conceptos, decisiones prácticas y plantillas YAML que fui aprendiendo al montar mi primer NAS desde cero, explicados de forma directa y comprensible.

---

## Mi equipo base y ampliación de hardware

- **Equipo:** **UGREEN NASync DXP2800 GT** con sistema operativo **UGOS Pro**.
- **Memoria RAM:** De fábrica el NAS incluía **8 GB de RAM SODIMM DDR4**. Como disponía de un módulo adicional de **16 GB SODIMM DDR4**, aproveché la segunda ranura para ampliarlo hasta **24 GB de RAM**, ganando margen de sobra para ejecutar contenedores Docker exigentes con total fluidez.

---

## Arquitectura general del NAS

```mermaid
flowchart LR
    subgraph Casa["🏠 Red Local (LAN)"]
        PC["💻 PC Windows / Linux"]
    end

    subgraph Fuera["🌍 Fuera de casa"]
        Movil["📱 Móvil / Portátil"]
    end

    subgraph Tailnet["🔒 Red privada Tailscale"]
        TS["Tailscale + MagicDNS"]
    end

    subgraph NAS["🖥️ UGREEN DXP2800 GT (UGOS Pro) - IP Fija"]
        SMB["📂 Carpetas SMB"]
        TSD["🔀 TSDProxy (Docker Socket)"]
        App1["🐳 Jellyfin / Immich / Juegos"]
        App2["🐳 Otros Contenedores"]
        Disco["💾 Discos CMR + ext4 / Btrfs + RAID"]
    end

    PC -- "SMB (Unidad de red local)" --> SMB
    Movil -- "VPN cifrada" --> TS
    TS -- "HTTPS con nombres simples (sin abrir puertos)" --> TSD
    TSD -- "Labels tsdproxy.enable=true" --> App1
    TSD -- "Labels tsdproxy.enable=true" --> App2
    SMB --> Disco
    App1 --> Disco
    App2 --> Disco
```

---

## Estructura y contenido de la guía

Cada documento de la carpeta [`docs/`](docs/) desarrolla un bloque concreto del montaje, explicado desde cero:

### [01. Elección de discos HDD: CMR vs SMR y ahorro con *shucking*](docs/01-hardware-cmr-vs-smr.md)
Introducción para elegir correctamente los discos duros antes de comprarlos y evitar problemas de rendimiento o fiabilidad en un NAS.
- **Qué diferencia hay entre SMR y CMR:** por qué los discos SMR están orientados a PCs domésticos y por qué los CMR rinden mejor bajo escritura constante en un NAS.
- **Ejemplos prácticos sin tecnicismos:** gamas recomendadas para NAS frente a discos de escritorio.
- **Experiencia con *shucking* (WD My Book):** cómo ahorrar comprando un disco externo, la comprobación previa obligatoria con **CrystalDiskInfo** y la advertencia sobre la **pérdida de garantía**.

### [02. Formatos de disco (`ext4` vs `Btrfs`) y configuraciones RAID](docs/02-almacenamiento-ext4-raid.md)
Explica cómo formatear y organizar físicamente el almacenamiento dentro de **UGOS Pro** según tus prioridades.
- **`ext4` vs `Btrfs`:** rendimiento bruto frente a protección con *snapshots* y detección de corrupción, y por qué debes elegirlo bien antes de guardar datos.
- **Modos de almacenamiento y RAID:** explicación de **Basic**, **RAID 0**, **RAID 1**, **RAID 5** y **RAID 10**, comparando cuándo compensa cada uno.
- **Advertencia fundamental:** por qué **un RAID no es una copia de seguridad** si borras un archivo accidentalmente.

### [03. Red local: IP fija por DHCP estático, protocolo SMB y permisos](docs/03-red-ip-fija-y-smb.md)
Cubre la configuración básica de red en casa para localizar siempre el NAS y conectar sus carpetas al ordenador.
- **IP fija desde el router (DHCP estático):** cómo evitar que la IP cambie y entrar siempre directo al escritorio web del NAS.
- **Protocolo SMB:** cómo añadir carpetas del NAS como si fueran un disco duro más (unidad de red en Windows y uso en Linux).
- **Usuarios y permisos por carpeta:** cómo limitar qué puede ver o editar cada usuario sin compartir todo el NAS.

### [04. Docker, casos de uso, archivos YAML y gestión de puertos](docs/04-docker-y-yaml-facil.md)
Introduce el despliegue de aplicaciones dentro del NAS mediante contenedores independientes, sin necesidad de programar.
- **Qué es Docker y aislamiento:** por qué cada app se ejecuta de forma independiente y puedes borrarla y recrearla si algo falla.
- **Usos prácticos reales:** ejemplos como **Jellyfin** (streaming propio), **Immich** (alternativa a Google Fotos) o servidores de videojuegos (**Minecraft**, **Terraria**, **ARK**).
- **Qué es un YAML (sin ser programación) y puertos:** cómo obtener plantillas oficiales o con **Gemini**, la analogía de **"la calle y el portal"** para los puertos (`IZQUIERDA:DERECHA`), y por qué sin abrir puertos solo funciona en local.

### [05. Acceso remoto sin abrir puertos: Tailscale y TSDProxy](docs/05-tailscale-y-tsdproxy.md)
Explica cómo seguir usando el NAS y tus servicios cuando te llevas el portátil fuera de casa, manteniendo la red segura.
- **El problema al salir de casa y el riesgo de abrir puertos:** por qué no debes abrir puertos al azar hacia internet.
- **VPN privada con Tailscale en Docker:** cómo simular que sigues dentro de la red local de tu casa desde cualquier lugar.
- **Enlaces fáciles con TSDProxy:** cómo añadir un segundo contenedor proxy para sustituir IPs y puertos difíciles de recordar por direcciones web simples con HTTPS.

---

## Decisiones técnicas resumidas

| Decisión | Opción elegida | Por qué en este proyecto |
| :--- | :--- | :--- |
| **Memoria RAM** | **8 GB + 16 GB DDR4 SODIMM (24 GB)** | Aprovechamiento de módulo extra para ejecutar varios contenedores Docker con holgura |
| **Tecnología de discos** | **CMR** *(vía shucking WD My Book)* | Estabilidad en escrituras continuas frente a SMR y ahorro importante frente a discos internos |
| **Sistema de archivos** | **`ext4` / `Btrfs`** | `ext4` para máximo rendimiento bruto en apps; `Btrfs` para datos con *snapshots* |
| **Direccionamiento local** | **DHCP estático en el router** | Mantiene fija la IP del NAS para entrar directo al panel web y mantener unidades de red |
| **Compartición de archivos** | **SMB con usuarios por carpeta** | Montaje como unidad de red en Windows/Linux aislando permisos por usuario |
| **Despliegue de servicios** | **Docker + `compose.yaml`** | Aplicaciones independientes fáciles de reconstruir si algo falla |
| **Acceso remoto** | **Tailscale + TSDProxy** | Simula estar en red local sin abrir puertos y genera enlaces simples en lugar de IPs |

---

## Plantillas listas para usar (`stacks/`)

En la carpeta [`stacks/`](stacks/) tienes ejemplos de `compose.yaml` comentados línea a línea:

- [`stacks/tsdproxy/`](stacks/tsdproxy/compose.yaml): Contenedor base de **TSDProxy** junto con archivo de configuración de ejemplo sin credenciales expuestas.
- [`stacks/ejemplo-app-nas/`](stacks/ejemplo-app-nas/compose.yaml): Plantilla genérica para añadir cualquier servicio Docker y exponerlo automáticamente en Tailscale mediante *labels*.

> [!WARNING]
> Nunca subas a GitHub tu **Auth Key** real de Tailscale ni archivos `.env` con contraseñas. El archivo [`.gitignore`](.gitignore) de este repositorio ya bloquea `authkey`, `config/tsdproxy.yaml` y `.env` por seguridad.

---

## Licencia

Este proyecto se distribuye bajo la licencia [MIT](LICENSE). Puedes copiar, adaptar y mejorar estas guías y plantillas para tu propio homelab.

# Ugreen NAS: de novato a novato (DXP2800 GT + Docker + Tailscale)

![Hardware](https://img.shields.io/badge/NAS-UGREEN%20DXP2800%20GT-1f6feb?style=for-the-badge)
![OS](https://img.shields.io/badge/OS-UGOS%20Pro-2ea44f?style=for-the-badge)
![RAM](https://img.shields.io/badge/RAM-24GB%20DDR4%20SODIMM-informational?style=for-the-badge)
![Containers](https://img.shields.io/badge/Docker-Compose%20%2F%20YAML-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![VPN](https://img.shields.io/badge/Remote-Tailscale%20%2B%20TSDProxy-4B32C3?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

> Guía introductoria de almacenamiento en red y servicios domésticos escrita **de novato a novato**: cómo entender desde cero, montar y usar un **NAS UGREEN DXP2800 GT (UGOS Pro)** sin conocimientos avanzados previos y sin abrir puertos en el router.

---

## ¿Qué es este repositorio y para quién está pensado?

Un **NAS (*Network Attached Storage*)** es, en esencia, un ordenador de bajo consumo conectado al router de tu casa pensado para almacenar tus archivos y ejecutar pequeñas aplicaciones de forma privada, sin depender de nubes de pago ni suscripciones mensuales.

Soy estudiante de **Ingeniería de Computadores** y, al montar mi primer NAS, me di cuenta de que la mayoría de guías en internet dan demasiadas cosas por sabidas. Este repositorio reúne de forma ordenada y sencilla los conceptos esenciales que aprendí desde cero: desde elegir los discos adecuados hasta conectarte de forma segura desde fuera de casa.

> [!NOTE]
> El objetivo de estas guías es servir como **introducción clara para principiantes**, evitando tecnicismos innecesarios y centrándose en entender *qué hace cada pieza* y *por qué se configura así*.

---

## Mi equipo base y ampliación de hardware

- **Equipo:** **UGREEN NASync DXP2800 GT** con el sistema operativo **UGOS Pro**.
- **Ampliación de memoria RAM:** De fábrica el NAS venía equipado con **8 GB de RAM SODIMM DDR4**. Como disponía de un módulo adicional de **16 GB SODIMM DDR4** sin usar, aproveché la segunda ranura disponible para ampliarlo hasta **24 GB de RAM**. Aunque para compartir archivos básicos 8 GB son suficientes, contar con 24 GB aporta muchísima holgura cuando empiezas a ejecutar varios servicios en Docker a la vez (gestor de fotos, streaming multimedia o servidores de videojuegos).

---

## Arquitectura general del NAS

```mermaid
flowchart LR
    subgraph Casa["🏠 Dentro de casa (Red local)"]
        PC["💻 Ordenador Windows / Linux"]
    end

    subgraph Fuera["🌍 Fuera de casa (Universidad, viaje...)"]
        Movil["📱 Portátil / Móvil"]
    end

    subgraph VPN["🔒 Túnel privado (Tailscale)"]
        TS["Red privada Tailscale"]
    end

    subgraph NAS["🖥️ UGREEN DXP2800 GT (IP fija)"]
        SMB["📂 Carpetas en red (SMB)"]
        TSD["🔀 TSDProxy (Enlaces simples)"]
        Apps["🐳 Apps Docker (Jellyfin, Immich, Juegos...)"]
        Disco["💾 Discos CMR + ext4 / Btrfs + RAID"]
    end

    PC -- "Como un disco duro más" --> SMB
    Movil -- "Simula estar en casa" --> TS
    TS -- "Sin abrir puertos en el router" --> TSD
    TSD --> Apps
    SMB --> Disco
    Apps --> Disco
```

---

## Estructura y contenido de la guía

Cada documento de la carpeta [`docs/`](docs/) funciona como un capítulo introductorio independiente:

### [01. Elección de discos HDD: CMR vs SMR y ahorro con *shucking*](docs/01-hardware-cmr-vs-smr.md)
Antes de comprar discos duros conviene saber que no todos sirven igual para un NAS, aunque tengan la misma capacidad.
- **Diferencia entre SMR y CMR:** por qué los discos SMR están pensados para ordenadores domésticos y por qué los CMR soportan mejor el trabajo continuo de un NAS.
- **Ejemplos sencillos:** gamas pensadas para PC frente a gamas orientadas a NAS.
- **Experiencia con *shucking* (WD My Book):** cómo ahorrar comprando un disco externo, la importancia de probarlo antes con **CrystalDiskInfo** y la advertencia sobre la **pérdida de garantía**.

### [02. Formatos de disco (`ext4` vs `Btrfs`) y configuraciones RAID](docs/02-almacenamiento-ext4-raid.md)
Una vez instalados los discos, **UGOS Pro** te pedirá elegir cómo formatearlos y cómo organizarlos entre sí.
- **`ext4` vs `Btrfs`:** rendimiento bruto para aplicaciones frente a funciones extra de protección para tus archivos personales.
- **Modos de almacenamiento y RAID:** explicación sencilla de **Basic**, **RAID 0**, **RAID 1**, **RAID 5** y **RAID 10**, con sus ventajas y desventajas.
- **Regla fundamental:** por qué un **RAID no sustituye a una copia de seguridad**.

### [03. Red local: IP fija por DHCP estático, protocolo SMB y permisos](docs/03-red-ip-fija-y-smb.md)
Configuración básica en tu red doméstica para encontrar siempre el NAS a la primera y trabajar con sus carpetas cómodamente.
- **IP fija desde el router (DHCP estático):** cómo evitar que la dirección del NAS cambie sola y poder abrir siempre su escritorio web sin ir buscándola.
- **Protocolo SMB:** cómo conectar carpetas del NAS en Windows como una unidad de red más y también cómo acceder desde Linux.
- **Usuarios y permisos por carpeta:** cómo decidir qué carpetas puede ver o editar cada persona sin exponer todo el almacenamiento.

### [04. Docker, casos de uso, archivos YAML y gestión de puertos](docs/04-docker-y-yaml-facil.md)
Cómo sacarle partido al NAS más allá de guardar archivos ejecutando tus propias aplicaciones locales.
- **Qué es Docker:** contenedores independientes fáciles de probar, borrar y recrear si algo falla.
- **Ejemplos de uso real:** montar tu propio *Netflix* (**Jellyfin**), tu propio *Google Fotos* (**Immich**) o servidores de juegos (**Minecraft**, **Terraria**, **ARK**).
- **Qué es un YAML y cómo funcionan los puertos:** introducción sencilla sin tecnicismos, dónde conseguir plantillas (webs oficiales o **Gemini**), la analogía de **"la calle y el portal"** y el aviso sobre red local frente a abrir puertos.

### [05. Acceso remoto sin abrir puertos: Tailscale y TSDProxy](docs/05-tailscale-y-tsdproxy.md)
Cómo seguir accediendo a tu almacenamiento y a tus aplicaciones cuando te llevas el portátil fuera de casa, sin comprometer la seguridad de tu red.
- **El límite de la red local:** por qué fuera de casa pierdes la conexión al NAS y por qué abrir puertos al azar en el router es arriesgado.
- **VPN privada con Tailscale:** cómo usar un contenedor Docker para simular que sigues conectado a la red de tu casa.
- **Enlaces fáciles con TSDProxy:** cómo añadir otro contenedor para olvidarte de IPs y puertos difíciles de recordar.

---

## Decisiones técnicas resumidas

| Decisión | Opción elegida | Por qué en este proyecto |
| :--- | :--- | :--- |
| **Memoria RAM** | **8 GB + 16 GB DDR4 SODIMM (24 GB)** | Aprovechamiento de un módulo extra para mover varios contenedores Docker con fluidez |
| **Tecnología de discos** | **CMR** *(vía shucking WD My Book)* | Mayor estabilidad ante escritura continua frente a SMR y ahorro económico importante |
| **Sistema de archivos** | **`ext4` / `Btrfs`** | `ext4` para apps y rendimiento bruto; `Btrfs` para almacenamiento con *snapshots* |
| **Direccionamiento local** | **DHCP estático en el router** | Mantiene fija la IP del NAS para entrar directo al panel web y no romper unidades de red |
| **Compartición de archivos** | **SMB con usuarios por carpeta** | Acceso como disco duro en red en Windows y Linux con permisos separados por usuario |
| **Despliegue de servicios** | **Docker + `compose.yaml`** | Aplicaciones independientes fáciles de reinstalar sin afectar al sistema del NAS |
| **Acceso remoto** | **Tailscale + TSDProxy** | Simula estar en casa sin abrir puertos y sustituye IPs largas por enlaces fáciles |

---

## Plantillas de ejemplo (`stacks/`)

En la carpeta [`stacks/`](stacks/) encontrarás ejemplos de archivos `compose.yaml` comentados para empezar a practicar:

- [`stacks/tsdproxy/`](stacks/tsdproxy/compose.yaml): Plantilla base del contenedor **TSDProxy** con archivo de configuración de ejemplo sin credenciales reales.
- [`stacks/ejemplo-app-nas/`](stacks/ejemplo-app-nas/compose.yaml): Ejemplo sencillo para añadir una aplicación y asignarle un enlace fácil dentro de Tailscale.

> [!WARNING]
> Nunca subas a GitHub tus claves privadas reales de Tailscale ni archivos con contraseñas. El archivo [`.gitignore`](.gitignore) de este repositorio está configurado para ignorarlos por seguridad.

---

## Licencia

Este proyecto se distribuye bajo la licencia [MIT](LICENSE). Puedes consultarlo, adaptarlo y usarlo libremente para montar tu propio NAS.

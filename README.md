# Ugreen NAS: de novato a novato (DXP2800 GT + Docker + Tailscale)

![Hardware](https://img.shields.io/badge/NAS-UGREEN%20DXP2800%20GT-1f6feb?style=for-the-badge)
![OS](https://img.shields.io/badge/OS-UGOS%20Pro-2ea44f?style=for-the-badge)
![Containers](https://img.shields.io/badge/Docker-Compose%20%2F%20YAML-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![VPN](https://img.shields.io/badge/Remote-Tailscale%20%2B%20TSDProxy-4B32C3?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

> Guía práctica de homelab y almacenamiento en red escrita **desde cero para principiantes**, documentando todo lo necesario para montar y entender un **NAS UGREEN DXP2800 GT (UGOS Pro)** sin abrir puertos en el router.

Soy estudiante de **Ingeniería de Computadores** y este repositorio recoge los apuntes, decisiones técnicas y plantillas YAML que fui aprendiendo al montar mi primer NAS desde cero, explicados en lenguaje claro y sin dar nada por supuesto.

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
        App1["🐳 Contenedor App 1"]
        App2["🐳 Contenedor App 2"]
        Disco["💾 Discos CMR + ext4 / RAID"]
    end

    PC -- "SMB (Red local)" --> SMB
    Movil -- "VPN cifrada" --> TS
    TS -- "HTTPS automático sin abrir puertos" --> TSD
    TSD -- "Labels tsdproxy.enable=true" --> App1
    TSD -- "Labels tsdproxy.enable=true" --> App2
    SMB --> Disco
    App1 --> Disco
    App2 --> Disco
```

---

## Índice de la guía

| # | Módulo | Qué aprenderás | Enlace |
| :---: | :--- | :--- | :--- |
| 01 | **Discos duros: CMR vs SMR** | Por qué elegir tecnología CMR para evitar cuellos de botella y fallos en un NAS | [Leer guía](docs/01-hardware-cmr-vs-smr.md) |
| 02 | **Sistema y discos: UGOS Pro, ext4 y RAID** | Formato `ext4`, tipos de RAID básicos y por qué RAID **no** es copia de seguridad | [Leer guía](docs/02-almacenamiento-ext4-raid.md) |
| 03 | **Red local y carpetas compartidas (IP fija + SMB)** | Fijar la IP del NAS y conectar tus carpetas como un disco más en tu ordenador | [Leer guía](docs/03-red-ip-fija-y-smb.md) |
| 04 | **Docker y YAML explicado fácil** | Qué es Docker, ideas de uso real en un NAS y cómo leer un `compose.yaml` paso a paso | [Leer guía](docs/04-docker-y-yaml-facil.md) |
| 05 | **Acceso remoto con Tailscale y TSDProxy** | Entrar a cada servicio Docker por HTTPS privado desde fuera sin tocar el router | [Leer guía](docs/05-tailscale-y-tsdproxy.md) |

---

## Decisiones técnicas resumidas

| Decisión | Opción elegida | Por qué en este proyecto |
| :--- | :--- | :--- |
| **Tecnología de discos** | **CMR** | Escritura estable en cargas continuas y reconstrucciones de RAID (frente a SMR) |
| **Sistema de archivos** | **ext4** | Estable, muy probado en Linux, ligero y fácil de diagnosticar para empezar |
| **Direccionamiento local** | **IP estática (fija)** | Evita que cambie la IP del NAS al reiniciar el router y rompa accesos SMB o favoritos |
| **Compartición de archivos** | **SMB** | Estándar nativo compatible sin complicaciones con Windows, macOS y Linux |
| **Despliegue de servicios** | **Docker + YAML** | Aísla cada aplicación, evita ensuciar el sistema base y hace reproducible la configuración |
| **Acceso remoto** | **Tailscale + TSDProxy** | Evita exponer puertos en el router y asigna subdominio HTTPS privado a cada contenedor |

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

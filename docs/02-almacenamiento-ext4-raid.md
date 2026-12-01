# 02. Sistema y almacenamiento en UGOS Pro: `ext4` y `RAID`

En un **UGREEN DXP2800 GT** con **UGOS Pro**, una vez instalados los discos toca decidir cómo organizarlos (**RAID / modo de almacenamiento**) y qué **sistema de archivos** usar (`ext4`).

---

## 1. ¿Qué es `ext4`?

Un **sistema de archivos** es la forma en que el sistema operativo organiza, guarda y localiza los archivos dentro de un disco (igual que Windows usa `NTFS` o los pendrives suelen venir en `exFAT`/`FAT32`).

- **`ext4`** es el estándar clásico y más veterano de Linux.
- **Ventajas para empezar:**
  - Muy estable, maduro y ligero en consumo de CPU/RAM.
  - Rendimiento sólido y consistente.
  - Compatible con casi cualquier herramienta de recuperación Linux si algún día necesitas sacar el disco y leerlo en otro PC.

---

## 2. Modos de almacenamiento y RAID en 2 bahías

En un NAS de 2 bahías principales (como el DXP2800 GT), las opciones habituales son:

| Modo | Discos mínimos | Capacidad aprovechable | Tolerancia a fallos | Cuándo usarlo |
| :--- | :---: | :--- | :--- | :--- |
| **Basic (Básico)** | 1 | 100% de cada disco por separado | Ninguna (si muere el disco, pierdes lo suyo) | Datos no críticos o si tienes backups externos |
| **JBOD** | 2 | Suma de ambos discos como un solo volumen | Ninguna | Solo cuando quieres sumar espacio sin importar el riesgo |
| **RAID 0** | 2 | Suma de ambos discos | Ninguna (si falla 1 disco, se pierde **todo**) | Máxima velocidad para archivos temporales |
| **RAID 1 (Espejo)** | 2 | La del disco más pequeño (50% en discos iguales) | Soporta que falle **1 disco** sin parar el NAS | Lo habitual para datos importantes que no quieres que se detengan |

---

## 3. La regla de oro: **RAID no es una copia de seguridad**

Este es el error más común al empezar con un NAS:

- **Qué SÍ hace un RAID 1:** Si se rompe físicamente uno de los dos discos, el NAS sigue funcionando con el otro disco mientras compras un reemplazo. Te da **disponibilidad**.
- **Qué NO hace un RAID 1:**
  - Si borras una carpeta por error, se borra **en los dos discos a la vez**.
  - Si entra un virus/ransomware desde un PC conectado, cifra **los dos discos a la vez**.
  - Si se quema la fuente o cae un rayo sobre el NAS, ambos discos están dentro de la misma caja.

> [!IMPORTANT]
> Para tus archivos irremplazables (fotos, documentos personales, proyectos), mantén siempre al menos una copia fuera del NAS (por ejemplo, un disco duro USB guardado aparte o una copia cifrada en otro sitio).

---

⬅️ [Anterior: CMR vs SMR](01-hardware-cmr-vs-smr.md) | ➡️ [Siguiente: IP fija y SMB](03-red-ip-fija-y-smb.md)

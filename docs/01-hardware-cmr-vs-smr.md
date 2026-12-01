# 01. Discos duros para NAS: CMR vs SMR (y cómo ahorrar con *shucking*)

Al montar un NAS desde cero, es muy común fijarse únicamente en la capacidad del disco duro (4 TB, 8 TB, 12 TB…). Sin embargo, más allá del tamaño, los fabricantes diseñan distintas gamas de discos mecánicos (**HDD**) que se diferencian por la tecnología con la que graban los datos: **SMR** y **CMR**.

Elegir bien entre ambas marca la diferencia en el rendimiento y la fiabilidad de tu NAS a largo plazo.

---

## 1. ¿Qué diferencia hay entre SMR y CMR?

| Característica | SMR (*Shingled Magnetic Recording*) | CMR (*Conventional Magnetic Recording*) |
| :--- | :--- | :--- |
| **Orientación principal** | Ordenadores domésticos y almacenamiento ocasional | Servidores, NAS y trabajo continuo |
| **Escritura constante** | Pierde velocidad cuando se escriben muchos datos seguidos | Mantiene un rendimiento estable y predecible |
| **Adecuado para NAS / RAID** | ❌ No recomendable | ✅ Sí, es la opción recomendada |

### Explicado de forma sencilla

- **Discos SMR:** Están pensados principalmente para **PCs domésticos y almacenamiento de uso cotidiano** (guardar documentos, fotos o copias puntuales que luego casi solo vas a consultar). Para abaratar costes y meter más gigas, las pistas de datos se graban ligeramente solapadas, lo que penaliza mucho cuando hay que reescribir o mover datos de forma intensiva.
- **Discos CMR:** Están **optimizados para soportar lecturas y escrituras constantes**. Graban cada pista de forma independiente, sin solaparse. En un NAS —donde puede haber contenedores Docker escribiendo a menudo, copias automáticas o un RAID trabajando— un disco CMR sufre menos estrés mecánico, mantiene la velocidad estable y tiende a **durar más y dar menos problemas**.

---

## 2. Ejemplos prácticos de discos (sin entrar en tecnicismos)

Para orientarte rápido en tiendas sin perderte entre hojas técnicas:

- **Gamas habituales para PC de casa (cuidado con el SMR):**
  - *Seagate BarraCuda* o *WD Blue* (en muchas de sus capacidades domésticas utilizan SMR). Funcionan bien dentro de un ordenador de escritorio normal, pero no son lo ideal para un NAS 24/7.
- **Gamas pensadas para NAS (CMR):**
  - **WD Red Plus** *(ojo: fíjate en el apellido "Plus"; los "WD Red" a secas en capacidades pequeñas llegaron a llevar SMR)*.
  - **Seagate IronWolf**.
  - **Toshiba N300**.

---

## 3. Mi experiencia: ahorrar haciendo *shucking* con un WD My Book

El ***shucking*** consiste en comprar un disco duro externo de sobremesa (de los que van conectados por USB y enchufados a la corriente), abrir su carcasa de plástico con cuidado y **extraer el disco SATA de 3,5" que lleva dentro** para instalarlo directamente en las bahías del NAS.

En mi caso, debido a la fuerte subida de precios de los discos duros internos orientados a NAS, decidí comprar un **WD My Book** y hacer *shucking* para aprovechar el disco de su interior. Con esta alternativa logré **ahorrarme varios cientos de euros** respecto al precio que tenía el disco interno equivalente en ese momento.

### Precauciones antes de abrir la carcasa

1. **Pruébalo primero sin abrirlo:** Antes de hacer *shucking*, conecta el disco por USB al ordenador y comprueba con **CrystalDiskInfo** que su estado de salud es correcto y que funciona perfectamente (sin sectores reasignados ni errores). Así, si viene defectuoso de fábrica o dañado por el transporte, puedes devolverlo o tramitar cambio sin problema.
2. **Comprueba la capacidad:** En los modelos externos de gran capacidad de WD (por ejemplo, de 8 TB o más) suelen montarse discos CMR en su interior.

> [!WARNING]
> **Pérdida de garantía:** Al hacer *shucking* y abrir la carcasa externa del disco **pierdes automáticamente la garantía oficial del fabricante**. Asegúrate de haber probado bien el disco con **CrystalDiskInfo** antes de desmontarlo.

---

⬅️ [Volver al índice principal](../README.md) | ➡️ [Siguiente: Almacenamiento, ext4 y RAID](02-almacenamiento-ext4-raid.md)

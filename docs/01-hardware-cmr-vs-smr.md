# 01. Discos duros para NAS: CMR vs SMR

Al comprar discos duros mecánicos (HDD) para un NAS, la capacidad no es lo único que importa. El detalle que más suele pillar por sorpresa a quien empieza es el método de grabación magnética del disco: **CMR** frente a **SMR**.

---

## ¿Qué diferencia hay?

| Característica | CMR (*Conventional Magnetic Recording*) | SMR (*Shingled Magnetic Recording*) |
| :--- | :--- | :--- |
| **Cómo escribe datos** | Pistas separadas, cada una independiente | Pistas parcialmente solapadas (como tejas en un tejado) |
| **Velocidad en escrituras continuas** | Estable y predecible | Empieza rápido (caché) y luego cae drásticamente |
| **Comportamiento en RAID** | Recomendado para NAS y reconstrucciones | Problemático: las reconstrucciones pueden tardar muchísimo o dar errores |
| **Uso ideal** | NAS, servidores 24/7, RAID | Copias frías puntuales o archivo de poco cambio |

---

## La analogía sencilla

- En un disco **CMR**, si quieres modificar una línea escrita en una hoja, la borras y escribes encima sin molestar a las líneas vecinas.
- En un disco **SMR**, como las pistas se solapan unas sobre otras para meter más capacidad al mismo precio, modificar un trozo obliga al disco a **leer y reescribir varias pistas adyacentes** en segundo plano.

En un uso normal puntual apenas lo notas gracias a la caché del disco, pero en un **NAS** (donde copias gigas seguidos o reconstruyes un RAID) el disco se satura y la velocidad se desploma.

---

## Recomendación práctica antes de comprar

1. Busca siempre en la ficha técnica oficial del fabricante el término **CMR** (en gamas específicas para NAS suele venir indicado claramente).
2. Desconfía si solo ves el tamaño y las RPM sin especificar si es CMR o SMR.
3. Si vas a usar RAID en un NAS de 2 bahías como el **UGREEN DXP2800 GT**, **evita mezclar o montar discos SMR**.

---

⬅️ [Volver al índice principal](../README.md) | ➡️ [Siguiente: Almacenamiento, ext4 y RAID](02-almacenamiento-ext4-raid.md)

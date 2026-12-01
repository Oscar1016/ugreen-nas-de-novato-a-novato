# 02. Formatos de disco (`ext4` vs `Btrfs`) y configuraciones RAID

Una vez tienes los discos duros colocados dentro del NAS y enciendes **UGOS Pro** por primera vez, el sistema te pedirá crear un volumen de almacenamiento. En ese paso tendrás que elegir dos cosas importantes que conviene entender antes de empezar a copiar archivos: **en qué formato se prepara el disco** y **cómo se combinan los discos entre sí (RAID)**.

---

## 1. Formatos de disco en un NAS: `ext4` vs `Btrfs`

Un **formato** (o sistema de archivos) es la manera en que el NAS organiza internamente los datos dentro del disco duro para poder guardarlos, encontrarlos y protegerlos. Es exactamente el equivalente a `NTFS` en Windows, pero pensado para sistemas basados en Linux como los NAS.

Al configurar un disco en un NAS, normalmente elegirás entre estas dos opciones:

- **`ext4`:** El formato clásico de Linux. Es muy estable, rápido y ligero. Ideal si buscas **máximo rendimiento bruto** (por ejemplo, en un SSD dedicado a aplicaciones, contenedores Docker o bases de datos) sin complicaciones.
- **`Btrfs`:** Un formato más moderno enfocado en proteger tus datos. Permite hacer ***snapshots*** (una especie de "puntos de guardado" instantáneos para poder recuperar archivos si borras algo por accidente o sufres un ataque de *ransomware*) y ayuda a detectar archivos corruptos con el paso del tiempo. Ideal para discos de almacenamiento general y archivos importantes.

> [!NOTE]
> No se puede cambiar de `ext4` a `Btrfs` (ni al revés) una vez configurado el disco sin **formatearlo y borrar todo su contenido**, así que conviene decidir bien cuál encaja mejor con cada uso desde el principio.

---

## 2. Modos de almacenamiento y configuraciones RAID

Los discos duros son piezas físicas con partes móviles (en el caso de los HDD) y, tarde o temprano, cualquiera puede averiarse. Para elegir si prefieres priorizar **espacio total**, **velocidad** o **protección frente a la rotura de un disco**, existen distintos modos de configuración:

| Modo | Discos necesarios | Espacio útil aprovechado | ¿Qué pasa si falla 1 disco? |
| :--- | :---: | :--- | :--- |
| **Basic** | 1 por volumen | 100% de cada disco | Pierdes los datos de ese disco concreto |
| **RAID 0** | 2 o más | 100% (se suman todos) | Pierdes **todos** los datos de ambos discos |
| **RAID 1** | 2 | 50% (el tamaño de 1 disco) | No pierdes nada; el otro disco conserva todo |
| **RAID 5** | Mínimo 3 *(típico 4)* | *(N - 1)* discos *(ej. 3 de 4)* | No pierdes nada; el sistema puede reconstruirse |
| **RAID 10** | Mínimo 4 *(número par)* | 50% *(mitad datos, mitad seguridad)* | No pierdes nada; recuperación muy rápida |

*(En un NAS de 2 bahías como el **UGREEN DXP2800 GT**, con los dos discos principales puedes montar **Basic**, **RAID 0** o **RAID 1**. Modos como **RAID 5** y **RAID 10** están pensados para equipos más grandes de 4 bahías o más).*

---

### Explicación sencilla de cada opción

#### Basic (Discos independientes)
Es la opción más simple: cada disco funciona por su cuenta y **utilizas el 100% de su capacidad**. Resulta útil si quieres dedicar un disco a cosas menos importantes (por ejemplo, películas que puedes volver a descargar) y no necesitas duplicar la información en otro disco. Su contra es obvia: si ese disco físico se rompe, pierdes lo que había en él.

#### RAID 0 (Máxima velocidad y espacio, cero seguridad)
Requiere **2 discos o más**. Junta ambos discos como si fuesen uno enorme y reparte los trozos de cada archivo entre los dos a la vez, lo que permite **combinar las velocidades de lectura y escritura de ambos discos**.
- **El peligro:** Al estar cada archivo dividido entre ambos discos, **si uno solo se corrompe o falla, pierdes absolutamente todo lo que había en los dos discos**. No es recomendable para datos que te importe conservar.

#### RAID 1 (Espejo de seguridad en 2 bahías)
Pensado precisamente para no perder tus archivos cuando un disco físico se estropea. Utiliza **2 discos**: uno almacena tus datos y el otro mantiene exactamente una copia espejo en tiempo real para poder **recuperar el sistema si uno falla**.
- Como los discos duros son piezas físicas y pueden fallar en cualquier momento, si uno deja de funcionar, tus datos siguen a salvo en el segundo. Basta con cambiar el disco averiado por uno nuevo para que el NAS vuelva a duplicar la información sin que hayas perdido nada.

#### RAID 5 (Equilibrio entre espacio y protección)
Requiere al menos **3 discos**, aunque el ejemplo más habitual en NAS de 4 bahías consiste en montar **4 discos**: obtienes el espacio equivalente a **3 discos de almacenamiento útil y el equivalente a 1 disco dedicado a seguridad** (llamado *paridad*, repartido entre todos para poder reconstruir cualquiera que falle).
- Si se estropea **1 disco**, el sistema sigue teniendo información suficiente para reconstruir los datos al colocar un disco nuevo.

#### ¿Cuándo elegir RAID 1 y cuándo RAID 5?
- **RAID 1** es la opción lógica en **NAS de 2 bahías** (como el DXP2800 GT), porque es la forma más segura y directa de proteger tus archivos frente al fallo físico de un disco.
- **RAID 5** se vuelve mucho más atractivo cuando tienes **4 o más discos**, porque aprovecha mucho mejor el dinero invertido: con 4 discos aprovechas **3 de ellos (75% del espacio total)** en lugar de sacrificar la mitad, manteniendo igualmente protección frente a que se rompa un disco.

#### RAID 10 (Mitad datos, mitad seguridad, máximo rendimiento)
Combina las ideas de RAID 1 y RAID 0 usando al menos **4 discos**: **la mitad del almacenamiento se destina a tus datos y la otra mitad actúa como respaldo en espejo**, repartiendo además la carga para ir muy rápido.
- **¿Por qué es tan bueno?** Aúna velocidad alta y máxima tranquilidad: si falla un disco, recuperar la copia espejo desde su pareja es muchísimo más rápido y seguro que calcular la reconstrucción de un RAID 5.
- **¿Por qué se usa menos en casa?** Porque exige un NAS de **4 bahías o más** y sacrificas el **50% de la capacidad total que compras** (compras 4 discos para aprovechar el espacio de 2). Por presupuesto, en un entorno doméstico suele elegirse **RAID 1** o **RAID 5**.

---

## 3. Muy importante: **RAID no es una copia de seguridad**

Este es el error más repetido cuando alguien empieza con su primer NAS: pensar que por tener RAID ya tiene una copia de seguridad.

Una regla fácil para no olvidarlo es esta:
- El **RAID** te protege frente a un **fallo físico del disco duro** (que se rompa el aparato).
- Una **copia de seguridad (*backup*)** te protege frente a **errores humanos, borrados o virus**.

En un RAID todo lo que haces se replica al instante en los demás discos. Eso significa que **si borras una carpeta o un archivo por accidente, se elimina del todo de todos los discos a la vez**. Si además ocurre un problema eléctrico grave en el NAS o entra un virus desde tu ordenador, tampoco te salva el RAID.

> [!IMPORTANT]
> Para tus recuerdos y documentos irremplazables (fotos familiares, trabajos, proyectos), guarda siempre una **copia externa aparte** (por ejemplo, en un disco duro USB que solo conectes de vez en cuando para copiar lo nuevo).

---

⬅️ [Anterior: CMR vs SMR](01-hardware-cmr-vs-smr.md) | ➡️ [Siguiente: IP fija y SMB](03-red-ip-fija-y-smb.md)

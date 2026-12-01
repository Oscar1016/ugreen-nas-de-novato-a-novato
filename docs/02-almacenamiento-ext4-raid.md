# 02. Formatos de disco (`ext4` vs `Btrfs`) y configuraciones RAID

Al inicializar los discos en **UGOS Pro** (o en cualquier NAS), tendrás que tomar dos decisiones clave antes de empezar a guardar archivos: elegir el **sistema de archivos** (`ext4` o `Btrfs`) y decidir cómo se organizarán tus discos (**Basic** o algún nivel de **RAID**).

---

## 1. Formatos de disco en un NAS: `ext4` vs `Btrfs`

Al configurar un volumen en un NAS, normalmente elegirás entre estos dos sistemas de archivos:

- **`ext4`:** El formato clásico de Linux. Es muy estable, rápido y ligero. Ideal si buscas **máximo rendimiento bruto** (por ejemplo, en un SSD para aplicaciones, contenedores Docker o bases de datos) sin complicaciones.
- **`Btrfs`:** Un formato más moderno enfocado en proteger tus datos. Permite crear ***snapshots*** (copias instantáneas en el tiempo para deshacer borrados accidentales o ataques de *ransomware*) y ayuda a detectar archivos corruptos. Ideal para discos duros de almacenamiento general y archivos importantes.

> [!NOTE]
> No es posible cambiar de `ext4` a `Btrfs` (ni viceversa) sobre la marcha sin **formatear el disco y borrar todo su contenido**, por lo que conviene decidirlo bien desde el primer momento.

---

## 2. Modos de almacenamiento y configuraciones RAID

Los discos duros son componentes físicos sometidos a desgaste mecánico y pueden fallar sin previo aviso. Para equilibrar capacidad, velocidad y seguridad frente a averías, existen distintos modos de organización:

| Modo | Discos mínimos | Capacidad aprovechable | Tolerancia a fallos | Uso habitual |
| :--- | :---: | :--- | :--- | :--- |
| **Basic** | 1 | 100% de cada disco por separado | Ninguna | Discos independientes sin redundancia |
| **RAID 0** | 2 o más | 100% (suma de todos los discos) | Ninguna *(si falla uno, se pierde todo)* | Máxima velocidad para datos temporales |
| **RAID 1** | 2 | 50% (capacidad de un disco) | Soporta el fallo de **1 disco** | Protección sencilla en NAS de 2 bahías |
| **RAID 5** | 3 *(típico 4)* | *(N - 1)* discos *(ej. 3 de 4)* | Soporta el fallo de **1 disco** | Equilibrio entre capacidad y seguridad (4+ bahías) |
| **RAID 10** | 4 *(número par)* | 50% *(mitad datos, mitad seguridad)* | Soporta el fallo de **1 disco por pareja** | Alto rendimiento y reconstrucción rápida |

*(Nota: En un NAS de 2 bahías como el **UGREEN DXP2800 GT**, las configuraciones disponibles para esos dos discos son **Basic**, **RAID 0** y **RAID 1**; para **RAID 5** y **RAID 10** se necesitan equipos de 3 o 4 bahías o más).*

---

### Explicación de cada modo

#### Basic (Almacenamiento básico)
Cada disco funciona de manera totalmente independiente y **aprovechas el 100% de su capacidad**. Es la opción más directa si quieres separar los discos por usos o no necesitas redundancia porque ya guardas copias en otro lugar. Su desventaja es que, si ese disco falla físicamente, los datos contenidos en él se pierden.

#### RAID 0 (Rendimiento sin redundancia)
Requiere **2 discos o más**. Combina el almacenamiento de los discos y reparte la información entre ellos, logrando **sumar sus velocidades de lectura y escritura** además de su capacidad total.
- **El gran riesgo:** No ofrece ninguna protección. Si uno solo de los discos se daña o se corrompe, **se pierde absolutamente toda la información de ambos discos**, ya que los archivos están fragmentados entre ellos.

#### RAID 1 (Espejo o *Mirroring*)
Diseñado precisamente para evitar perder los datos ante una avería física. Necesita **2 discos**: uno almacena tu información y el segundo mantiene una **réplica idéntica (espejo)** en tiempo real.
- Si uno de los discos físicos deja de funcionar, tus archivos siguen intactos en el otro; basta con sustituir el disco averiado por uno nuevo para que el sistema vuelva a reconstruir el espejo sin perder datos.

#### RAID 5 (Capacidad + paridad)
Requiere un **mínimo de 3 discos**, aunque una de las configuraciones más extendidas en NAS domésticos de 4 bahías es usar **4 discos**: el equivalente a **3 discos de almacenamiento útil y 1 dedicado a información de paridad (seguridad)** repartida entre todos.
- Tolera que falle **1 disco** cualquiera del conjunto sin perder los archivos.

#### ¿Por qué elegir RAID 1 o RAID 5?
- **RAID 1** es la elección natural en **NAS de 2 bahías** (como el DXP2800 GT) o cuando quieres sencillez total con dos discos.
- **RAID 5** suele preferirse cuando tienes **4 o más bahías**, porque **aprovecha mucho mejor el espacio total**: con 4 discos aprovechas un **75%** de la capacidad (3 de 4 discos) frente al **50%** que tendrías usando espejos, manteniendo protección frente al fallo de un disco.

#### RAID 10 (Lo mejor de ambos mundos)
Combina **RAID 1 + RAID 0** y exige al menos **4 discos**. En la práctica, **la mitad de los discos se destina a datos y la otra mitad a copia de seguridad en espejo**, sumando además velocidad al leer y escribir en paralelo.
- **¿Por qué es tan bueno?** Ofrece un rendimiento excelente (muy superior al de RAID 5 en escrituras) y, si falla un disco, la recuperación es mucho más rápida y segura porque solo copia los datos de su pareja sin cálculos complejos de paridad.
- **¿Por qué se usa menos en casa?** Por el **coste por terabyte**: pierdes el **50% de la capacidad total** comprada (pagas 4 discos para tener el espacio útil de 2) y necesitas un NAS de al menos 4 bahías. Por presupuesto, la mayoría de usuarios domésticos opta por **RAID 1** (2 bahías) o **RAID 5** (4 bahías).

---

## 3. La regla de oro: **RAID no es una copia de seguridad**

Este es el punto más importante al empezar con un NAS: **tener RAID 1, RAID 5 o RAID 10 no sustituye a un *backup***.

El RAID protege frente a **fallos físicos de un disco** (disponibilidad), pero replica todos los cambios al instante en los demás discos:
- **Si borras un archivo por error, se elimina de todo el RAID al momento.**
- Si sobrescribes un documento o entra un *ransomware* desde tu ordenador, el daño se replica automáticamente en todos los discos del conjunto.
- Si ocurre un fallo eléctrico grave, robo o incendio en el NAS, todos los discos están en el mismo equipo.

> [!IMPORTANT]
> Para tus archivos realmente irremplazables (fotos personales, documentos importantes o proyectos de la carrera), mantén siempre al menos una **copia de seguridad externa** desconectada del NAS (por ejemplo, en un disco duro USB guardado aparte o en otra ubicación).

---

⬅️ [Anterior: CMR vs SMR](01-hardware-cmr-vs-smr.md) | ➡️ [Siguiente: IP fija y SMB](03-red-ip-fija-y-smb.md)

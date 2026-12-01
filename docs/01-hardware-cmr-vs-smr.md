# 01. Elección de discos HDD: CMR vs SMR y ahorro con *shucking*

Cuando empiezas a buscar discos duros para montar un NAS, lo más habitual es fijarse únicamente en cuántos terabytes (TB) necesitas y en el precio. Sin embargo, más allá de la capacidad, los fabricantes producen distintos tipos de discos mecánicos (**HDD**) pensados para usos muy diferentes.

Un ordenador doméstico suele encenderse unas horas al día y guardar archivos de vez en cuando. Un **NAS**, en cambio, está pensado para permanecer encendido de forma continua, atender peticiones desde varios dispositivos y escribir datos con frecuencia. Por eso es tan importante conocer la diferencia entre los discos **SMR** y **CMR**.

---

## 1. ¿Qué diferencia hay entre SMR y CMR?

| Característica | SMR (*Shingled Magnetic Recording*) | CMR (*Conventional Magnetic Recording*) |
| :--- | :--- | :--- |
| **Para qué está pensado** | Ordenadores de casa y uso doméstico ocasional | NAS, servidores y escritura frecuente |
| **Comportamiento al escribir mucho** | La velocidad cae cuando se llena o se reescribe bastante | Mantiene una velocidad estable y constante |
| **Recomendado para un NAS** | ❌ Mejor evitarlo | ✅ Sí, es la opción ideal |

### Explicado de forma sencilla

- **Discos SMR:** Están orientados principalmente a **PCs de casa y almacenamiento doméstico normal** (guardar fotos, copias puntuales o archivos que luego casi siempre vas a leer sin modificarlos). Para abaratar el coste por terabyte, estos discos agrupan sus pistas de datos muy juntas, casi montadas unas sobre otras. El problema aparece cuando borras, mueves o escribes grandes cantidades de datos de forma continua: el disco tiene que reorganizar varias zonas a la vez, se vuelve mucho más lento y trabaja bastante más forzado.
- **Discos CMR:** Graban cada pista de información de manera independiente y **están optimizados para soportar lecturas y escrituras constantes**. En un NAS —donde puedes tener carpetas compartidas en uso diario, copias automáticas, contenedores Docker o un RAID funcionando— un disco CMR responde de forma mucho más estable, sufre menos desgaste bajo carga continua y **dura más tiempo sin dar problemas**.

---

## 2. Ejemplos prácticos de discos (sin entrar en tecnicismos)

No hace falta estudiarse hojas técnicas complejas para acertar al comprar; basta con distinguir a grandes rasgos las familias comerciales más conocidas:

- **Gamas habituales de ordenador doméstico (muchos modelos son SMR):**
  - Series básicas como **Seagate BarraCuda** o **WD Blue** suelen utilizar tecnología SMR en muchas de sus capacidades actuales. Para guardar juegos o archivos en un PC de sobremesa funcionan sin problema, pero no son recomendables si vas a montarlos en un NAS funcionando día y noche.
- **Gamas pensadas específicamente para NAS (CMR):**
  - **WD Red Plus** *(detalle importante: asegúrate de que ponga "Plus", porque los "WD Red" sin apellido en capacidades pequeñas llegaron a fabricarse con SMR)*.
  - **Seagate IronWolf**.
  - **Toshiba N300**.

---

## 3. Mi experiencia: comprar un WD My Book y hacer *shucking*

En determinadas épocas, los precios de los discos duros internos dedicados para NAS suben muchísimo, haciendo que montar dos discos de gran capacidad salga bastante caro para un presupuesto de estudiante.

Ante esa gran subida de precios, opté por una alternativa muy conocida en el mundo del almacenamiento doméstico llamada ***shucking***:

- **¿Qué es el *shucking*?** Consiste en comprar un disco duro externo de sobremesa (de los que llevan carcasa de plástico, fuente de alimentación y cable USB), abrir con cuidado su carcasa y **extraer el disco duro SATA estándar de 3,5" que viene dentro** para instalarlo directamente en las bahías internas del NAS.
- En mi caso compré un **WD My Book** y le hice *shucking*, logrando **ahorrarme varios cientos de euros** en comparación con lo que costaba en ese momento comprar el disco interno equivalente suelto.

### Precauciones imprescindibles antes de abrirlo

Si te animas a hacer *shucking* para ahorrar dinero, hay dos pasos que conviene seguir a rajatabla:

1. **Pruébalo primero conectado por USB:** Antes de tocar la carcasa, enchufa el disco externo al ordenador tal y como viene de la caja y ábrelo con un programa gratuito como **CrystalDiskInfo**. Así compruebas en un minuto que el estado de salud es correcto y que funciona perfectamente sin errores de fábrica ni golpes del transporte. Si algo falla, aún estás a tiempo de devolverlo en la tienda.
2. **Revisa la capacidad elegida:** En la gama **WD My Book**, los modelos de mayor capacidad (a partir de **8 TB o más**) son los que habitualmente montan discos CMR en su interior.

> [!WARNING]
> **Advertencia sobre la garantía:** Al hacer *shucking* y abrir la carcasa externa del producto **pierdes la garantía oficial del fabricante**. Precisamente por eso es tan importante probar primero el disco completo por USB con **CrystalDiskInfo** antes de desmontarlo.

---

⬅️ [Volver al índice principal](../README.md) | ➡️ [Siguiente: Formatos de disco y RAID](02-almacenamiento-ext4-raid.md)

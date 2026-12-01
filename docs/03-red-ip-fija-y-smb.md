# 03. Red local: IP fija por DHCP estático, protocolo SMB y permisos

Con los discos ya listos dentro del NAS, el siguiente paso es hacer que puedas acceder a él cómodamente desde cualquier ordenador de casa: primero asegurándote de que su dirección dentro de tu red no cambie nunca, y después conectando sus carpetas como si estuvieran en tu propio PC.

---

## 1. Por qué asignar una IP fija desde el router (DHCP estático)

Cada aparato que conectas al Wi-Fi o por cable en casa (móviles, ordenadores, consola, NAS) recibe del router un número identificador dentro de tu red local llamado **dirección IP** (por ejemplo, `192.168.1.45`).

Por defecto, el router reparte esas direcciones de forma automática y temporal. Eso quiere decir que, si se va la luz, reinicias el router o apagas el NAS unos días, es muy probable que al volver a conectarse le toque una IP distinta (por ejemplo, `192.168.1.83`). Si eso ocurre, tus accesos directos dejarán de funcionar hasta que averigües qué dirección nueva tiene.

La solución limpia consiste en entrar en el panel de configuración de tu router, buscar el apartado de **DHCP estático** (en algunos routers se llama *Reserva de IP* o *IP estática*) y asociar el identificador único de tu NAS (su dirección física **MAC**) a una **IP fija** elegida por ti (por ejemplo, `192.168.1.100`).

### Qué ganas al hacer esto desde el primer día

- **Entras directo al escritorio web del NAS:** Puedes guardar en los marcadores del navegador la dirección de **UGOS Pro** (`http://192.168.1.100`) y abrirla al instante siempre que quieras, sin tener que ir buscando qué IP le ha asignado el router ese día.
- **Tus carpetas compartidas no se desconectan:** Las unidades de red que configures en tu PC seguirán apuntando siempre al mismo sitio aunque reinicies el router o el NAS.
- **Cero conflictos en tu red:** Al reservarla desde el router, te aseguras de que ningún móvil o portátil de casa pueda ocupar esa misma dirección por accidente.

---

## 2. El protocolo SMB: tus carpetas del NAS como un disco duro más

Tener que entrar al navegador web cada vez que quieres subir o abrir un archivo del NAS acaba siendo incómodo. Para evitarlo existe **SMB**, que explicado de forma sencilla es el protocolo estándar que permite compartir carpetas dentro de tu red local para que tu ordenador las trate como almacenamiento propio.

Gracias a **SMB**, puedes **añadir el almacenamiento de tu NAS al PC como si fuese un disco duro más**, conectándolo en forma de **unidad de red**.

En el día a día esto es comodísimo: puedes abrir fotos, editar documentos o guardar proyectos directamente en la unidad del NAS sin llenar el disco duro de tu portátil y sin andar descargando archivos manualmente desde el navegador.

### Cómo usarlo en Windows y Linux

Suponiendo que tu NAS tiene la IP fija `192.168.1.100` y has creado una carpeta compartida llamada `Documentos`:

- **En Windows (añadir como unidad de red):**
  1. Abre el *Explorador de archivos*, haz clic derecho sobre **Este equipo** y pulsa **Conectar a unidad de red**.
  2. Elige una letra libre (por ejemplo `Z:`) y escribe la ruta de tu carpeta en el NAS:
     ```text
     \\192.168.1.100\Documentos
     ```
  3. Introduce tu usuario y contraseña del NAS. A partir de ese momento verás esa carpeta junto a tu disco local `C:`, lista para usar como cualquier otra unidad.
- **En Linux:**
  - También es totalmente compatible gracias al propio soporte SMB del sistema. Desde el gestor de archivos habitual (por ejemplo, en *Otras ubicaciones* o *Conectar con el servidor*) basta con introducir su dirección usando el protocolo `smb://`:
    ```text
    smb://192.168.1.100/Documentos
    ```

---

## 3. Usuarios y permisos: no hace falta compartir todo el NAS

Otra gran ventaja de usar un NAS frente a conectar un disco duro externo por USB es que puedes controlar con precisión **quién puede ver o tocar qué**.

Dentro de **UGOS Pro** puedes **crear distintas cuentas de usuario** (una para ti, otra para un familiar, otra para un portátil concreto…) y definir qué carpetas puede **leer, modificar o ni siquiera ver** cada persona:

- **No es necesario dar acceso a todo el NAS:** Puedes conectar únicamente ciertas carpetas concretas como unidades de red en cada ordenador según quién lo use.
- **Ejemplo práctico:** En tu PC principal puedes tener montadas tus carpetas de `Universidad`, `Proyectos` y `Fotos`, mientras que en otro ordenador de casa solo conectas una carpeta compartida de `Peliculas` con permiso de solo lectura para evitar borrados accidentales.
- Además, crear una cuenta normal para el uso diario por SMB y dejar la cuenta administradora aparte para ajustes del sistema mejora bastante la seguridad en casa.

> [!WARNING]
> **Consejo básico de seguridad:** Utiliza **SMB únicamente dentro de la red local de tu casa** (o a través de tu VPN privada de **Tailscale** cuando estés fuera, como veremos en el módulo 05). Nunca abras los puertos de SMB directamente hacia internet en el router.

---

⬅️ [Anterior: Formatos de disco y RAID](02-almacenamiento-ext4-raid.md) | ➡️ [Siguiente: Docker, YAML y puertos](04-docker-y-yaml-facil.md)

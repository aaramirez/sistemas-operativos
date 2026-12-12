---
titulo: "Entrada y salida y los controladores"
curso: "Sistemas operativos"
posicion: "Capítulo 12 de 14"
url: https://aaramirez.github.io/sistemas-operativos/12-entrada-y-salida.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Entrada y salida y los controladores

*Un programa que lee una tecla, un archivo o un paquete de red cree que habla con «el dispositivo». En realidad habla con el núcleo, y el núcleo habla con un controlador que conoce los caprichos de ese hardware. Este capítulo sigue ese camino: cómo se entera el procesador de que algo pasó, cómo se reparte el trabajo del disco, por qué un SSD cambió las reglas y qué pasa, paso a paso, cuando llamas a `read`.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-operativos/12-entrada-y-salida.html.

El material de Computación está en proceso de curado: puede tener errores.

## El zoológico de dispositivos: de bloques, de caracteres y de red

Un computador conversa con cientos de aparatos distintos: teclados, discos, pantallas, tarjetas de red, cámaras, sensores. Sería imposible que cada programa supiera hablar con todos. La solución del sistema operativo es agruparlos en pocas familias y darle a cada una una interfaz uniforme.

> **Imagínalo así.** Piensa en una oficina de correos con tres ventanillas. En la de **paquetes** se entregan y recogen cajas de tamaño fijo, con número de casillero: puedes pedir la caja 40 antes que la 7. En la de **telegramas** los mensajes llegan de a una letra, en el orden en que se transmiten, y no puedes pedir «la letra de ayer». En la de **mensajería** llegan sobres cuando quieren y de quien quieren, sin que tú los pidas. Al público le basta saber a qué ventanilla acudir; cómo se transporta cada cosa es asunto interno.

Esas tres ventanillas son las tres familias clásicas de Unix:

| Familia | Cómo se accede | Ejemplos | Interfaz típica |
|---|---|---|---|
| **De bloques** (*block devices*) | Por bloques de tamaño fijo y con acceso aleatorio: puedes pedir el bloque 40 antes que el 7 | Disco duro, SSD (*solid-state drive*), memoria USB (*Universal Serial Bus*) | `read` y `write` con desplazamiento, a través del sistema de archivos y de la caché |
| **De caracteres** (*character devices*) | Un flujo de bytes en orden, sin acceso aleatorio | Teclado, ratón, puerto serie, consola | `read` y `write` sobre un archivo especial |
| **De red** (*network devices*) | Paquetes que llegan y salen por iniciativa de otros | Tarjeta Ethernet, Wi-Fi | *Sockets* (conectores: el punto que un programa abre para hablar por la red), no archivos |

En Linux, `ls -l /dev` los muestra como archivos especiales: una `b` al principio del permiso marca un dispositivo de bloques, una `c` uno de caracteres. Las tarjetas de red son la excepción histórica: no tienen archivo en `/dev`, se manejan con *sockets*. Windows organiza lo mismo con otro vocabulario (objetos de dispositivo y pilas de controladores), y macOS lo hace con IOKit, pero la división en familias se repite.

*Diagrama: **La pila de entrada y salida.** De arriba abajo: el programa, la interfaz de llamadas al sistema, tres subsistemas del núcleo (bloques, caracteres y red), los controladores y el hardware. Las llamadas son las mismas para un archivo, un teclado o un socket; lo que cambia es el subsistema por el que pasa cada petición. Todo lo que está debajo de la llamada corre en modo núcleo. En la fila de controladores, SATA (*Serial ATA*) es la interfaz clásica de los discos y NVMe (*NVM Express*) la de los SSD modernos, que se conectan por PCIe (*Peripheral Component Interconnect Express*, el bus rápido de la placa).* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/12-entrada-y-salida.html#12-diagrama-1))

Esa interfaz uniforme es una de las mejores ideas de Unix: «todo es un archivo». Con ella, `cat teclado` y `cat archivo.txt` usan las mismas llamadas, y los programas no cambian cuando el dispositivo cambia. Lo que deja fuera lo resuelve `ioctl`, una llamada comodín para cosas que no son leer ni escribir (abrir la bandeja, cambiar la velocidad de un puerto serie).

## Tres maneras de hablar con un dispositivo: sondeo, interrupciones y DMA

El hardware de este tema, los registros de dispositivo y el cableado de las interrupciones, está en el capítulo [Entrada y salida, interrupciones y privilegios](https://aaramirez.github.io/arquitectura-del-computador/13-interrupciones-y-privilegios.html) de Arquitectura del computador. Aquí interesa la decisión del núcleo: cuando un proceso pide un dato que el dispositivo todavía no tiene, ¿qué hace el procesador mientras espera?

> **Imagínalo así.** Esperas una llamada importante. Puedes **mirar el teléfono cada diez segundos** (sondeo): no se te escapa nada, pero no haces otra cosa. Puedes **dejar el teléfono sonando fuerte** y trabajar (interrupción): solo te detienes cuando suena, pero cada timbrazo te corta lo que hacías. O puedes **pedirle a un asistente que atienda, tome el recado completo y te deje la nota** en tu escritorio, avisándote una sola vez al final (DMA, *direct memory access*, acceso directo a memoria).

- **Sondeo** (*polling*): el núcleo lee el registro de estado del dispositivo en un ciclo hasta que dice «listo». Es simple y no tiene latencia de aviso, pero gasta CPU (*central processing unit*, el procesador) en proporción al tiempo de espera. Conviene cuando la espera es cortísima o cuando el dispositivo siempre tiene algo que ofrecer.
- **Interrupciones** (*interrupts*): el dispositivo levanta una señal cuando tiene algo; el procesador deja lo que hace, ejecuta el manejador y regresa. No se gasta CPU esperando, pero cada aviso cuesta guardar el estado, ejecutar el manejador y, a veces, un cambio de contexto.
- **DMA**: el procesador solo le entrega al controlador una orden («copia estos 4 KiB del sector 90 a la dirección física tal»). El controlador mueve los datos por el bus sin que el procesador copie una palabra y avisa con **una** interrupción al final.

*Diagrama: **Leer un bloque de disco con tres técnicas.** Tres líneas de tiempo para un proceso A que pide un bloque mientras otro proceso B espera turno. Con sondeo, A gira en un ciclo de espera (naranja) y B no corre. Con interrupciones, el núcleo bloquea a A, corre a B y, cuando el disco avisa, un manejador (verde) devuelve a A a la cola de listos. Con DMA ocurre lo mismo, y además el controlador copia el bloque a memoria por su cuenta, con una sola interrupción al final.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/12-entrada-y-salida.html#12-diagrama-2))

Un disco duro tarda milisegundos en traer un bloque, una eternidad para un procesador que ejecuta miles de millones de instrucciones por segundo. Por eso los sistemas reales casi nunca sondean un disco: bloquean al proceso, ponen a correr a otro y usan DMA. El sondeo reaparece donde la espera es corta o el flujo es tan denso que siempre hay algo que leer, como una tarjeta de red muy cargada: Linux sondea con NAPI (*New API*) cuando llegan muchos paquetes, y con ello evita una tormenta de interrupciones.

> **Laboratorio interactivo: Sondeo frente a interrupciones frente a DMA: mueve la velocidad del dispositivo y mira cuánta CPU se gasta en cada caso**
>
> Elige un dispositivo o mueve su velocidad, del puerto serie al SSD NVMe, y mira qué porción de una CPU de 1 GHz consume leer 1 MiB con cada técnica. Sube la velocidad hasta que el sondeo y las interrupciones pasen del 100 %, que significa que se perderían datos. Con DMA, reduce el tamaño de cada orden y mira cuándo el costo fijo de preparar cada una empieza a notarse.
>
> Se leen 1 MiB del dispositivo con una CPU de 1 GHz. Sondeo: la CPU pregunta sin parar mientras dura la transferencia y copia cada palabra de 4 bytes en 50 ciclos. Interrupciones: una por palabra, 600 ciclos del manejador más 50 de copia. DMA: 2.000 ciclos para preparar cada orden y 600 de la interrupción final. Una barra rayada pasa de 100 %: la CPU no alcanza y el dispositivo perdería datos.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/12-entrada-y-salida.html#12-lab-2

El lector atento notará que las interrupciones también pueden ahogar al sistema (*interrupt storm*, tormenta de interrupciones). Los controladores modernos de red lo evitan con **moderación de interrupciones** (*interrupt coalescing*): el dispositivo junta varios eventos y avisa una vez por grupo, a cambio de un poco de latencia.

## Controladores: la mayor parte del código del núcleo y la mayor fuente de fallas

Un **controlador** (*device driver*) es el código del núcleo que conoce los registros, los formatos y los errores de un modelo de dispositivo y los traduce a la interfaz uniforme de arriba. Cada fabricante escribe el suyo, y hay tantos dispositivos que los controladores son la mayor parte del código del núcleo: en Linux, el directorio de controladores tiene más de la mitad de las líneas de todo el núcleo.

Casi todos los controladores comparten una estructura de dos mitades, porque el manejador de una interrupción corre con otras interrupciones bloqueadas y debe ser brevísimo:

1. **La mitad rápida** (*top half*) corre dentro de la interrupción: reconoce al dispositivo, copia lo urgente a un lugar seguro y programa el resto.
2. **La mitad lenta** (*bottom half*, *softirq* o *tasklet* en Linux; *DPC*, llamada diferida a procedimiento, en Windows) corre un poco después, con las interrupciones otra vez abiertas, y hace el trabajo largo: armar el paquete, despertar al proceso, planificar la siguiente orden.

Los controladores corren en modo núcleo, sin protección contra sí mismos: un puntero malo en un controlador de una tarjeta gráfica tumba todo el sistema. Los estudios de errores en el código de Linux (el de Chou y sus colegas, en 2001, es el clásico) encontraron que los controladores tenían entre tres y siete veces más fallas por línea que el resto del núcleo. De ahí vienen tres respuestas: controladores que corren **en modo usuario** (UMDF, *User-Mode Driver Framework*, en Windows; FUSE, *Filesystem in Userspace*, para sistemas de archivos; DriverKit en macOS), certificación y firma de controladores, y el *micronúcleo* del capítulo 1, que los saca por completo del núcleo.

### El controlador del teclado del sistema de juguete

El sistema de juguete gana aquí su primer controlador, el del teclado de Arquitectura, con sus dos registros: ESTADO en 0x1000_0000 y DATO en 0x1000_0004. El controlador tiene una cola circular de 5 teclas, y funciona así:

1. Al arrancar, enciende el bit AVISA de ESTADO y deja la dirección de su manejador en `stvec`. El núcleo del juguete corre en modo supervisor (S), y el firmware delega al modo S la interrupción del teclado con `mideleg` (*machine interrupt delegation*, el registro que reparte las interrupciones entre los modos).
2. **Mitad rápida:** cuando llega una tecla, el manejador lee DATO (con lo que LISTO baja), guarda el código en la cola y, si la cola estaba llena, descarta la tecla. Termina con `sret`, el regreso de una trampa en modo S.
3. **Mitad lenta:** si algún proceso estaba bloqueado en `read` sobre el teclado, lo pasa de bloqueado a listo.
4. `read(0, búfer, n)` (la llamada número 2) toma teclas de la cola; si está vacía, bloquea al proceso. La consola, PID 2, vive casi siempre bloqueada ahí.

*Diagrama: **Una tecla en el sistema de juguete.** La consola se bloquea en `read` porque la cola está vacía. El teclado interrumpe, el manejador lee DATO y deja 0x41 («A») en la cola, y despierta a la consola. El planificador la elige al volver de la interrupción y `read` devuelve la tecla en `a0`. A la derecha, lo que hace cada mitad del controlador.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/12-entrada-y-salida.html#12-diagrama-3))

La cola circular de 5 casillas es el mismo problema del productor y el consumidor del capítulo 7: el manejador produce, `read` consume. Como el manejador no puede dormir, la sincronización se resuelve apagando las interrupciones mientras `read` toca la cola.

### Práctica (en la terminal): Lista los dispositivos y los controladores de tu equipo

Vas a ver cuántos dispositivos tiene tu sistema y cuántos controladores cargó el núcleo. Son comandos de solo lectura; en Linux, `lsmod` es el listado de módulos del núcleo y `lsblk` muestra los dispositivos de bloques.

```
# Windows (PowerShell)
Get-PnpDevice -PresentOnly | Group-Object Class | Sort-Object Count -Descending | Select-Object -First 8
(Get-CimInstance Win32_SystemDriver | Where-Object State -eq Running | Measure-Object).Count

# macOS
system_profiler SPStorageDataType
kextstat | head -20

# Linux
lsblk
lsmod | head -20
```

1. En Windows, la segunda línea cuenta los controladores en ejecución. En macOS, `kextstat` puede estar vacío o casi vacío en versiones recientes: Apple movió muchos controladores a DriverKit, en modo usuario. En Linux, `lsmod` muestra cuántos módulos usa cada uno en la última columna.
2. Elige un dispositivo cuyo nombre no reconozcas y búscalo.

**Qué observar:** cuántos controladores cargó el sistema para hardware que no sabías que tenías (puentes, audio, sensores, energía). En Linux, las columnas `Used by` de `lsmod` muestran que los controladores dependen unos de otros. En una máquina de prueba con Windows había más de cien controladores en ejecución.

## Planificación de disco: FCFS, SSTF, SCAN y C-SCAN, y por qué casi sobran con los SSD

En un disco duro el tiempo de una lectura se reparte en tres: **búsqueda** (*seek*), mover el brazo hasta el cilindro correcto (varios milisegundos); **latencia rotacional**, esperar a que el sector pase bajo la cabeza (en un disco de 7.200 rpm, media vuelta son 4,17 ms); y **transferencia**, que es lo más rápido. La búsqueda domina, así que el núcleo reordena las peticiones pendientes para mover el brazo lo menos posible.

> **Imagínalo así.** Un ascensor con pasajeros en varios pisos. Si atiende los botones en el orden en que se oprimieron (FCFS), sube y baja sin sentido. Si siempre va al piso más cercano (SSTF), es eficiente, pero quien está en el último piso puede esperar para siempre si abajo siguen llegando pasajeros. Si sube hasta el último piso con peticiones y luego baja, atendiendo todo lo que encuentra en el camino (SCAN), nadie espera indefinidamente. Los ascensores reales hacen esto, y por eso SCAN se llama el algoritmo del ascensor.

Con una cola de peticiones de cilindros 98, 183, 37, 122, 14, 124, 65 y 67, la cabeza en el 53 y cilindros de 0 a 199:

| Política | Qué hace | Cilindros recorridos |
|---|---|---|
| **FCFS** (*first come, first served*) | Atiende en el orden de llegada | 640 |
| **SSTF** (*shortest seek time first*) | Siempre la más cercana a la cabeza | 236 |
| **SCAN**, hacia 0 | Baja hasta el cilindro 0 y luego sube | 236 |
| **SCAN**, hacia 199 | Sube hasta el 199 y luego baja | 331 |
| **C-SCAN**, hacia 199 | Sube hasta el 199, salta al 0 y sube otra vez | 382 con el regreso (183 sin contarlo) |
| **LOOK**, hacia 199 | Como SCAN, pero da la vuelta en la última petición | 299 |
| **C-LOOK**, hacia 199 | Como C-SCAN, pero salta a la petición más baja | 322 |

*Diagrama: **Cuatro políticas sobre la misma cola.** Cada panel muestra el recorrido de la cabeza, con los cilindros en el eje horizontal y el tiempo hacia abajo. FCFS zigzaguea (640 cilindros). SSTF recorre 236, pero termina yendo y viniendo. SCAN, hacia 0, baja, toca el extremo y sube (236). C-SCAN, hacia 199, solo atiende en un sentido y regresa de un salto al principio (382 contando el regreso).* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/12-entrada-y-salida.html#12-diagrama-4))

Ojo con la dirección: **SCAN, hacia 0, es la única fila que baja primero**; las demás filas de la tabla que dependen de la dirección (SCAN hacia 199, C-SCAN, LOOK y C-LOOK) empiezan **hacia 199**. SSTF no depende de la dirección. SSTF y SCAN hacia 0 empatan en 236, pero por distintas razones, y el empate cambia si mueves la cabeza o la dirección. Eso es lo que muestra el laboratorio. C-SCAN y C-LOOK recorren más, pero **dan una espera más pareja**: un cilindro en la orilla no espera dos pasadas del brazo.

> **Laboratorio interactivo: Brazo del disco: elige el algoritmo de planificación y mira el recorrido de la cabeza sobre una cola de peticiones**
>
> Elige una política y avanza paso a paso. El laboratorio arranca hacia 199, como la tabla. Cambia la dirección inicial a «hacia el cilindro 0» y mira cómo SCAN pasa de 331 a 236 cilindros con la misma cola. Mueve la cabeza y edita la cola: una petición lejana al final hace que SSTF dé vueltas. Cuenta o no el regreso de C-SCAN y mira cuánto pesa.
>
> Supuestos: el costo de una política es la suma de los cilindros recorridos; los saltos del regreso en C-SCAN y C-LOOK se dibujan punteados y se pueden contar o no. Con la cola del curso y la cabeza en 53, y la dirección con la que arranca el laboratorio (hacia 199): FCFS 640, SSTF 236, SCAN 331, C-SCAN 382 (183 sin el regreso), LOOK 299 y C-LOOK 322. Con la dirección hacia 0, SCAN da 236.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/12-entrada-y-salida.html#12-lab-1

Los sistemas reales tienen estas ideas, pero no en estado puro. Linux ofrece planificadores de E/S como `mq-deadline` (asegura un plazo máximo de espera a cada petición, para evitar la inanición), `bfq` (reparte el ancho de banda entre procesos) y `none`. En un disco NVMe se usa casi siempre `none`: sin brazo que mover, ordenar solo estorba.

## SSD y NVMe: colas paralelas, nivelación de desgaste y TRIM

Un SSD (*solid-state drive*) no tiene brazo ni platos: guarda los datos en chips de memoria flash NAND (por *not and*, el tipo de compuerta de sus celdas). Eso elimina la búsqueda y deja los accesos aleatorios en decenas de microsegundos. Pero la flash tiene reglas propias:

- Se **lee y escribe por páginas** (de unos pocos KiB), pero solo se **borra por bloques** enteros (cientos de páginas).
- No se puede sobrescribir una página: hay que borrar antes el bloque que la contiene.
- Cada celda aguanta un número limitado de ciclos de borrado.

Para esconder estas reglas, el SSD lleva un procesador y una capa de software, la **FTL** (*flash translation layer*, capa de traducción de la flash). La FTL es como una tabla de páginas del disco: mantiene una tabla de «bloque lógico que ve el sistema → página física donde está hoy». Reescribir un dato no lo sobrescribe: lo escribe en una página libre y marca la vieja como inválida. Cuando quedan pocas páginas libres, un **recolector de basura** (*garbage collection*) copia las páginas válidas de un bloque a otro y borra el bloque. La **nivelación del desgaste** (*wear leveling*) reparte las escrituras para que ninguna celda se gaste antes que las demás.

Aquí aparece **TRIM**. Cuando borras un archivo, el sistema de archivos libera sus bloques, pero el SSD no se entera: sigue creyendo que esos datos valen y los copia en cada recolección. El comando TRIM (en NVMe, *Deallocate*) le avisa al SSD qué bloques lógicos ya no se usan. Windows, Linux y macOS lo envían por defecto en discos de estado sólido.

El otro cambio es la interfaz. SATA y su protocolo AHCI (*Advanced Host Controller Interface*) se diseñaron para discos duros: una cola de 32 órdenes. **NVMe** nació para flash sobre PCIe: hasta 65.535 colas de envío, cada una de hasta 65.536 órdenes. El truco es una cola por núcleo del procesador, sin cerrojos compartidos, y es la razón por la que un SSD NVMe puede atender millones de operaciones por segundo.

*Diagrama: **Más colas y una capa que traduce.** A la izquierda, tres núcleos que comparten una cola única de 32 órdenes frente a tres núcleos con una cola cada uno en NVMe. A la derecha, un bloque flash dibujado con 8 páginas (los reales tienen cientos): las páginas inválidas se acumulan hasta que el recolector copia las válidas a otro bloque y borra el bloque entero.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/12-entrada-y-salida.html#12-diagrama-5))

La consecuencia para el sistema operativo: planificar el brazo pierde sentido, pero otras decisiones ganan peso, como agrupar escrituras, emitir TRIM y dejar que el dispositivo se ocupe del paralelismo interno.

## E/S bloqueante, no bloqueante y asíncrona: `select`, `epoll`, `kqueue`, IOCP e `io_uring` (los *event loops* de las aplicaciones están en Backend y APIs)

Hasta aquí `read` ha sido **bloqueante**: el proceso se duerme hasta que hay datos. Eso es sencillo, pero un servidor que atiende a 10.000 clientes no puede tener 10.000 hilos dormidos. Hay tres modelos:

- **Bloqueante** (*blocking*): la llamada no regresa hasta terminar.
- **No bloqueante** (*non-blocking*): si no hay datos, la llamada regresa de inmediato con un error («inténtalo luego»), y el programa pregunta de nuevo. Evita dormirse, pero obliga a sondear.
- **Asíncrona** (*asynchronous*): el programa **envía** la operación y sigue; el núcleo avisa cuando terminó.

Entre la bloqueante y la asíncrona está la **multiplexación**: un hilo le pide al núcleo «avísame cuando cualquiera de estos 10.000 descriptores esté listo» y se duerme una sola vez. Cada sistema la ofrece con su llamada:

| Mecanismo | Sistema | Idea |
|---|---|---|
| `select` y `poll` | POSIX (*Portable Operating System Interface*) | Pasas la lista completa en cada llamada y el núcleo la recorre: cuesta proporcional al número de descriptores |
| `epoll` | Linux | Registras los descriptores una vez; el núcleo te devuelve solo los que están listos |
| `kqueue` | BSD (*Berkeley Software Distribution*) y macOS | Lo mismo, con un modelo de filtros de eventos |
| IOCP (*I/O completion ports*) | Windows | Asíncrono de verdad: envías la operación, y el núcleo deja el resultado en una cola de terminaciones |
| `io_uring` | Linux 5.1 en adelante (2019) | Dos anillos compartidos con el núcleo, uno de envío y otro de terminación, que permiten lanzar muchas operaciones sin una llamada al sistema por cada una |

Fíjate en una distinción sutil: `epoll` te avisa cuando **puedes** leer sin bloquearte (listo para leer), mientras que IOCP e `io_uring` hacen la operación y te avisan cuando **ya terminó**. Los dos anillos de `io_uring` son un productor-consumidor entre el programa y el núcleo, sin cerrojos. Cómo usan esto los programas (los *event loops* de Node.js, de Nginx o de Python `asyncio`) está en [Backend y APIs](https://aaramirez.github.io/backend/temario.html).

## Búferes, cachés y el camino completo de un `read`

Con todo lo anterior se puede seguir una llamada `read` de punta a punta. Los **búferes** y la **caché de páginas** (la parte de la memoria que guarda bloques de disco recientes, del capítulo 11) son lo que evita ir al disco en la mayoría de los casos.

*Diagrama: **El camino de un `read`.** El programa llama a `read`; el núcleo busca el bloque en la caché de páginas, a través del VFS (*virtual file system*, la capa común que hace que `read` sea igual para cualquier sistema de archivos). Si está, copia los datos al búfer del programa y regresa sin tocar el disco. Si no, pide el bloque al controlador, que programa la lectura por DMA; mientras tanto el proceso está bloqueado y otro corre. El disco copia el bloque a la caché, interrumpe, el núcleo despierta al proceso, copia y devuelve el número de bytes.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/12-entrada-y-salida.html#12-diagrama-6))

En el sistema de juguete, con su disco de 64 bloques de 4 KiB, pasa exactamente esto: `read` de un archivo abierto con `open` pide el bloque, el núcleo lo busca en una caché de unos pocos marcos y, si falla, programa el controlador del disco y bloquea al proceso. La diferencia con un sistema real es de escala, no de idea.

Hay un detalle de **copias**. Los datos se copian de la caché al búfer del proceso: una copia en memoria, mucho más barata que ir al disco, pero no gratis. Técnicas como `mmap`, `sendfile` o la lectura directa (`O_DIRECT`) existen para evitar copias o para saltarse la caché.

### Práctica (en la terminal): Mira la actividad de disco en vivo

Vas a ver las operaciones y los bytes por segundo del disco mientras lees un archivo grande. La medición no escribe nada; para generar lectura, en otra ventana lees un archivo de unos cientos de MB que ya tengas (por ejemplo, una imagen de disco o un video) y lo descartas, sin copiarlo.

```
# Windows (PowerShell)
# Windows (PowerShell)
1..8 | ForEach-Object { Get-CimInstance Win32_PerfFormattedData_PerfDisk_PhysicalDisk -Filter "Name='_Total'" | Select-Object DiskTransfersPersec, DiskReadBytesPersec, DiskWriteBytesPersec, CurrentDiskQueueLength; Start-Sleep 1 }
Get-Content <archivo> -ReadCount 0 > $null

# macOS
iostat -w 1 -c 8
cat <archivo> > /dev/null

# Linux
iostat -x 1 8
# Para generar la lectura, en otra ventana (cambia <archivo> por uno grande que ya tengas):
cat <archivo> > /dev/null
```

1. Corre el comando una vez sin hacer nada y anota las cifras de reposo.
2. Córrelo de nuevo mientras en la otra ventana lees el archivo grande (la lectura se descarta, así que el disco no escribe nada). En Linux, `iostat` viene en el paquete `sysstat`; si no lo tienes, `cat /proc/diskstats` da los contadores acumulados. El Monitor de recursos de Windows muestra lo mismo con gráficas.

**Qué observar:** cómo suben las operaciones por segundo y los bytes por segundo al leer, y, en Linux, las columnas `r_await` y `w_await` (la espera de cada operación) y `%util` (el porcentaje de tiempo con el dispositivo ocupado). En un SSD el `%util` puede llegar al 100 % sin que el dispositivo esté saturado, porque atiende muchas órdenes a la vez. Si lees el mismo archivo por segunda vez, la lectura casi desaparece: la sirve la caché de páginas.

> **Un caso real.** Un operador de fibra al hogar de la región tenía un servidor de registros que se volvía lentísimo cada noche a la misma hora. El procesador estaba casi ocioso y la memoria sobraba, pero los procesos pasaban el tiempo en estado de espera de disco. Resultó que una tarea de respaldo leía todos los archivos a la vez que el servicio escribía registros, y las peticiones de ambos se mezclaban en la cola de un disco duro: el brazo viajaba sin parar de una zona a otra. La solución no fue comprar más CPU: se separó el respaldo en una ventana distinta y se movieron los registros a un SSD. La lección es la de este capítulo: cuando un sistema «se siente lento» con la CPU libre, casi siempre está esperando por la entrada y salida.

> **En la práctica.** **La CPU libre no significa un sistema sano.** Al diagnosticar lentitud, mira primero la espera de E/S: en Linux, el porcentaje `%iowait` de `top` y la columna `await` de `iostat`; en Windows, la longitud de la cola de disco en el Monitor de recursos. Una espera alta con poca CPU apunta al almacenamiento, no al programa. Y recuerda que un **SSD saturado** rara vez se ve en `%util`: mira la latencia, no el porcentaje.

## La idea clave

El procesador no espera al dispositivo: **delega con DMA y se entera por una interrupción**. El núcleo agrupa a los dispositivos en tres familias (bloques, caracteres y red) y les da una interfaz uniforme; los **controladores** traducen esa interfaz al hardware concreto y, por ser tantos y correr sin protección, son la mayor fuente de fallas. Con discos duros, el núcleo **reordena las peticiones** para mover menos el brazo (SCAN y sus variantes); con SSD y NVMe, las reglas cambian: sin brazo, importan más las colas paralelas y la traducción de la FTL. Y cada `read` cruza, de arriba abajo, la llamada al sistema, la caché de páginas, el controlador y el dispositivo: casi siempre se queda en la caché.

## Pruébate

### Pruébate

- **¿Por qué un teclado se atiende con interrupciones y un disco rápido con DMA?**
  Respuesta: Porque el teclado produce muy pocos bytes: una interrupción por tecla cuesta casi nada y copiar a mano es barato. Un disco rápido produce millones de bytes por segundo: una interrupción por palabra ahogaría al procesador, así que el controlador mueve el bloque por DMA y avisa una sola vez al final.
- **Con la cola 98, 183, 37, 122, 14, 124, 65, 67 y la cabeza en 53, ¿cuánto recorre FCFS y cuánto SSTF?**
  Respuesta: FCFS recorre 640 cilindros y SSTF 236. SSTF atiende 65, 67, 37, 14, 98, 122, 124 y 183.
- **¿Por qué SCAN hacia el 199 suma 331 y hacia el 0 solo 236 con la misma cola?**
  Respuesta: Porque la cabeza está en 53, más cerca del extremo 0. Hacia 0 recorre 53 hasta el cilindro 0 y 183 de vuelta hasta el 183 (236). Hacia 199 recorre 146 hasta el extremo y 185 de vuelta hasta el 14 (331).
- **¿Qué problema resuelve TRIM?**
  Respuesta: Que el SSD no sabe qué bloques lógicos ya no se usan cuando se borra un archivo. Con TRIM, el sistema de archivos se lo avisa, y la FTL deja de copiar datos muertos al recolectar basura.
- **¿En qué se diferencian `epoll` e `io_uring`?**
  Respuesta: `epoll` avisa cuando un descriptor está listo para que el programa haga la lectura sin bloquearse; `io_uring` hace la operación en el núcleo y avisa cuando ya terminó, y permite lanzar muchas por lote con anillos compartidos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el modelo de interrupciones por mensaje (MSI y MSI-X) y por qué reemplazó a las líneas de interrupción compartidas en PCIe?
   Pista: busca «MSI-X interrupts PCIe Linux kernel documentation».
2. ¿Qué son los SSD de zonas (ZNS, *Zoned Namespaces*) y qué le piden al sistema de archivos?
   Pista: busca «NVMe Zoned Namespaces ZNS Linux».
3. ¿Qué es la amplificación de escritura (*write amplification*) en un SSD y de qué depende?
   Pista: busca «SSD write amplification garbage collection over-provisioning».
4. ¿Qué es un IOMMU y para qué sirve con dispositivos que hacen DMA?
   Pista: busca «IOMMU DMA protection».
5. ¿Cómo hace NVMe sobre redes (*NVMe over Fabrics*) para que un disco remoto parezca local y qué cambia en la latencia?
   Pista: busca «NVMe over Fabrics RDMA TCP Linux».

## Para saber más

### Para saber más

- [Operating Systems: Three Easy Pieces, «I/O Devices»](https://pages.cs.wisc.edu/~remzi/OSTEP/file-devices.pdf) · sondeo, interrupciones y DMA desde el sistema operativo, en inglés
- [Operating Systems: Three Easy Pieces, «Hard Disk Drives»](https://pages.cs.wisc.edu/~remzi/OSTEP/file-disks.pdf) · búsqueda, rotación y planificación de disco, en inglés
- [Operating Systems: Three Easy Pieces, «Flash-based SSDs»](https://pages.cs.wisc.edu/~remzi/OSTEP/file-ssd.pdf) · la FTL, la recolección de basura y el desgaste, en inglés
- [Efficient IO with io_uring](https://kernel.dk/io_uring.pdf) · el documento de diseño de io_uring, por su autor, en inglés

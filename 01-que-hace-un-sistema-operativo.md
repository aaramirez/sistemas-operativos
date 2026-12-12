---
titulo: "Qué hace un sistema operativo"
curso: "Sistemas operativos"
posicion: "Capítulo 01 de 14"
url: https://aaramirez.github.io/sistemas-operativos/01-que-hace-un-sistema-operativo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Qué hace un sistema operativo

*Cada programa que corre en tu equipo cree que tiene el procesador, la memoria y el disco para él solo. No es verdad: son decenas de programas compartiendo una sola máquina. Quien sostiene la ilusión es el sistema operativo. Este capítulo dice qué hace, de dónde viene, cómo se organiza por dentro, cómo nace cuando enciendes el equipo y presenta el sistema de juguete que crecerá en la página durante todo el curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-operativos/01-que-hace-un-sistema-operativo.html.

El material de Computación está en proceso de curado: puede tener errores.

## Tres papeles: máquina abstracta, administrador de recursos y frontera de protección

Abre el administrador de tareas de tu equipo: hay un navegador con veinte pestañas, un editor, un reproductor de música, el antivirus y cientos de procesos más. Todos escriben en el disco, usan la memoria y piden tiempo de procesador, y ninguno se entera de los otros. Eso no lo hace el hardware ni lo hace cada programa por su cuenta. Lo hace un programa especial que corre desde que enciendes el equipo hasta que lo apagas.

> **Imagínalo así.** Piensa en el administrador de un edificio de apartamentos. Cada inquilino vive como si el edificio fuera suyo: abre la llave y sale agua, enciende el interruptor y hay luz, y nunca se preocupa por la tubería que comparte con los demás. Pero detrás hay alguien que reparte: decide cuándo se llena el tanque, a quién se le corta el agua si se acaba y quién entra al cuarto de máquinas. Y hay una portería: ningún inquilino puede abrir la puerta del vecino. El sistema operativo es ese administrador, y tu equipo es el edificio.

Un **sistema operativo** (*operating system*, SO) es el software que administra el hardware de un computador y ofrece a los programas una interfaz común para usarlo. Su parte central es el **núcleo** (*kernel*), el código que corre con todos los privilegios del procesador. Alrededor del núcleo viajan otras piezas que solemos llamar «el sistema operativo» sin serlo del todo: la biblioteca estándar, el intérprete de comandos (*shell*), las utilidades como `ls` y el entorno gráfico. En este curso, «sistema operativo» y «núcleo» casi siempre significan lo mismo; cuando haga falta distinguirlos, lo digo.

El administrador del edificio hace tres cosas distintas, y conviene separarlas porque cada una explica capítulos enteros.

**Máquina abstracta** (*abstract machine*, o ilusionista). El hardware real es incómodo: un disco es una lista de sectores numerados, la memoria (*RAM*, *Random Access Memory*, memoria de acceso aleatorio) es una sola tira de bytes que todos comparten, el procesador es uno por núcleo. El sistema operativo esconde esa realidad detrás de **abstracciones** (*abstractions*) más cómodas: el *proceso* para el procesador, el *espacio de direcciones* para la memoria, el *archivo* para el disco, el *socket* para la red. Un programa escribe en `informe.txt` sin saber en qué sector físico queda.

**Administrador de recursos** (*resource manager*, o árbitro). Los recursos son finitos y hay más demandantes que recursos. Alguien tiene que decidir quién usa el procesador ahora, cuánta memoria recibe cada programa y en qué orden se atienden las lecturas del disco. Esas decisiones son **políticas** (*policies*) y los mecanismos que las ejecutan, como cambiar de un proceso a otro, son **mecanismos** (*mechanisms*). Separarlos es un principio de diseño de todo el curso: el mecanismo es fijo y la política se puede cambiar. Los capítulos 5, 10 y 12 son, en el fondo, tres catálogos de políticas.

**Frontera de protección** (*protection boundary*, o guardia). Si los programas pudieran tocar cualquier cosa, un error en uno tumbaría a todos, y un programa malicioso podría leer las contraseñas de los demás. El procesador ofrece al menos dos **modos** (*modes*): el **modo usuario** (*user mode*), en el que corren las aplicaciones y está prohibido tocar el hardware, y el **modo núcleo** (*kernel mode*, o supervisor), en el que corre el sistema operativo y todo está permitido. El hardware del cambio de modo se explicó en el [capítulo 13 de Arquitectura del computador](https://aaramirez.github.io/arquitectura-del-computador/13-interrupciones-y-privilegios.html); aquí lo usamos.

*Diagrama: **El sistema operativo entre tus programas y el hardware.** De arriba abajo: las aplicaciones, las bibliotecas y utilidades, el núcleo con sus cinco servicios (procesos e hilos, memoria, archivos, dispositivos y red) y el hardware. Una línea punteada separa el modo usuario del modo núcleo; la puerta voluntaria entre ellos es la llamada al sistema (hay otras dos, las excepciones y las interrupciones, que veremos en el [capítulo 2](https://aaramirez.github.io/sistemas-operativos/02-llamadas-al-sistema.html)). A la derecha, los tres papeles: ① máquina abstracta, ② administrador de recursos y ③ frontera de protección.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/01-que-hace-un-sistema-operativo.html#01-diagrama-1))

La tabla siguiente resume qué abstracción construye el sistema para cada recurso y en qué capítulo la desarmamos.

| Recurso real | Abstracción | Capítulo |
|---|---|---|
| Procesador | proceso e hilo | 3 y 4 |
| Tiempo de procesador | rebanada de tiempo | 5 |
| Memoria RAM | espacio de direcciones virtual | 9 y 10 |
| Disco | archivo y directorio | 11 |
| Teclado, disco, red | dispositivo con controlador | 12 |
| Todo lo anterior, aislado | contenedor | 13 |

## Historia en cinco pasos: monitores de lotes, multiprogramación, tiempo compartido (CTSS y Multics), Unix y el computador personal

Cada idea de un sistema operativo nació para arreglar un problema del sistema anterior. Conocer la secuencia ahorra memorizar: casi cada mecanismo del curso aparece donde alguien se topó con la pared.

**Primer paso: monitores de lotes** (*batch monitors*, años 50). Los primeros computadores no tenían sistema operativo: un operador cargaba tu programa, lo ejecutaba y retiraba los resultados. Entre un trabajo y otro, la máquina, carísima, esperaba al operador. La solución fue un pequeño programa residente, el **monitor**, que leía un lote de trabajos en tarjetas perforadas y los corría uno tras otro. Uno de los primeros fue GM-NAA I/O, de 1956, hecho por General Motors y North American Aviation para el IBM 704. Aun así, mientras un trabajo esperaba la lectora de tarjetas o la impresora, el procesador no hacía nada.

**Segundo paso: multiprogramación** (*multiprogramming*, años 60). Si se mantienen varios trabajos en memoria a la vez, cuando uno espera la entrada o la salida, el procesador pasa a otro. El IBM OS/360, de 1964, para la familia System/360, hizo de esto el estándar de los computadores grandes. Aparecen dos necesidades nuevas: **proteger** la memoria de un trabajo de los demás y **decidir** a quién le toca el procesador.

**Tercer paso: tiempo compartido** (*time-sharing*). Si el cambio es lo bastante rápido, cada usuario sentado en una terminal siente que la máquina es suya. **CTSS** (*Compatible Time-Sharing System*, sistema compatible de tiempo compartido), del MIT, se demostró en 1961. **Multics** (*Multiplexed Information and Computing Service*), un proyecto iniciado en 1964 por el MIT, General Electric y Bell Labs, quiso llevar la idea a una escala enorme y de ahí salieron la memoria virtual con segmentos, los anillos de protección y el sistema de archivos jerárquico en forma de árbol. Era tan ambicioso que Bell Labs se retiró del proyecto en 1969.

**Cuarto paso: Unix.** Dos ingenieros de Bell Labs que habían trabajado en Multics, Ken Thompson y Dennis Ritchie, escribieron en 1969 un sistema mucho más pequeño para una minicomputadora PDP-7. En 1973 lo reescribieron casi todo en el lenguaje C, algo inusual entonces, y por eso Unix pudo **portarse** a otros procesadores. Dejó ideas que siguen en uso: los procesos creados con `fork`, el intérprete de comandos como programa común, las tuberías entre programas y la jerarquía de archivos. De Unix descienden BSD (*Berkeley Software Distribution*) y, por herencia de ideas, Linux y macOS. En 1988 el estándar **POSIX** (*Portable Operating System Interface*, interfaz portable de sistemas operativos) fijó su interfaz.

**Quinto paso: el computador personal** (*personal computer*, PC). En los años 70 y 80 llegaron máquinas baratas para un solo usuario: CP/M (1974), MS-DOS (1981, con el IBM PC), el Macintosh (1984) y Windows (1985). Eran sencillos, sin protección entre programas. Con el tiempo recuperaron todo lo que los sistemas grandes ya tenían: Windows NT en 1993 y Linux, que Linus Torvalds anunció en 1991, trajeron memoria virtual, multitarea y protección a los equipos de escritorio. Hoy tu teléfono es, por dentro, un sistema de tiempo compartido con protección: la historia se cerró en círculo.

*Diagrama: **Cinco pasos, cada uno resuelve el problema del anterior.** De izquierda a derecha: monitores de lotes (1950–1960), multiprogramación (años 60), tiempo compartido (1961–1965), Unix (1969–1973) y el computador personal (1974–1991). Cada columna muestra el sistema representativo, la idea y el problema que quedó abierto.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/01-que-hace-un-sistema-operativo.html#01-diagrama-2))

## Las familias de hoy: Unix y Linux, la línea Windows NT, el núcleo XNU de macOS, Android e iOS

Casi cualquier equipo que uses cae en cuatro familias, y conviene saber de cuál es cada una porque las prácticas del curso se hacen en las tres que tienes a mano.

**Unix y Linux.** Linux es **solo un núcleo**, escrito desde 1991 por Linus Torvalds y desarrollado hoy por miles de personas. Lo que se instala (Ubuntu, Debian, Fedora…) es una **distribución** (*distribution*): el núcleo Linux más las herramientas del proyecto GNU (*GNU's Not Unix*), un gestor de paquetes y una configuración. A la rama BSD (FreeBSD, OpenBSD, NetBSD) pertenece otra línea de sistemas, descendiente directa del Unix de Berkeley. Linux domina los servidores y la nube; desde noviembre de 2017 todos los sistemas de la lista TOP500 (el ranking semestral de las 500 supercomputadoras más potentes) lo usan.

**Windows NT.** Windows 95, 98 y Me eran la línea heredera de MS-DOS. La otra línea, **NT** (*New Technology*), diseñada desde 1988 con Dave Cutler al frente, es la que tienen Windows 2000, XP, 7, 10, 11 y todas las ediciones de Server: el archivo del núcleo se llama `ntoskrnl.exe`. NT es un núcleo propietario con interfaces de programación propias: la API (*Application Programming Interface*, interfaz de programación) de Win32.

**XNU en macOS.** XNU (*X is Not Unix*) es el núcleo de macOS, iOS, iPadOS, watchOS y tvOS. Combina el micronúcleo **Mach**, nacido en la Universidad Carnegie Mellon, con una capa BSD que le da la interfaz de Unix y un marco para controladores propio. Su origen es NeXTSTEP, el sistema de la empresa NeXT, que Apple compró en 1997. Con la capa BSD es un sistema compatible con Unix y macOS está certificado como tal.

**Android e iOS.** Android corre sobre un núcleo Linux modificado, con su propia biblioteca estándar y un entorno de ejecución para aplicaciones en Kotlin y Java; cada aplicación se ejecuta como un usuario distinto de Linux. iOS es XNU con otras capas encima. El mismo teléfono tiene además otro procesador, el módem (*baseband processor*), que corre su propio sistema operativo en tiempo real.

| Familia | Núcleo | Estructura | Dónde lo encuentras |
|---|---|---|---|
| Linux | Linux | monolítico (con módulos) | servidores, nube, Android, routers |
| BSD | FreeBSD, OpenBSD | monolítico | servidores, equipos de red |
| Windows | NT | híbrido | escritorio, Server |
| Apple | XNU | híbrido (Mach + BSD) | Mac, iPhone, iPad |

### Práctica (en la terminal): Mira qué núcleo y qué versión corre tu equipo

Vas a preguntarle a tu equipo cómo se llama su núcleo, su versión y su arquitectura. Son comandos de solo lectura.

```
# Windows (PowerShell)
Get-ComputerInfo -Property OsName,OsVersion,OsBuildNumber,OsArchitecture

# macOS y Linux
uname -a
uname -sr
```

1. Compara el resultado con el nombre comercial del sistema (Windows 11, macOS Sonoma, Ubuntu…).
2. En macOS y Linux, `uname -s` da el nombre del núcleo y `uname -r`, su versión. En Windows, `OsVersion` es la versión del núcleo NT (por ejemplo, 10.0.19045), aunque el nombre comercial sea «Windows 10» u otro.

**Qué observar:** que el nombre del núcleo (`Linux`, `Darwin`, NT) y su versión no coinciden con el nombre comercial. En macOS verás `Darwin` y un número de versión propio, porque Darwin es la base abierta de XNU. También la arquitectura (`x86_64`, `arm64`, «64 bits»): el sistema operativo se compila para un conjunto de instrucciones concreto.

## Estructuras del núcleo: monolítico, por capas, micronúcleo (Mach, seL4), híbrido y exokernel

Dentro del núcleo, ¿cuánto código debe correr con todos los privilegios? Esa pregunta tiene cinco respuestas históricas.

**Monolítico** (*monolithic*). Todo el núcleo es un solo programa grande en modo núcleo: planificador, memoria, sistema de archivos, controladores y red comparten un espacio de direcciones y se llaman entre sí como funciones. Es lo más rápido porque no hay fronteras internas. Su riesgo: un error en cualquier controlador puede tumbar el sistema entero. Linux y los BSD son así, aunque Linux permite cargar y descargar partes (los *módulos del núcleo*) sin reiniciar.

**Por capas** (*layered*). El sistema se divide en niveles: cada capa solo usa servicios de la inmediatamente inferior. El primer ejemplo famoso es THE (1968), de Edsger Dijkstra, con seis capas, desde la que reparte el procesador hasta la del operador. Es fácil de verificar, pero es rígido: pocas veces una función encaja limpiamente en un solo nivel. Hoy la idea sobrevive como disciplina de diseño, no como estructura exacta.

**Micronúcleo** (*microkernel*). Se deja en modo núcleo lo mínimo: espacios de direcciones, hilos y paso de mensajes (**IPC**, *Inter-Process Communication*, comunicación entre procesos). El sistema de archivos, la red y los controladores corren como programas normales en modo usuario, los **servidores**. Un servidor que falla se reinicia sin tumbar el sistema. Ejemplos: Mach (1985, Carnegie Mellon), la familia L4, MINIX 3, QNX y **seL4**, el más conocido de los núcleos con una demostración matemática de que su código cumple su especificación. El precio: cada petición cruza la frontera varias veces.

**Híbrido** (*hybrid*). Un micronúcleo al que se le devolvió al núcleo lo que era demasiado lento fuera. Windows NT nació con esa forma y XNU mezcla Mach con BSD en un solo espacio de direcciones. En la práctica se comportan casi como monolíticos con mejor organización.

**Exokernel** (*exokernel*). Idea de MIT (1995): el núcleo solo reparte recursos físicos, de forma segura, y cada aplicación trae su propia biblioteca (*library operating system*, libOS) con las abstracciones que le convengan. Es un diseño de investigación que influyó en los *unikernels* (sistemas que empaquetan una sola aplicación con solo las piezas del sistema que necesita) y en la virtualización.

*Diagrama: **Cinco estructuras de núcleo.** Cada columna tiene una zona de modo usuario arriba y una de modo núcleo abajo. En el monolítico todo está dentro; por capas, dentro y apilado; en el micronúcleo, dentro solo lo mínimo y los servidores afuera; en el híbrido, un micronúcleo con los servicios de rendimiento devueltos al núcleo; en el exokernel, casi nada dentro.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/01-que-hace-un-sistema-operativo.html#01-diagrama-3))

En 1992, Andrew Tanenbaum, el autor de MINIX, publicó que Linux estaba obsoleto por ser monolítico; Torvalds respondió con argumentos de rendimiento y de práctica. Treinta años después, ambas ideas conviven: los servidores usan Linux monolítico y los sistemas críticos de seguridad usan micronúcleos. Para ver el costo concreto, sigue la misma lectura de archivo por dos diseños.

*Diagrama: **La misma lectura en dos diseños.** A la izquierda, el núcleo monolítico: la aplicación hace una llamada al sistema (cruce 1), el núcleo lee el disco y vuelve (cruce 2). A la derecha, el micronúcleo: la aplicación envía un mensaje al servidor de archivos a través del micronúcleo (cruces 1 y 2), el servidor se lo pide al controlador (3 y 4), las respuestas regresan por el mismo camino (5 a 8). Si el bloque está en la caché, el micronúcleo baja a 4 cruces.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/01-que-hace-un-sistema-operativo.html#01-diagrama-6))

> **Laboratorio interactivo: Monolítico frente a micronúcleo: sigue la misma lectura de archivo por los dos diseños y cuenta los cruces de frontera**
>
> Decide si el servicio de archivos y el controlador del disco viven dentro del núcleo o afuera, y si el bloque ya está en la caché. Mira cuántos cruces cuesta la lectura y qué fracción del tiempo se va en cruzar. Sube el costo del cruce de 200 ns a 2 µs, y baja el trabajo a una lectura de caché: mira cuándo el diseño empieza a importar.
>
> Supuestos: la aplicación siempre corre en modo usuario; entre dos componentes de modo usuario el mensaje pasa por el núcleo (2 cruces); trabajo útil: 75 µs si hay que leer un SSD, 1 µs si el bloque está en la caché.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/01-que-hace-un-sistema-operativo.html#01-lab-2

## Qué pasa desde que se enciende el equipo: firmware, UEFI, cargador de arranque y el primer proceso

Al encender el equipo la RAM tiene basura y ningún programa está cargado. El sistema operativo no puede cargarse a sí mismo porque aún no existe. La solución es una **cadena de arranque** (*boot chain*): cada etapa es un programa pequeño que sabe cargar al siguiente, que es más grande y más capaz. Las bases de hardware (vector de reinicio, modo M, arranque seguro) están en el [capítulo 13 de Arquitectura del computador](https://aaramirez.github.io/arquitectura-del-computador/13-interrupciones-y-privilegios.html); aquí seguimos la parte de software, en un PC moderno.

1. **Firmware.** El procesador empieza a ejecutar desde una dirección fija mapeada a una memoria flash de la placa. Hoy ese programa es **UEFI** (*Unified Extensible Firmware Interface*, interfaz de firmware extensible unificada), que sustituyó a la BIOS (*Basic Input/Output System*) de 1981. Inicializa la memoria y los buses, comprueba el hardware y busca dónde está el sistema operativo.
2. **Cargador de arranque** (*boot loader*). UEFI sabe leer sistemas de archivos FAT (*File Allocation Table*, tabla de asignación de archivos), así que busca en la **partición del sistema EFI** (*EFI System Partition*, ESP) un programa con extensión `.efi`: GRUB (*Grand Unified Bootloader*) o systemd-boot en Linux, el Administrador de arranque de Windows, o el cargador de Apple. Su trabajo: elegir qué sistema arrancar, cargar la imagen del núcleo y, a menudo, un pequeño sistema de archivos temporal (*initramfs*) con los controladores necesarios para encontrar el disco real.
3. **Núcleo.** El cargador salta al núcleo. Este inicializa la memoria, los procesadores, las interrupciones y los controladores, monta el sistema de archivos raíz y arranca el primer proceso.
4. **Primer proceso.** En Linux es `init` o `systemd`, con identificador de proceso (**PID**, *Process Identifier*) 1, que arranca los servicios y las sesiones. En macOS es `launchd`, también PID 1. En Windows el núcleo crea un proceso `System` (PID 4) y su primer proceso de usuario es `smss.exe`, el administrador de sesiones, que lanza el inicio de sesión. **Todo proceso del equipo desciende de ese primero**: lo veremos en el capítulo 3.

Con **arranque seguro** (*secure boot*) cada etapa verifica la firma digital de la siguiente antes de saltar a ella; el tema vuelve en el capítulo 14, «Seguridad del sistema». En el tiempo: unos segundos, la mayoría esperando al disco y a los controladores.

La figura siguiente usa nombres que el [capítulo 2](https://aaramirez.github.io/sistemas-operativos/02-llamadas-al-sistema.html) explica con calma; por ahora basta esto. Los **modos** son tres niveles de privilegio: M (*machine*, máquina, el del firmware), S (*supervisor*, el del núcleo) y U (*user*, usuario, el de los programas). `stvec` es el registro donde el núcleo anota adónde saltar cuando algo lo llama, y `mret` y `sret` son las instrucciones que bajan de privilegio, de M a S y de S a U. La **ROM** (*Read-Only Memory*, memoria de solo lectura) guarda el primer programa, y un **marco** (*frame*) es un bloque de 4 KiB de la RAM.

*Diagrama: **El arranque del sistema de juguete.** Cuatro participantes: el firmware en modo M, el cargador y el núcleo en modo S, y la consola en modo U. ① El procesador salta a la ROM de reinicio. ② El firmware inicializa la RAM y la consola y baja a modo S con `mret` para saltar al cargador. ③ El cargador lee el núcleo a los marcos 0 y 1 y ④ salta a él. ⑤ El núcleo configura `stvec` y su tabla de llamadas. ⑥ Carga la consola en el marco 2 y ejecuta `sret`. ⑦ La consola le pide al núcleo que escriba el indicador y que le dé una tecla. A la derecha, las fases: modo M, modo S y modo U.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/01-que-hace-un-sistema-operativo.html#01-diagrama-4))

> **Laboratorio interactivo: Arranque animado: firmware, cargador, núcleo y primer proceso, con lo que hay en memoria en cada paso**
>
> Avanza paso a paso desde el equipo apagado hasta que la consola corre el programa de la lista. Mira qué marcos de la RAM se llenan, en qué modo está el procesador y quién ejecuta. Activa el arranque seguro y altera un byte del núcleo: mira quién detiene el arranque y qué pasa si el arranque seguro está apagado.
>
> RAM de 64 KiB en 16 marcos de 4 KiB (de arriba a abajo y de izquierda a derecha, del marco 0 al 15). La ROM de reinicio y el disco están fuera de la RAM. Las rayas indican basura: contenido sin inicializar. Un marco es un bloque de 4 KiB de la RAM. Modo M es el del firmware, S el del núcleo y U el de los programas; sret y mret son las instrucciones que bajan de privilegio. El capítulo 2 los explica con calma.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/01-que-hace-un-sistema-operativo.html#01-lab-1

### Práctica (en la terminal): Lista los procesos que existen apenas arranca el equipo

Vas a mirar los primeros procesos de la lista y quién es padre de quién. Son comandos de solo lectura.

```
# Windows (PowerShell)
Get-Process | Sort-Object Id | Select-Object -First 10 Id,ProcessName
Get-CimInstance Win32_Process | Sort-Object ProcessId | Select-Object -First 8 ProcessId,ParentProcessId,Name

# macOS
ps -ax | head
ps -ax -o pid,ppid,command | head

# Linux
ps -ef | head
```

1. Busca el proceso con el identificador más bajo. En Linux y macOS suele ser el 1 (`systemd`, `init` o `launchd`). En Windows verás `Idle` (0) y `System` (4).
2. Mira la columna del padre (`PPID` o `ParentProcessId`) de cada uno.

**Qué observar:** quién es el padre de quién: casi todos los procesos de Linux y macOS tienen como ancestro el PID 1. En Windows `System` tiene padre 0, y `smss.exe` (el primer proceso de usuario) cuelga de él. Si eres curioso, fíjate cuántos de esos procesos son del propio sistema y no tuyos.

## El sistema operativo de juguete del curso: un cargador, una consola y nada más

Para ver cada mecanismo por dentro, el curso construye **el sistema de juguete**: un sistema operativo mínimo que corre sobre **el computador del curso** de Arquitectura, ese procesador RV32I que sumaba la lista [3, 7, 1, 9, 5]. Lo ampliamos a **64 KiB de memoria física**, es decir, **16 marcos de 4 KiB**, y le damos dos modos de privilegio para los programas: **usuario** (U) y **supervisor** (S). El firmware ocupa el modo M, como en una máquina real, pero solo en el arranque.

En este capítulo el juguete es lo mínimo posible:

- Un **cargador** en la ROM, que lee del disco la imagen del núcleo y la copia a los marcos 0 y 1.
- Un **núcleo** de 8 KiB que, por ahora, solo sabe poner la consola en memoria, ceder el control y atender dos pedidos provisionales de la consola: darle una tecla y escribir en la pantalla. Solo el núcleo toca el teclado y la pantalla.
- Una **consola** en el marco 2, que pide una tecla al núcleo con una rutina provisional (el núcleo es quien lee los registros ESTADO, en 0x1000_0000, y DATO, en 0x1000_0004, del teclado del curso, porque en modo U está prohibido tocar un dispositivo), entiende una sola orden, `lista`, y pide al núcleo que escriba el resultado.
- El programa de la lista, en el marco 3, que al terminar deja 25 en `a2`.

No hay procesos, ni llamadas al sistema formales, ni planificador: la consola pide el programa al núcleo con esas mismas rutinas provisionales, y el capítulo 2 las reemplaza por la tabla de llamadas, con `read` y `write`. Cada capítulo agrega una pieza, hasta tener, en el capítulo 14, un sistema con procesos, hilos, planificador, cerrojos, semáforos, memoria virtual, archivos, teclado, contenedores y permisos.

*Diagrama: **El sistema de juguete en el capítulo 1.** A la izquierda, el computador del curso ampliado: procesador, ROM de arranque, disco, teclado y pantalla, y la RAM de 64 KiB. A la derecha, el mapa de los 16 marcos de 4 KiB: núcleo en 0 y 1 (0x0000 a 0x1FFF), consola en el 2 (0x2000), el programa de la lista en el 3 (0x3000) y los marcos 4 a 15 libres.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/01-que-hace-un-sistema-operativo.html#01-diagrama-5))

| Cap. | Pieza que gana el sistema de juguete |
|---|---|
| 1 | cargador y consola (nada más) |
| 2 | tabla de llamadas al sistema |
| 3 | procesos (bloque de control, tabla de procesos, `fork`, `exec`, `wait`) |
| 4 | hilos |
| 5 | planificador (Round Robin, cuanto de 2 ms) |
| 6 | cerrojos, sobre la instrucción atómica `amoswap.w` |
| 7 | semáforos |
| 9 | tabla de páginas |
| 10 | paginación bajo demanda y reemplazo con el reloj |
| 11 | disco y sistema de archivos |
| 12 | controlador del teclado, con interrupción |
| 13 | contenedores |
| 14 | usuarios y permisos |

> **Un caso real.** El 19 de julio de 2024, millones de equipos con Windows se quedaron en una pantalla azul al reiniciar. Microsoft estimó unos 8,5 millones de equipos afectados. La causa no fue Windows: fue la actualización de un archivo de configuración de un producto de seguridad cuyo controlador corre **en modo núcleo**. El controlador leyó mal ese archivo, accedió a una dirección de memoria que no debía y, como no hay frontera entre el controlador y el resto del núcleo, el sistema entero se detuvo. Es el riesgo del diseño monolítico o híbrido en una sola imagen: el código que corre con todos los privilegios no tiene red de seguridad. En un micronúcleo, ese controlador habría sido un servidor en modo usuario y se habría reiniciado sin tumbar el equipo.

> **En la práctica.** **Los sistemas operativos que no ves.** Un teléfono no tiene un sistema operativo, tiene varios: el sistema de aplicaciones (Android o iOS), el del módem celular, el del chip de seguridad y los de la cámara y el sensor de huellas. Cada procesador pequeño ejecuta su propio firmware, a veces con un sistema operativo en tiempo real. Los equipos de red de un operador, desde un router hasta una OLT (*Optical Line Terminal*, terminal de línea óptica), también corren un sistema operativo (casi siempre Linux). Cuando algo falla «en el equipo», conviene preguntar en cuál de ellos.

## La idea clave

El sistema operativo convierte un **hardware compartido y frágil** en **máquinas abstractas privadas y protegidas**. Lo hace con tres papeles a la vez: **abstrae** (procesos, memoria virtual, archivos), **reparte** (decide con políticas quién usa cada recurso) y **protege** (el modo núcleo y el modo usuario separan lo que cada programa puede tocar). Su estructura interna es una decisión de diseño: cuanto más vive dentro del núcleo, más rápido, y cuanto menos, más aislado. Y todo empieza con una cadena de arranque que baja el privilegio etapa por etapa hasta el primer proceso, del que descienden todos los demás.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre un mecanismo y una política?**
  Respuesta: Un mecanismo es cómo se hace algo (por ejemplo, cambiar de un proceso a otro) y es fijo; una política decide qué hacer (a qué proceso le toca ahora) y se puede cambiar sin tocar el mecanismo.
- **¿Por qué se inventó la multiprogramación?**
  Respuesta: Porque en los monitores de lotes el procesador esperaba la entrada y la salida sin hacer nada; con varios trabajos en memoria, mientras uno espera, corre otro.
- **¿Qué es Linux: un sistema operativo o un núcleo?**
  Respuesta: Es solo un núcleo; el sistema que se instala (una distribución) agrega las herramientas de GNU, un gestor de paquetes y la configuración.
- **¿Cuántos cruces de la frontera cuesta una lectura de archivo con el bloque en disco en un núcleo monolítico y en un micronúcleo con servidores de archivos y de disco en modo usuario?**
  Respuesta: Dos en el monolítico (entrar y salir) y ocho en el micronúcleo (cuatro mensajes, cada uno entra al núcleo y sale hacia el destinatario).
- **¿Qué impide el arranque seguro y en qué etapa?**
  Respuesta: Impide ejecutar una etapa de arranque alterada: cada etapa verifica la firma de la siguiente, y si no coincide, el arranque se detiene antes de saltar a ella.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué hacen `pivot_root` o `switch_root` al final del *initramfs* y por qué el sistema no puede simplemente montar el disco real encima del temporal?
   Pista: busca «switch_root initramfs pivot_root».
2. ¿Qué es el *Management Engine* de Intel o el *Secure Enclave* de Apple, y qué sistema operativo corre en ellos?
   Pista: busca «Intel Management Engine MINIX».
3. ¿Qué es un puerto de Mach y por qué el IPC de XNU se basa en ellos?
   Pista: busca «Mach ports XNU IPC».
4. ¿Qué es un *unikernel* y en qué se parece a un exokernel?
   Pista: busca «unikernel MirageOS library operating system».
5. ¿Qué cambió en el arranque de un PC al pasar de la BIOS con MBR (*Master Boot Record*) a UEFI con GPT (*GUID Partition Table*)?
   Pista: busca «MBR GPT UEFI BIOS boot differences».

## Para saber más

### Para saber más

- [Operating Systems: Three Easy Pieces, «Introduction»](https://pages.cs.wisc.edu/~remzi/OSTEP/intro.pdf) · virtualización, concurrencia y persistencia como los tres temas de un sistema operativo, en inglés
- [Dennis Ritchie, «The Evolution of the Unix Time-sharing System»](https://www.nokia.com/bell-labs/about/dennis-m-ritchie/hist.html) · la historia de Unix contada por uno de sus autores, en inglés
- [Multicians.org](https://multicians.org/) · historia, documentos y personas de Multics, en inglés
- [Engler, Kaashoek y O'Toole, «Exokernel» (1995)](https://pdos.csail.mit.edu/6.828/2008/readings/engler95exokernel.pdf) · el artículo que propuso el exokernel, en inglés
- [seL4](https://sel4.systems/) · el micronúcleo con demostración formal, en inglés
- [Especificaciones de UEFI](https://uefi.org/specifications) · cómo es el firmware moderno, en inglés

# Sistemas operativos

> Qué hace el núcleo entre tus programas y el hardware: procesos e hilos, planificación, sincronización, interbloqueos, memoria virtual, sistemas de archivos, entrada y salida, virtualización y contenedores, con un sistema operativo de juguete que crece en la página.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/sistemas-operativos/

---

# Tabla de contenido

*Los 14 capítulos con sus secciones, sus laboratorios y sus prácticas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-operativos/temario.html.

El material de Computación está en proceso de curado: puede tener errores.

## Parte 1 · El núcleo y sus fronteras

Qué es el sistema operativo, dónde termina tu programa y empieza el núcleo, y cómo nacen los procesos y los hilos.

### 01. Qué hace un sistema operativo

Un ilusionista y un árbitro: abstrae el hardware, reparte los recursos y protege a unos programas de otros.

- Tres papeles: máquina abstracta, administrador de recursos y frontera de protección
- Historia en cinco pasos: monitores de lotes, multiprogramación, tiempo compartido (CTSS y Multics), Unix y el computador personal
- Las familias de hoy: Unix y Linux, la línea Windows NT, el núcleo XNU de macOS, Android e iOS
- Estructuras del núcleo: monolítico, por capas, micronúcleo (Mach, seL4), híbrido y exokernel
- Qué pasa desde que se enciende el equipo: firmware, UEFI, cargador de arranque y el primer proceso
- El sistema operativo de juguete del curso: un cargador, una consola y nada más

**Laboratorios**

- Arranque animado: firmware, cargador, núcleo y primer proceso, con lo que hay en memoria en cada paso
- Monolítico frente a micronúcleo: sigue la misma lectura de archivo por los dos diseños y cuenta los cruces de frontera

**Prácticas**

- Mira qué núcleo y qué versión corre tu equipo: `uname -a` en Linux y macOS, `Get-ComputerInfo` en PowerShell. Qué observar: el nombre del núcleo, la arquitectura y que no coincide con el nombre comercial del sistema
- Lista los procesos que existen apenas arranca el equipo: `ps -ef | head` en Linux, `ps -ax | head` en macOS, `Get-Process` en Windows. Qué observar: cuál tiene el identificador 1 (o 4 en Windows) y quién es padre de quién

**La idea clave:** El sistema operativo convierte un hardware compartido y frágil en máquinas abstractas privadas y protegidas.

### 02. Llamadas al sistema: cruzar la frontera

Modo usuario y modo núcleo, trampas e interrupciones, y la interfaz POSIX y Win32 por la que pasa todo.

- Dos modos del procesador y por qué uno no puede saltar al otro (el hardware está en Arquitectura del computador)
- Trampas, excepciones e interrupciones: tres maneras de entrar al núcleo
- Una llamada al sistema paso a paso: número, registros, instrucción `syscall` y regreso
- La biblioteca estándar como intermediaria: `printf` termina en `write`
- POSIX y la API de Win32: dos contratos con las mismas ideas
- El costo de cruzar: cambios de modo, vDSO y llamadas por lotes
- El sistema operativo de juguete gana su tabla de llamadas al sistema

**Laboratorios**

- Un `printf` en cámara lenta: de la biblioteca a la instrucción `syscall`, el despachador del núcleo y el controlador de la consola
- Contador de cruces: elige escribir byte por byte o en bloques y mira cuántas llamadas y cuánto tiempo cuesta cada opción

**Prácticas**

- Traza las llamadas al sistema de un comando sencillo: `strace -c ls` en Linux, `sudo dtruss ls` en macOS (requiere permisos) o Process Monitor en Windows. Qué observar: cuántas llamadas hace un programa que parece trivial y cuáles se repiten

**La idea clave:** Todo lo que un programa hace fuera de su memoria pasa por una llamada al sistema, y cada cruce tiene un precio.

### 03. Procesos: un programa en ejecución

El bloque de control, los estados, `fork`, `exec` y `wait`, las señales y el árbol de procesos.

- Programa frente a proceso: código en disco y ejecución en memoria
- El espacio de direcciones: texto, datos, montículo y pila
- El bloque de control del proceso (PCB) y la tabla de procesos
- El diagrama de estados: nuevo, listo, en ejecución, bloqueado y terminado
- Crear procesos en Unix: `fork`, `exec` y `wait`, y en Windows: `CreateProcess`
- Procesos huérfanos y zombis
- Señales y comunicación entre procesos: tuberías, memoria compartida y *sockets* locales
- Cambio de contexto: qué se guarda y qué se restaura

**Laboratorios**

- Simulador de `fork`: ejecuta un programa con dos o tres `fork` y mira crecer el árbol de procesos y lo que imprime cada uno
- El diagrama de estados en vivo: lanza procesos en el sistema de juguete, bloquéalos en una lectura de disco y mira cómo viajan entre colas

**Prácticas**

- Mira el árbol de procesos de tu sesión: `pstree -p` en Linux, `ps -o pid,ppid,command` en macOS, `Get-CimInstance Win32_Process | Select ProcessId,ParentProcessId,Name` en PowerShell. Qué observar: qué proceso es el padre de tu terminal y de qué cuelga a su vez
- Lee el estado de un proceso por dentro: `cat /proc/self/status` en Linux. Qué observar: el estado, el uso de memoria y los cambios de contexto voluntarios e involuntarios

**La idea clave:** Un proceso es la unidad de aislamiento: su propio espacio de direcciones, su estado guardado en un PCB y una vida que el núcleo administra.

### 04. Hilos: varias ejecuciones en un mismo proceso

Qué comparten y qué no los hilos, hilos de usuario y de núcleo, y los modelos 1:1 y N:M.

- Por qué hilos: concurrencia sin pagar un proceso entero
- Qué comparten (código, montículo, archivos) y qué es propio (pila, registros)
- Hilos de núcleo y de usuario; los modelos 1:1, N:1 y N:M
- pthreads y los hilos de Windows
- Hilos ligeros de hoy: las *goroutines* y los hilos virtuales de Java vistos desde el núcleo (los modelos de concurrencia de las aplicaciones están en Backend y APIs)
- El hilo en Linux como un proceso que comparte: `clone`
- El problema que queda abierto: dos hilos tocan el mismo dato

**Laboratorios**

- Mapa de memoria de un proceso con tres hilos: tres pilas, un montículo y el mismo código
- Modelos 1:1 y N:M: bloquea un hilo de usuario en una lectura y mira si los demás siguen corriendo

**Prácticas**

- Cuenta los hilos de un navegador o un editor abierto: `ps -eLf | grep <nombre>` en Linux, `ps -M <pid>` en macOS, `(Get-Process <nombre>).Threads.Count` en PowerShell. Qué observar: cuántos hilos tiene un programa que parece hacer una sola cosa

**La idea clave:** Los hilos comparten todo menos la pila y los registros: más baratos que los procesos y, por lo mismo, más peligrosos.

## Parte 2 · Compartir el procesador y coordinarse

Muchos hilos, pocos núcleos: quién corre ahora, cómo se protege lo compartido y qué pasa cuando todos se esperan.

### 05. Planificación de la CPU

FCFS, SJF, Round Robin, prioridades y colas multinivel, hasta el planificador de Linux y el de Windows.

- Qué se mide: tiempo de retorno, de espera, de respuesta, rendimiento y equidad
- FCFS y el efecto convoy
- SJF y SRTF: óptimos para el tiempo de espera, imposibles sin adivinar el futuro
- Round Robin y el tamaño del cuanto
- Prioridades, inanición y envejecimiento
- La cola multinivel con retroalimentación (MLFQ): aprender del comportamiento del proceso
- Planificadores reales: CFS y EEVDF en Linux, prioridades dinámicas en Windows
- Varios núcleos: afinidad, colas por núcleo y balanceo de carga (el tiempo real estricto está en Sistemas embebidos e IoT)

**Laboratorios**

- Simulador de planificación: carga procesos con su llegada y su ráfaga, elige el algoritmo y mira el diagrama de Gantt y los tiempos promedio
- Mueve el cuanto de Round Robin de 1 a 100 ms y mira cómo cambian la respuesta y el costo de los cambios de contexto
- MLFQ en acción: un proceso interactivo y uno de cálculo compiten, y mira cómo el planificador los separa

**Prácticas**

- Lanza un cálculo largo con distinta prioridad: `nice -n 19` en Linux y macOS, `Start-Process -Priority` o el Administrador de tareas en Windows, y mira la CPU con `top`. Qué observar: cuánto tiempo recibe cada proceso cuando compiten y cuando no

**La idea clave:** No hay un planificador óptimo para todo: cada algoritmo elige qué métrica sacrificar.

### 06. Condiciones de carrera y cerrojos

La sección crítica, el algoritmo de Peterson, las instrucciones atómicas y cómo se construye un cerrojo.

- Una condición de carrera: `contador++` no es una instrucción
- El problema de la sección crítica: exclusión mutua, progreso y espera acotada
- Soluciones solo con software: el algoritmo de Peterson y por qué falla en procesadores modernos
- Ayuda del hardware: *test-and-set*, intercambio y *compare-and-swap*
- Cerrojos de espera activa (*spinlocks*) frente a cerrojos que duermen
- El *futex* de Linux: rápido cuando no hay disputa
- Cuánto cuesta un cerrojo y cuándo usar operaciones atómicas (los modelos de memoria a fondo están en Computación paralela y GPU)

**Laboratorios**

- Carrera visible: dos hilos incrementan un contador mil veces, intercala sus instrucciones paso a paso y encuentra el resultado incorrecto
- El algoritmo de Peterson animado, primero con memoria secuencial y luego con reordenamiento, y el momento en que falla

**Prácticas**

- Compila y corre un programa de dos hilos que incrementan un contador sin cerrojo y con cerrojo (C con pthreads o Python con `threading`). Qué observar: el resultado sin cerrojo cambia de una corrida a otra; con cerrojo es correcto, pero más lento

**La idea clave:** La exclusión mutua necesita una instrucción atómica del hardware; todo cerrojo se construye sobre ella.

### 07. Semáforos, monitores y los problemas clásicos

Los semáforos de Dijkstra, las variables de condición y el productor-consumidor, lectores-escritores y los filósofos.

- Semáforos de Dijkstra: `P` y `V`, binarios y contadores
- Productor-consumidor con un búfer acotado
- Lectores y escritores: a quién se le da preferencia
- La cena de los filósofos
- Monitores y variables de condición: semántica de Hoare y de Mesa
- Por qué se espera en un `while` y no en un `if`
- Barreras y otras primitivas; el sistema de juguete gana sus semáforos

**Laboratorios**

- Productor-consumidor: cambia el tamaño del búfer y la velocidad de cada lado, y mira quién se bloquea
- La cena de los filósofos: prueba estrategias (orden global, camarero, uno zurdo) y mira cuáles se trancan

**La idea clave:** Coordinar es esperar una condición sin consumir CPU: semáforos y variables de condición son las dos formas clásicas.

### 08. Interbloqueos

Las cuatro condiciones de Coffman, el grafo de asignación, el algoritmo del banquero y la inversión de prioridad.

- Un interbloqueo en la vida real: el cruce de cuatro esquinas
- Las cuatro condiciones de Coffman
- El grafo de asignación de recursos y los ciclos
- Prevenir: romper una condición, con el orden global de cerrojos como la más usada
- Evitar: estados seguros y el algoritmo del banquero
- Detectar y recuperar: matar, revertir o ignorar (el algoritmo del avestruz)
- *Livelock*, inanición e inversión de prioridad (el caso de la Mars Pathfinder, la herencia y el techo de prioridad están en Sistemas embebidos)

**Laboratorios**

- Grafo de asignación interactivo: pide y libera recursos, y el simulador marca el ciclo cuando aparece
- El algoritmo del banquero paso a paso: decide si conceder una petición y mira si el estado sigue siendo seguro

**La idea clave:** Un interbloqueo exige cuatro condiciones a la vez; basta con romper una, y el orden global de cerrojos es la más barata.

## Parte 3 · Memoria, archivos y dispositivos

Cómo el núcleo le da a cada proceso una memoria privada más grande que la real, guarda datos que sobreviven al apagado y habla con los dispositivos.

### 09. Memoria virtual y paginación

Direcciones virtuales y físicas, páginas y marcos, tablas de varios niveles y la TLB.

- El problema: varios procesos, una sola memoria física
- Registros base y límite, segmentación y fragmentación externa
- Paginación: páginas, marcos y la traducción de direcciones
- Tablas de páginas de varios niveles en x86-64 y ARM
- La TLB: una caché de traducciones (el hardware de la caché está en Arquitectura del computador)
- Bits de protección, páginas compartidas y bibliotecas dinámicas
- Páginas grandes y tablas invertidas
- El sistema de juguete gana su tabla de páginas

**Laboratorios**

- Traductor de direcciones: escribe una dirección virtual y sigue los niveles de la tabla hasta el marco físico
- La TLB en vivo: recorre un arreglo por filas y por columnas y mira la tasa de aciertos

**Prácticas**

- Mira el mapa de memoria de un proceso: `cat /proc/self/maps` en Linux, `vmmap <pid>` en macOS, VMMap de Sysinternals en Windows. Qué observar: dónde están el código, el montículo, la pila y las bibliotecas compartidas, y sus permisos

**La idea clave:** Cada proceso ve una memoria privada y contigua; el núcleo y la MMU la traducen página por página.

### 10. Fallos de página y reemplazo

Cargar solo lo que se usa: fallos de página, FIFO, el óptimo de Bélády, LRU, el reloj y la hiperpaginación.

- Paginación bajo demanda: la página llega cuando se toca
- Un fallo de página paso a paso
- Reemplazo: FIFO, el algoritmo óptimo de Bélády y LRU
- La anomalía de Bélády: más marcos, más fallos
- El algoritmo del reloj y sus variantes en sistemas reales
- El conjunto de trabajo, la hiperpaginación (*thrashing*) y el área de intercambio
- *Copy-on-write*: por qué `fork` es barato
- Archivos mapeados en memoria con `mmap`

**Laboratorios**

- Simulador de reemplazo: escribe una secuencia de referencias, elige el algoritmo y el número de marcos, y cuenta los fallos
- Busca la anomalía de Bélády: con FIFO, sube de 3 a 4 marcos y mira subir los fallos
- Hiperpaginación: agrega procesos hasta que la CPU se queda esperando al disco

**Prácticas**

- Cuenta los fallos de página de un comando: `/usr/bin/time -v` en Linux, `/usr/bin/time -l` en macOS, la columna de fallos de página en el Administrador de tareas de Windows. Qué observar: la diferencia entre fallos menores y mayores la segunda vez que corres el mismo programa

**La idea clave:** La memoria física es una caché de la memoria virtual; LRU aproximado con el reloj es lo que usan los sistemas reales.

### 11. Sistemas de archivos

Archivos, directorios e inodos, asignación de bloques, *journaling* y *copy-on-write*, de FAT a ext4, NTFS, APFS y ZFS.

- La abstracción: archivos, directorios, rutas y descriptores
- Asignación contigua, enlazada (FAT) e indexada (inodos)
- El inodo de Unix: bloques directos e indirectos, enlaces duros y simbólicos
- Espacio libre: mapas de bits y extensiones
- Consistencia ante un apagón: `fsck`, *journaling* y *copy-on-write*
- Un recorrido por ext4, NTFS, APFS, ZFS y Btrfs
- La caché de páginas, `fsync` y por qué escribir no es guardar
- El sistema de archivos virtual (VFS) y el sistema de juguete gana su disco

**Laboratorios**

- Un disco de 64 bloques: crea, crece y borra archivos con asignación contigua, enlazada e indexada, y mira la fragmentación
- Apagón en medio de una escritura, con y sin *journaling*: qué encuentra el sistema al volver
- Recorre un inodo: abre una ruta y sigue los bloques hasta el byte que buscas

**Prácticas**

- Mira el inodo y los enlaces de un archivo: `stat` y `ls -li` en Linux y macOS, `fsutil file queryfileid` en Windows. Qué observar: que un enlace duro comparte el número de inodo y el simbólico no
- Mira los sistemas de archivos montados: `df -T` en Linux, `mount` en macOS, `Get-Volume` en PowerShell. Qué observar: qué tipo usa cada volumen y cuántos son sistemas virtuales que no están en ningún disco

**La idea clave:** Un sistema de archivos es una estructura de datos en disco que debe sobrevivir a un corte de luz en cualquier instante.

### 12. Entrada y salida y los controladores

Sondeo, interrupciones y DMA, controladores, planificación de disco, SSD y NVMe, y la E/S asíncrona.

- El zoológico de dispositivos: de bloques, de caracteres y de red
- Tres maneras de hablar con un dispositivo: sondeo, interrupciones y DMA
- Controladores: la mayor parte del código del núcleo y la mayor fuente de fallas
- Planificación de disco: FCFS, SSTF, SCAN y C-SCAN, y por qué casi sobran con los SSD
- SSD y NVMe: colas paralelas, nivelación de desgaste y TRIM
- E/S bloqueante, no bloqueante y asíncrona: `select`, `epoll`, `kqueue`, IOCP e `io_uring` (los *event loops* de las aplicaciones están en Backend y APIs)
- Búferes, cachés y el camino completo de un `read`

**Laboratorios**

- Brazo del disco: elige el algoritmo de planificación y mira el recorrido de la cabeza sobre una cola de peticiones
- Sondeo frente a interrupciones frente a DMA: mueve la velocidad del dispositivo y mira cuánta CPU se gasta en cada caso

**Prácticas**

- Mira la actividad de disco en vivo: `iostat -x 1` en Linux, `iostat 1` en macOS, el Monitor de recursos en Windows. Qué observar: cómo cambian las operaciones por segundo y la espera al copiar un archivo grande
- Lista los dispositivos y sus controladores: `lsblk` y `lsmod` en Linux, `system_profiler SPStorageDataType` en macOS, `Get-PnpDevice` en PowerShell. Qué observar: cuántos controladores cargó el sistema para hardware que no sabías que tenías

**La idea clave:** El procesador no espera al dispositivo: delega con DMA y se entera por una interrupción.

## Parte 4 · Aislar y proteger

Del proceso a la máquina virtual y al contenedor: cómo el sistema operativo encierra programas y se defiende de ellos.

### 13. Virtualización y contenedores por dentro

Hipervisores, el teorema de Popek y Goldberg, y los contenedores como procesos con *namespaces* y *cgroups*.

- Virtualizar es engañar a un sistema operativo entero
- Los requisitos de Popek y Goldberg y por qué los procesadores de Intel y AMD no los cumplían
- Traducción binaria, paravirtualización y el soporte del hardware (VT-x, AMD-V, tablas de páginas anidadas)
- Hipervisores tipo 1 y tipo 2: KVM, Hyper-V, Xen, VMware
- Contenedores: un proceso con *namespaces*, *cgroups* y un sistema de archivos por capas
- Lo que comparte un contenedor con el anfitrión y por qué aísla menos que una máquina virtual
- Puntos intermedios: gVisor, Firecracker y las microVM
- El sistema de juguete gana sus contenedores (usar Docker y Kubernetes está en DevOps)

**Laboratorios**

- Pila de capas: compara una máquina virtual y un contenedor y mira qué capa ve cada llamada al sistema
- Arma un contenedor a mano en el simulador: activa un *namespace* a la vez (PID, red, montajes, usuarios) y mira qué deja de ver el proceso
- Un *cgroup* de memoria: baja el límite y mira cuándo el núcleo mata al proceso

**Prácticas**

- Mira los *namespaces* y el *cgroup* de tu propia terminal: `ls -l /proc/self/ns` y `cat /proc/self/cgroup` en Linux (en macOS y Windows, dentro de una máquina virtual Linux o de WSL). Qué observar: los identificadores de cada *namespace*; dentro de un contenedor cambian
- Comprueba si tu procesador soporta virtualización: `grep -E 'vmx|svm' /proc/cpuinfo` en Linux, `sysctl kern.hv_support` en macOS, `systeminfo` en Windows. Qué observar: la línea que indica el soporte de virtualización por hardware

**La idea clave:** Una máquina virtual virtualiza el hardware; un contenedor virtualiza la vista que el núcleo le da a un proceso.

### 14. Protección y seguridad del sistema operativo

Usuarios, permisos y listas de control, capacidades, ASLR, DEP, *sandboxing* y arranque seguro.

- Protección frente a seguridad: el mecanismo y la política
- La matriz de acceso: listas de control (ACL) y capacidades
- Usuarios, grupos y permisos en Unix, `setuid` y el principio de menor privilegio
- El modelo de Windows: identificadores de seguridad, tokens y niveles de integridad
- Defensas de memoria: ASLR, DEP o NX, canarios de pila (cómo se explotan está en Seguridad informática)
- *Sandboxing*: seccomp, AppArmor, SELinux y el aislamiento de las apps móviles
- Arranque seguro, TPM y la cadena de confianza
- Núcleos verificados: seL4 y lo que significa demostrar un sistema operativo

**Laboratorios**

- Matriz de acceso interactiva: asigna permisos a usuarios y archivos, y mírala convertida en ACL y en capacidades
- ASLR en acción: corre el mismo programa varias veces en el simulador y mira cómo cambian las direcciones, y qué pasa con un salto fijo

**Prácticas**

- Revisa permisos y propietarios: `ls -l` e `id` en Linux y macOS, `Get-Acl` y `whoami /groups` en PowerShell. Qué observar: qué archivos del sistema puedes leer pero no escribir, y a qué grupos perteneces
- Comprueba que ASLR está activo: corre dos veces `cat /proc/self/maps | grep stack` en Linux. Qué observar: la dirección de la pila cambia en cada ejecución

**La idea clave:** El núcleo da a cada programa solo los permisos que necesita y pone barreras para cuando algo falla.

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

---

# Llamadas al sistema: cruzar la frontera

*Un programa de una sola línea, `print("hola")`, termina pidiéndole algo al núcleo: el programa no puede tocar la pantalla, solo puede pedirla. Este capítulo sigue ese pedido de punta a punta: los dos modos del procesador, las tres puertas por las que se entra al núcleo, la instrucción `ecall` y su regreso, el trabajo que hace la biblioteca estándar en el medio, y el precio de cada cruce. Al final, el sistema de juguete gana su tabla de llamadas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-operativos/02-llamadas-al-sistema.html.

El material de Computación está en proceso de curado: puede tener errores.

## Dos modos del procesador y por qué uno no puede saltar al otro (el hardware está en Arquitectura del computador)

En el [capítulo anterior](https://aaramirez.github.io/sistemas-operativos/01-que-hace-un-sistema-operativo.html) el sistema operativo era un árbitro, y un árbitro solo sirve si los jugadores no pueden quitarle el silbato. El hardware se lo asegura con dos **modos de privilegio** (*privilege modes*). Cómo los hace cumplir el procesador (registros de control, protección de memoria y traducción de direcciones) está en el capítulo [Entrada y salida, interrupciones y privilegios](https://aaramirez.github.io/arquitectura-del-computador/13-interrupciones-y-privilegios.html) de Arquitectura del computador; aquí solo importa lo que el sistema operativo hace con ellos.

> **Imagínalo así.** Piensa en un banco. Los clientes esperan del lado público del mostrador y pueden pedir cosas: un retiro, un saldo, un cambio de billetes. Detrás del mostrador está la bóveda, y solo entra el personal. El cliente no puede saltar el mostrador, pero tampoco necesita hacerlo: llena una boleta, la entrega por la ventanilla y espera a que alguien con llave haga el trabajo y le devuelva el resultado. La ventanilla es la única puerta y siempre abre hacia el mismo lado: la boleta va hacia adentro, el resultado vuelve hacia afuera. Una llamada al sistema es esa boleta.

En el computador del curso, cada nivel tiene su papel:

- El **modo usuario** o modo U (*user mode*) es el de todos los programas, incluida la consola y `lista`. Puede usar los registros, ejecutar sumas y saltos y tocar la memoria que le asignaron. Si intenta algo más (escribir un registro de control, leer un registro de dispositivo, saltar al código del núcleo), el hardware no lo ejecuta y toma una excepción.
- El **modo supervisor** o modo S (*supervisor mode*) es el del núcleo. Puede tocar los dispositivos y toda la memoria, y tiene sus propios registros de control, los **CSR** (*Control and Status Registers*, registros de control y estado): `stvec` (adónde salta una trampa), `sepc` (dónde estaba el programa), `scause` (por qué entró), `stval` (un dato extra, como la dirección que falló) y `sstatus` (el estado del procesador, con el modo anterior).
- El **modo máquina** o modo M (*machine mode*) es el del *firmware*, que arrancó el equipo. En el sistema de juguete configura las trampas una sola vez y delega al modo S las excepciones del modo U con `medeleg` (*machine exception delegation*, delegación de excepciones) y las interrupciones del reloj y del teclado con `mideleg` (*machine interrupt delegation*, delegación de interrupciones). Así el núcleo las atiende por su cuenta, con `stvec` para entrar y `sret` para volver, sin pasar por el firmware.

Los modos no son un invento de este curso: x86-64 tiene los **anillos** (*rings*) 0 y 3, y ARM (*Advanced RISC Machines*) tiene los **niveles de excepción** (*exception levels*) 0 y 1. Lo que importa es la regla: un programa **no puede subir de modo por su cuenta**. No existe una instrucción «ponme en modo S». La única manera de subir es provocar una trampa, que salta a una dirección que el núcleo eligió de antemano; y la única manera de bajar es una instrucción de regreso, que el modo U no puede usar.

*Diagrama: **Dos modos, tres puertas hacia arriba y una hacia abajo.** Arriba, en azul, el modo supervisor S con el núcleo: la tabla de llamadas, el planificador y los controladores. Abajo, en verde, el modo usuario U con la consola, `lista` y cualquier otro programa. La línea punteada es la frontera de protección. Hacia arriba hay tres puertas: ① la llamada al sistema (`ecall`), que el programa pide y es síncrona; ② la excepción, que causa un error de la propia instrucción; ③ la interrupción, que viene de un dispositivo (teclado, reloj, disco) y es asíncrona. Hacia abajo hay una sola: `sret`.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/02-llamadas-al-sistema.html#02-diagrama-1))

## Trampas, excepciones e interrupciones: tres maneras de entrar al núcleo

El hardware llama **trampa** (*trap*) al salto mismo al núcleo, y hay tres causas, que ya aparecen en Arquitectura con los CSR de modo M; en modo S son los mismos mecanismos con otros nombres:

| Puerta | Quién la causa | Sincronía | Ejemplo | `scause` | ¿Qué queda en `sepc`? |
|---|---|---|---|---|---|
| **Llamada al sistema** (*system call*) | el programa, a propósito, con `ecall` | síncrona | `write(1, …)` | 8 (`ecall` desde U) | el propio `ecall`; el núcleo suma 4 |
| **Excepción** (*exception*) | un error de la instrucción en curso | síncrona | leer una dirección prohibida o ejecutar una instrucción ilegal | 2, 5, 7, 13, 15… | la instrucción que falló |
| **Interrupción** (*interrupt*) | un dispositivo, el reloj u otro núcleo | asíncrona | llegó una tecla; venció el cuanto de tiempo | bit alto en 1 | la siguiente instrucción por ejecutar |

La diferencia práctica es quién decide el momento. En una llamada al sistema, el programa lo decide y espera la respuesta: es como una llamada a función cara. En una excepción, el programa no lo decidió, pero el núcleo suele **terminarlo** (el famoso `Segmentation fault` es una excepción de acceso que el núcleo convierte en una señal, capítulo 3) o, en un fallo de página, **arreglar el problema y repetir la instrucción** (capítulo 10). En una interrupción, el programa ni se entera: el núcleo atiende, guarda y devuelve el control tal cual lo encontró. De las tres, la interrupción del reloj es la que le permite al núcleo recuperar el procesador de un programa que no lo suelta, y por eso es la base de la planificación (capítulo 5).

En x86-64 se llaman igual: las excepciones tienen números de vector (el 14 es el fallo de página, el 0 la división por cero) y las interrupciones, los suyos. La palabra *trap* en x86 designa además un tipo de excepción, y en la bibliografía en español «trampa» y «excepción» se usan a veces como sinónimos: si lees otro libro, fíjate en cuál de las dos acepciones usa.

## Una llamada al sistema paso a paso: número, registros, instrucción `ecall` y regreso

Un programa en modo U quiere escribir «hola» en la consola. El núcleo del juguete sigue la misma convención que Linux en RISC-V (*Reduced Instruction Set Computer Five*, la arquitectura abierta del curso de Arquitectura): **el número de la llamada va en `a7`, los argumentos en `a0` a `a2`, la instrucción es `ecall` y el resultado vuelve en `a0`**. Los números del juguete son propios (más abajo) y los de Linux, otros: `write` es 64 y `exit` es 93 en Linux RISC-V.

```
        li    a7, 1              # n.º de la llamada: write
        li    a0, 1              # descriptor 1: la consola (stdout)
        li    a1, 0x1000         # dirección del texto «hola\n» en los datos
        li    a2, 5              # cuántos bytes
        ecall                    # cruza la frontera
        # al volver, a0 = 5: los bytes escritos
```

Las direcciones del ejemplo (como 0x1000) son las del espacio del programa; el [capítulo 9](https://aaramirez.github.io/sistemas-operativos/09-memoria-virtual.html) explica cómo se traducen a marcos de la memoria física.

¿Qué pasa en cada paso? Sigue la numeración de la figura:

1. El programa prepara `a7`, `a0`, `a1` y `a2`. Hasta aquí es código común.
2. Ejecuta `ecall`. Para el procesador es una excepción de causa 8, porque se ejecutó en modo U.
3. **El hardware, en un solo paso:** guarda en `sepc` la dirección del `ecall`, pone 8 en `scause`, anota en `sstatus.SPP` el modo anterior (U), pasa a modo S y salta a la dirección de `stvec`.
4. **El núcleo** guarda los 31 registros del programa (no puede pisarlos), lee `scause` y ve que es una llamada al sistema.
5. **El despachador** (*dispatcher*) usa `a7` como índice de la **tabla de llamadas** (*system call table*), un arreglo de punteros a funciones, y salta a `sys_write`. Antes de hacer nada, esa función **revisa los argumentos**: ¿el búfer está dentro de la memoria del programa? ¿El descriptor es válido? El núcleo no confía en nadie.
6. `sys_write` entrega los 5 bytes al **controlador de la consola** (*console driver*), que los escribe en el registro de salida del dispositivo.
7. El núcleo deja el resultado en `a0` y **suma 4 a `sepc`**, para volver a la instrucción siguiente y no repetir el `ecall`.
8. **`sret`** (*supervisor return*) restaura el modo guardado en `SPP` y salta a `sepc`: el programa sigue en modo U, con el 5 en `a0`.

*Diagrama: **Una llamada al sistema, `write(1, «hola», 5)`, de ida y vuelta en el juguete.** Cuatro participantes: el programa en modo U, el hardware con sus CSR, el núcleo en modo S y el controlador de la consola. ① El programa carga `a7`=1 y los argumentos. ② Ejecuta `ecall` en 0x0040. ③ El hardware guarda `sepc`=0x0040, `scause`=8 y `SPP`=U, pasa a modo S y salta a `stvec`. ④ El núcleo guarda los registros y busca la entrada 1 de la tabla. ⑤ `sys_write` entrega los 5 bytes al controlador. ⑥ Este los escribe en el registro de salida y avisa que terminó. ⑦ El núcleo deja `a0`=5 y `sepc`=0x0044. ⑧ `sret` vuelve a modo U en 0x0044. A la derecha, las fases: el cruce de ida, el servicio y el cruce de vuelta.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/02-llamadas-al-sistema.html#02-diagrama-2))

> **Laboratorio interactivo: Una llamada al sistema en cámara lenta: del programa a la trampa, al despachador, al controlador y de vuelta**
>
> Elige una llamada (`write`, `read`, `exit` o un número que no existe) y avanza paso a paso. Mira cómo cambian el modo, `sepc`, `scause` y los registros `a0` a `a7`, y en qué lado de la frontera ocurre cada paso. Compara qué pasa con `exit`, que no regresa, y con el número 99, que devuelve -1.
>
> Las direcciones (0x0040, 0x1000, 0x1010) son las del espacio del programa; el capítulo 9 explica cómo se traducen a marcos de la memoria física.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/02-llamadas-al-sistema.html#02-lab-1

En x86-64 la secuencia es la misma con otros nombres: el número va en `rax`, los argumentos en `rdi`, `rsi`, `rdx`, `r10`, `r8` y `r9`, la instrucción es `syscall` (que guarda la dirección de retorno en `rcx` y las banderas en `r11`) y el regreso es `sysret`. Ahí `write` es el número 1. Antes de `syscall` existían `int 0x80` (una interrupción por software, más lenta) y `sysenter`; en ARM es `svc`. El patrón es siempre el mismo: **un número, unos registros, una instrucción que cruza y un valor de retorno**.

## La biblioteca estándar como intermediaria: `printf` termina en `write`

Nadie escribe ese ensamblador a mano. Cuando llamas `printf("hola\n")` en C o `print("hola")` en Python, lo que ejecutas es código de la **biblioteca estándar** (*standard library*, `libc` en C), que corre en modo U, dentro de tu propio proceso, y es una intermediaria entre tu programa y el núcleo. Hace tres cosas:

1. **Da formato:** convierte `%d` y compañía en caracteres.
2. **Guarda en un búfer** (*buffer*): `stdout` no escribe cada carácter apenas lo recibe, sino que los junta en un arreglo en memoria. Cuándo lo vacía depende de adónde va la salida: con una terminal, en cada salto de línea; con un archivo o una tubería (*pipe*), solo cuando se llena (por lo general unos 4 KiB) o cuando el programa termina.
3. **Llama a la envoltura** (*wrapper*) `write`, una función pequeña de la biblioteca que pone el número en `a7`, los argumentos en `a0`–`a2` y ejecuta `ecall`. Para tu programa es una función más; por dentro es el cruce.

*Diagrama: **De `printf` a la consola: cada capa hace un poco.** En modo U, de arriba abajo: la aplicación llama a `printf("hola\n")`; la biblioteca estándar formatea y deja «hola\n» en el búfer de `stdout`; la envoltura `write()` carga `a7`=1 y los argumentos; `ecall` cruza la frontera. En modo S, debajo de la línea: el despachador consulta la tabla con `a7`, y `sys_write` junto con el controlador copian los 5 bytes al registro de salida de la consola.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/02-llamadas-al-sistema.html#02-diagrama-3))

Este arreglo explica un efecto que desconcierta a quien empieza: si tu programa imprime y luego se cuelga o muere por una excepción, el texto puede **no aparecer**, porque sigue en el búfer de la biblioteca y nunca llegó al núcleo. También explica por qué un `print` que salió bien en la terminal sale en otro orden cuando rediriges la salida a un archivo mientras los errores (`stderr`, sin búfer) salen al instante.

Esta capa se ve con una herramienta: `strace` en Linux imprime cada llamada al sistema que hace un programa, con sus argumentos y su resultado. Con un `print("hola")` verás, al final, algo como `write(1, "hola\n", 5) = 5`: esa línea es todo lo que el núcleo supo de tu `print`.

### Práctica (en la terminal): Traza las llamadas al sistema de un comando sencillo

Vas a contar cuántas llamadas al sistema hace `ls`, un programa que parece trivial. En Linux basta `strace`; en macOS, `dtruss` necesita permisos de administrador y suele estar bloqueado por la protección de integridad del sistema (SIP, *System Integrity Protection*) para los programas de Apple (por eso la pestaña de macOS es opcional: si falla, usa Linux o WSL); en Windows, la opción más directa es WSL (*Windows Subsystem for Linux*, subsistema de Windows para Linux), o bien Process Monitor de Sysinternals, que muestra las llamadas de un proceso, con filtro por nombre.

```
# Windows (PowerShell)
wsl strace -c ls

# macOS (opcional: SIP suele bloquearlo; entonces usa Linux o WSL)
sudo dtruss -c ls

# Linux
strace -c ls
```

1. Mira la tabla que imprime al final: una fila por llamada, con cuántas veces se ejecutó y cuánto tiempo acumuló.
2. Repite con `strace ls` (sin `-c`) y busca, casi al final, la línea `write(1, …)` con los nombres de los archivos.

**Qué observar:** cuántas llamadas hace un programa que parece trivial (decenas, y muchas más si lo traces entero), y cuáles se repiten: `openat`, `read`, `close`, `fstat` (en Linux reciente puede salir como `newfstatat`), `mmap` y `write`. La mayor parte del trabajo de arrancar es cargar bibliotecas, y el único `write` de verdad es el que escribe el resultado.

## POSIX y la API de Win32: dos contratos con las mismas ideas

Un programa que corre sobre un sistema operativo depende de un contrato: qué llamadas existen, con qué argumentos y qué significan. Hay dos grandes.

**POSIX** (*Portable Operating System Interface*, interfaz portátil de sistemas operativos) es un estándar del IEEE (*Institute of Electrical and Electronics Engineers*) que desde 1988 define el contrato de la familia Unix: `open`, `read`, `write`, `close`, `fork`, `exec`, `wait`, `pipe`, las señales y los hilos de `pthreads`. Linux lo sigue casi por completo y macOS está certificado. Un programa escrito contra POSIX se compila en ambos casi sin cambios.

**Win32** es la API (*Application Programming Interface*, interfaz de programación de aplicaciones) de Windows, y su contrato: `CreateFile`, `ReadFile`, `WriteFile`, `CloseHandle`, `CreateProcess`, `WaitForSingleObject`. No es POSIX, aunque las ideas son las mismas: un archivo se **abre** y devuelve un número que lo representa (un **descriptor** en POSIX, un **identificador** o *handle* en Win32), se lee y se escribe con él y se cierra. Dos diferencias importan. Primero, en Win32 casi todo se pide con una función que recibe muchos parámetros (`CreateFileW` tiene siete), mientras que POSIX prefiere llamadas pequeñas. Segundo, y más profundo: **en Linux el contrato estable es el número de la llamada** (el de `write` en x86-64 es 1 desde el inicio y no cambia, porque el núcleo promete no romper los programas), mientras que **en Windows el contrato estable es Win32**, y los números de las llamadas del núcleo (los de `ntdll.dll`) cambian entre versiones. Por eso en Windows nadie ejecuta `syscall` a mano: llama a `kernel32.dll` o `KernelBase.dll`, que llaman a `ntdll.dll`, que sí ejecuta la instrucción con el número de esa versión.

*Diagrama: **Dos contratos, las mismas ideas.** Dos columnas: POSIX (Linux y macOS), en azul, y Win32 (Windows), en rosa, con siete filas que se corresponden: abrir (`open` y `CreateFileW`), leer (`read` y `ReadFile`), escribir (`write` y `WriteFile`), cerrar (`close` y `CloseHandle`), crear un proceso (`fork` más `exec` frente a `CreateProcessW`), esperar al hijo (`wait` y `WaitForSingleObject`) y memoria (`mmap` y `VirtualAlloc`). Abajo, el camino hasta el núcleo: en Linux, la biblioteca llama a `syscall` con un número estable; en Windows, la aplicación llama a `kernel32`, que llama a `ntdll`, que ejecuta `syscall` con un número que varía.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/02-llamadas-al-sistema.html#02-diagrama-4))

Una consecuencia práctica: casi todos los lenguajes esconden este contrato. El `open()` de Python o el `Files` de Java llaman a `open` en Linux y a `CreateFile` en Windows, y esa es la razón por la que «el mismo programa» corre en los dos. El detalle de `fork` frente a `CreateProcess` está en el [capítulo 3](https://aaramirez.github.io/sistemas-operativos/03-procesos.html).

## El costo de cruzar: cambios de modo, vDSO y llamadas por lotes

Una llamada al sistema no es gratis. El cruce mismo (`ecall` o `syscall`, guardar registros, el despachador, `sret`) toma del orden de cien nanosegundos en un procesador moderno, y hasta unos pocos microsegundos con las **mitigaciones** (*mitigations*) que los sistemas agregaron después de Meltdown y Spectre, en 2018, como separar las tablas de páginas del núcleo y las del usuario (KPTI, *Kernel Page-Table Isolation*): ahora cada cruce puede cambiar de tabla. Y hay un costo escondido: el núcleo usa la caché y la TLB (*Translation Lookaside Buffer*, la caché de traducciones de direcciones), así que al volver, el programa encuentra parte de ellas ocupadas por otro código. Compara con el trabajo útil: copiar 4 KiB en memoria toma del orden de un microsegundo; escribirlos en un SSD (*Solid-State Drive*, unidad de estado sólido), decenas de microsegundos.

La lección de ingeniería es **cruzar menos veces**. Tres técnicas lo logran:

- **Búferes.** Es la razón de ser del búfer de `stdout`: en lugar de 4.096 llamadas de 1 byte, una de 4.096 bytes. En el laboratorio de abajo, escribir 1 MiB byte por byte cuesta unos 210 ms; en bloques de 4 KiB, unos 0,16 ms: unas 1.340 veces menos (209,8 ms entre 156 µs).
- **El vDSO** (*virtual dynamic shared object*). Algunas llamadas solo **leen** datos del núcleo que no son secretos, como la hora. Linux los pone en una página de memoria que mapea en cada proceso y la biblioteca los lee **sin cruzar**: `clock_gettime`, `gettimeofday`, `time` y `getcpu` son llamadas al sistema que, en la práctica, ya no lo son. Por eso `strace` no las muestra.
- **Llamadas por lotes.** `writev` y `readv` escriben o leen varios búferes en una sola llamada; `sendmmsg` envía varios mensajes de red; y las interfaces asíncronas más nuevas, como `io_uring` de Linux (capítulo 12), dejan **encolar cientos de operaciones** en una región compartida con el núcleo y cruzar una sola vez, o ninguna.

*Diagrama: **Escribir 1 MiB con distintos tamaños de bloque.** Cinco filas, de 1 byte a 64 KiB, con las llamadas que hacen falta, el reparto del tiempo y el total, a 200 ns por cruce y 0,1 ns por byte. Con 1 byte son 1.048.576 llamadas y 209,8 ms, casi todo cruzando (en rosa); con 4 KiB son 256 llamadas y 156 µs; con 64 KiB, 16 llamadas y 108 µs, y ya casi todo el tiempo (en verde) es copiar.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/02-llamadas-al-sistema.html#02-diagrama-5))

> **Laboratorio interactivo: Contador de cruces: byte por byte o por bloques, cuántas llamadas y cuánto tiempo cuesta cada opción**
>
> Elige el tamaño de cada `write` y mira cuántas llamadas hacen falta para 1 MiB y qué parte del tiempo se va en cruzar la frontera. Sube el costo del cruce, como en un procesador con mitigaciones, y mira cuánto castiga a las llamadas pequeñas. Baja la cantidad de datos hasta que cruzar deje de importar.
>
> Supuestos: cada llamada cuesta lo que marca el deslizador por cruzar, más 0,1 ns por byte copiado (10 GB/s). Las dos barras miden el mismo tiempo total en escala distinta: cada una muestra su reparto entre cruzar y copiar.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/02-llamadas-al-sistema.html#02-lab-2

### Práctica (en la terminal): Mide lo que cuesta cruzar la frontera en tu propio equipo

Vas a escribir en el dispositivo nulo (el que descarta todo) 200.000 veces un byte y una vez 200.000 bytes. Es un script de Python, que corre igual en los tres sistemas: usa `os.write`, que llama a `write` casi sin intermediarios, y no toca ningún archivo. Guárdalo como `cruces.py`.

```
import os, time

N = 200_000
fd = os.open(os.devnull, os.O_WRONLY)

t0 = time.perf_counter()
for _ in range(N):
    os.write(fd, b"x")
t1 = time.perf_counter()
os.write(fd, b"x" * N)
t2 = time.perf_counter()

print(f"{N} llamadas de 1 byte: {t1 - t0:.4f} s ({(t1 - t0) / N * 1e9:.0f} ns por llamada)")
print(f"1 llamada de {N} bytes:  {t2 - t1:.6f} s")
```

1. Ejecútalo con `python cruces.py` (en macOS y Linux, quizá `python3 cruces.py`).
2. Córrelo dos o tres veces y compara.

**Qué observar:** que cada llamada de 1 byte cuesta del orden de un microsegundo o más (en una máquina de prueba con Windows, unos 3 µs, porque Python añade su propio costo), y que escribir los mismos 200.000 bytes de una vez tarda miles de veces menos. Los números exactos cambian de equipo en equipo; la proporción no.

## El sistema operativo de juguete gana su tabla de llamadas

El juguete tenía hasta ahora un cargador y una consola. Con lo de este capítulo gana su primera pieza: la **tabla de llamadas al sistema**, un arreglo de 20 entradas indexado por el número de `a7`, a la que apunta el despachador que `stvec` activa en cada trampa. La convención es la de arriba: número en `a7`, argumentos en `a0`–`a2`, `ecall`, resultado en `a0`. Un número fuera de la tabla devuelve -1.

Hoy solo están vivas las tres primeras entradas:

| N.º | Llamada | Qué hace |
|---|---|---|
| 1 | `write(fd, búfer, n)` | escribe `n` bytes en la consola; devuelve cuántos escribió |
| 2 | `read(fd, búfer, n)` | lee hasta `n` bytes del teclado; devuelve cuántos leyó |
| 3 | `exit(código)` | termina el proceso; no regresa |

Las otras diecisiete aparecen en su capítulo: `fork`, `exec`, `wait` y `getpid` en el 3; `hilo_crear` e `hilo_unir` en el 4; `yield` en el 5; los *futex* (*fast userspace mutex*, cerrojo rápido en espacio de usuario) en el 6; los semáforos en el 7; `sbrk` en el 9; `mmap` en el 10; `open` y `close` en el 11; `unshare` en el 13; `chmod` en el 14.

*Diagrama: **La tabla de llamadas del juguete.** Veinte filas numeradas con el valor de `a7`, el nombre de la llamada y el capítulo en que aparece. Las tres primeras (`write` 1, `read` 2 y `exit` 3) están en verde porque existen desde este capítulo; el resto está atenuado hasta su capítulo. Abajo, la convención: argumentos en `a0`–`a2`, resultado en `a0` y -1 para un número fuera de la tabla.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/02-llamadas-al-sistema.html#02-diagrama-6))

Con esto, la consola del capítulo anterior deja de usar las rutinas provisionales del núcleo y pide el teclado y la pantalla con llamadas formales, `read` y `write`: cuando lanza `lista`, el programa de la lista de Arquitectura, y este termina con `exit(25)`, el 25 es un código que viaja por una llamada al sistema, igual que cualquier otro dato que cruce la frontera. Para comparar, en Linux x86-64 `read` es 0, `write` 1, `open` 2, `close` 3, `getpid` 39, `clone` 56, `fork` 57, `execve` 59, `exit` 60 y `wait4` 61; en Linux RISC-V, `read` es 63, `write` 64 y `exit` 93. Cada núcleo numera como quiere, y por eso la biblioteca existe.

> **Un caso real.** Un operador FTTH (*Fiber To The Home*, fibra hasta el hogar) de la región tenía un servicio que escribía una línea de registro por cada evento recibido, con 1 byte por llamada a `write` y el registro en un disco compartido. Con muchos eventos por segundo, el proceso pasaba casi todo su tiempo en el núcleo, aunque el trabajo útil era mínimo. La solución no fue un servidor más grande: fue acumular las líneas en un búfer de unos kilobytes y escribirlas en bloques, que bajó las llamadas por órdenes de magnitud. Es la misma lección del laboratorio, a escala de producción: el costo no está en lo que el programa hace, sino en cuántas veces cruza.

> **En la práctica.** **`strace` y `perf trace` como lupas.** Cuando un programa en producción «se queda pegado», lo primero que mira un ingeniero es en qué llamada al sistema está: `strace -p <pid>` en Linux imprime la última llamada, y si es `read` sobre un descriptor de red, el programa espera datos; si es `futex`, espera a otro hilo; si es `write`, espera al disco o a un lector lento. Con `strace -c` se ve el resumen, y con `perf trace` o `bpftrace` el mismo análisis con mucho menos costo, porque no detienen el proceso en cada llamada. En Windows, Process Monitor y ETW (*Event Tracing for Windows*, seguimiento de eventos de Windows) hacen lo mismo. Es la herramienta más rápida para saber qué está pidiéndole un programa al sistema.

## La idea clave

Todo lo que un programa hace fuera de su propia memoria pasa por el núcleo, y la única puerta hacia arriba es una **trampa** que salta a una dirección que el núcleo eligió. La **llamada al sistema** es la trampa voluntaria: un **número en `a7`**, unos argumentos en `a0`–`a2`, la instrucción `ecall`, un despachador que consulta la **tabla de llamadas**, y un **`sret`** que baja de vuelta con el resultado en `a0` y `sepc` avanzado 4. La biblioteca estándar esconde el cruce y lo abarata con **búferes**; el contrato visible es **POSIX** o **Win32**, no el número. Y cada cruce tiene un precio, de modo que casi toda la ingeniería del rendimiento consiste en **cruzar menos veces**: búferes, `writev`, el vDSO e `io_uring`.

## Pruébate

### Pruébate

- **¿Por qué un programa en modo U no puede ejecutar una instrucción que lo ponga en modo S?**
  Respuesta: Porque la única manera de subir es una trampa, que salta a una dirección que el núcleo eligió de antemano (`stvec`); no existe una instrucción de «subir de modo» que el modo U pueda usar, y las de regreso (`sret`) provocan una excepción si no se ejecutan en el modo correcto.
- **¿En qué se parecen y en qué se diferencian una llamada al sistema, una excepción y una interrupción?**
  Respuesta: Las tres terminan en una trampa y en el despachador del núcleo. La llamada y la excepción son síncronas (las causa la instrucción en curso), la llamada es voluntaria y la excepción un error; la interrupción es asíncrona (viene de un dispositivo o del reloj) y no tiene que ver con la instrucción en curso.
- **¿Por qué el núcleo suma 4 a `sepc` antes de ejecutar `sret` en una llamada al sistema?**
  Respuesta: Porque `sepc` apunta al propio `ecall`, que ya se ejecutó; sin la suma, `sret` volvería al `ecall` y el programa repetiría la llamada sin fin.
- **Un programa imprime «listo» y enseguida se cuelga, pero el texto no aparece en una tubería. ¿Por qué?**
  Respuesta: Porque con una tubería o un archivo `stdout` tiene búfer completo: el texto sigue en la memoria de la biblioteca y no ha llegado al núcleo con `write`. En una terminal habría salido al llegar el salto de línea.
- **¿Por qué `clock_gettime` casi no aparece en `strace`?**
  Respuesta: Porque en Linux se resuelve en el vDSO, una página que el núcleo mapea en cada proceso: la biblioteca lee la hora ahí, sin ejecutar `syscall` ni cruzar la frontera.
- **Con 200 ns por cruce y 0,1 ns por byte, ¿cuántas llamadas y cuánto tiempo cuesta escribir 1 MiB en bloques de 4 KiB?**
  Respuesta: 256 llamadas y unos 156 µs (256 × 200 ns de cruces más 1.048.576 × 0,1 ns de copia); el mismo MiB byte por byte son 1.048.576 llamadas y unos 210 ms.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son Meltdown y Spectre y qué parte del funcionamiento del procesador explotan?
   Pista: busca «Meltdown Spectre speculative execution side channel».
2. ¿Qué es `seccomp` y cómo limita las llamadas que puede hacer un proceso?
   Pista: busca «seccomp-bpf filter system calls».
3. ¿Qué es el formato ELF (*Executable and Linkable Format*) y cómo sabe el cargador dónde empieza un programa?
   Pista: busca «ELF header entry point».
4. ¿Qué es la tabla de servicios del sistema (SSDT, *System Service Dispatch Table*) de Windows y cómo hace el núcleo para que `ntdll.dll` y él coincidan en los números de cada versión?
   Pista: busca «Windows system service dispatch table SSDT ntdll».
5. ¿Qué es WSL y cómo hace que un programa de Linux funcione en Windows?
   Pista: busca «WSL 1 WSL 2 system call translation».

## Para saber más

### Para saber más

- [Operating Systems: Three Easy Pieces, «Limited Direct Execution»](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-mechanisms.pdf) · modo usuario y núcleo, trampas y llamadas al sistema desde el sistema operativo, en inglés
- [xv6: a simple, Unix-like teaching operating system (RISC-V)](https://pdos.csail.mit.edu/6.828/2023/xv6/book-riscv-rev3.pdf) · el capítulo 4, Traps and system calls, sigue una llamada real en un núcleo pequeño, en inglés
- [Linux manual: syscall(2)](https://man7.org/linux/man-pages/man2/syscall.2.html) · la convención de registros de cada arquitectura, en inglés
- [Linux manual: vdso(7)](https://man7.org/linux/man-pages/man7/vdso.7.html) · qué llamadas se resuelven sin cruzar, en inglés
- [POSIX.1-2017 (The Open Group)](https://pubs.opengroup.org/onlinepubs/9699919799/) · el contrato de la familia Unix, en inglés
- [Windows: crear y abrir archivos con CreateFile](https://learn.microsoft.com/en-us/windows/win32/fileio/creating-and-opening-files) · el contrato de Win32 para archivos

---

# Procesos: un programa en ejecución

*En el capítulo anterior el programa de la lista le pidió al núcleo que escribiera en la consola y que lo terminara. Ahora el núcleo aprende a crear programas: la consola va a lanzar a `lista` como un proceso propio, con su memoria, su ficha en una tabla y un estado que cambia mientras compite por el procesador. Este capítulo sigue la vida de un proceso, de `fork` a `wait`, y lo que pasa cuando el núcleo lo deja para atender a otro.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-operativos/03-procesos.html.

El material de Computación está en proceso de curado: puede tener errores.

## Programa frente a proceso: código en disco y ejecución en memoria

Un **programa** (*program*) es un archivo en disco: instrucciones y datos iniciales, quieto. Un **proceso** (*process*) es ese programa **en ejecución**: sus instrucciones cargadas en memoria, el contador de programa que dice por cuál va, los registros, los archivos que abrió y un estado. El programa de la lista, el que suma [3, 7, 1, 9, 5], es un archivo de 8 instrucciones que ejecuta 33 con sus 5 números; cada vez que la consola lo lanza nace un proceso distinto.

> **Imagínalo así.** Una receta de cocina es un programa: papel, quieta, igual para quien la lea. Un proceso es un cocinero **cocinando** esa receta: tiene los ingredientes sobre la mesa, un dedo apuntando al paso en que va y una olla a medio hervir. Dos cocineros pueden preparar la misma receta a la vez y cada uno estará en un paso distinto con sus propios ingredientes; y un mismo cocinero puede dejar una receta a medias para atender el teléfono, siempre que anote en qué paso iba.

La diferencia tiene consecuencias prácticas. Abre dos ventanas de la terminal: es el mismo programa, pero hay dos procesos, cada uno con su directorio actual, sus variables de entorno y su historial. Y el núcleo no distingue «programa» de «proceso» en su contabilidad: lo único que administra son procesos. Cada uno tiene un **identificador de proceso** o **PID** (*Process Identifier*), un número que el núcleo asigna al crearlo y con el que se le nombra en todas las llamadas.

En el sistema de juguete, a partir de este capítulo, el núcleo lanza `init` (PID 1) al terminar de arrancar, y este lanza a la `consola` (PID 2); en el [capítulo 1](https://aaramirez.github.io/sistemas-operativos/01-que-hace-un-sistema-operativo.html) el juguete aún no tenía procesos. Así existen dos. Cuando escribes `lista` en la consola, nace el PID 3. En un sistema real pasa lo mismo: en Linux el primer proceso es el PID 1 (hoy casi siempre `systemd`), y en Windows el proceso `System` tiene el PID 4.

## El espacio de direcciones: texto, datos, montículo y pila

Cada proceso cree que tiene toda la memoria para él. A lo que ve se le llama **espacio de direcciones** (*address space*), y casi todos los sistemas lo organizan en las mismas cuatro regiones:

- el **texto** (*text*), o código: las instrucciones del programa, de solo lectura;
- los **datos** (*data*): las variables globales y las constantes, con valor inicial o sin él;
- el **montículo** (*heap*): la memoria que el programa pide mientras corre, con `malloc` o `new`, y que crece hacia las direcciones altas;
- la **pila** (*stack*): los marcos de las llamadas a funciones y las variables locales, que crece hacia las direcciones bajas. Cómo funciona está en el capítulo [7 de Arquitectura del computador](https://aaramirez.github.io/arquitectura-del-computador/07-funciones-y-pila.html).

En un ejecutable de Linux, el archivo ELF (*Executable and Linkable Format*, formato ejecutable y enlazable) trae el texto y los datos con valor inicial; el montículo y la pila nacen vacíos cuando el núcleo crea el proceso.

En el sistema de juguete, cada proceso ve **direcciones virtuales de 16 bits**: 4 bits de número de página y 12 de desplazamiento, así que su espacio es de 16 páginas de 4 KiB, 64 KiB en total. El texto empieza en 0x0000, los datos en 0x1000, el montículo en 0x2000 y crece hacia arriba, y la pila arranca en 0xFFFF, en la página 0xF, y crece hacia abajo. Una dirección como 0x2ABC es la página 0x2, desplazamiento 0xABC. El programa de la lista cabe entero en la página 0: el código desde 0x0000 y la lista desde 0x0100.

*Diagrama: **El espacio de direcciones de un proceso del juguete.** Una columna de 16 páginas con las direcciones bajas arriba: la página 0 (texto, con la lista en 0x0100), la 1 (datos), las 2 y 3 como ejemplo de montículo, que crece hacia direcciones altas, once páginas libres, y la página 15 (0xF), de la pila, que crece hacia direcciones bajas. A la derecha, qué guarda cada región y cómo se parte la dirección 0x2ABC en página 2 y desplazamiento 0xABC.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/03-procesos.html#03-diagrama-1))

Dos procesos usan **las mismas direcciones** sin pisarse: la página 0 del PID 3 y la página 0 de otro proceso están en lugares distintos de la memoria física de 64 KiB. Esa traducción es un truco del hardware y del núcleo que se explica en el capítulo 9; hasta entonces basta con aceptar que el núcleo le da a cada proceso la vista de 16 bits y que lo que ve el proceso en 0x2000 no es lo que ve otro.

## El bloque de control del proceso (PCB) y la tabla de procesos

Para administrar a un proceso, el núcleo necesita una ficha con todo lo suyo: el **bloque de control del proceso** o **PCB** (*Process Control Block*). Es una estructura de datos del núcleo, no del proceso: el proceso no la puede leer ni escribir. Contiene, como mínimo:

- el PID y el PID de su padre (**PPID**, *Parent PID*);
- el **estado** (sección siguiente);
- el contador de programa y los registros, que solo valen mientras el proceso **no** está en ejecución: son lo que el núcleo guardó la última vez que lo detuvo;
- la información de memoria: en el juguete, a partir del capítulo 9, el puntero a su tabla de páginas;
- los archivos abiertos, como una tabla de **descriptores de archivo** (*file descriptors*): números pequeños, 0 para la entrada, 1 para la salida y 2 para los errores;
- el código de salida, cuando termina.

Los PCB viven en una **tabla de procesos** (*process table*). La del juguete tiene `NPROC` = 8 entradas, así que el sistema no puede tener más de 8 procesos a la vez. Un PCB del juguete guarda el contador de programa y los registros `x1` a `x31` (el `x0` vale siempre cero): 32 palabras de 4 bytes, 128 bytes.

*Diagrama: **La tabla de procesos y un PCB.** A la izquierda, las 8 entradas de la tabla del juguete: init (PID 1, bloqueado), la consola (PID 2, en ejecución), `lista` (PID 3, listo) y cinco libres. A la derecha, el PCB del PID 3 con sus siete campos, y debajo los nombres que recibe en tres sistemas reales.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/03-procesos.html#03-diagrama-2))

En Linux, el PCB es una estructura llamada `task_struct`, de varios kilobytes; en Windows, `EPROCESS` y `ETHREAD`; en xv6, el sistema de enseñanza del MIT para RISC-V (*Reduced Instruction Set Computer, Five*, quinta generación de computadores de conjunto reducido de instrucciones), `struct proc`, que cabe en una pantalla y es un buen primer código para leer.

### Práctica (en la terminal): Lee el estado de un proceso por dentro

Vas a mirar lo que el núcleo guarda de un proceso: su estado, su memoria y cuántas veces lo cambió de lugar. Son comandos de solo lectura y no modifican nada.

```
# Windows (PowerShell)
Get-Process -Id $PID | Select-Object Id, CPU, WorkingSet64, HandleCount, @{n='Hilos'; e={$_.Threads.Count}}

# macOS
ps -o pid,ppid,state,rss,vsz,command -p $$

# Linux
cat /proc/self/status
grep ctxt /proc/$$/status
```

1. En Linux, `/proc/self/status` es el PCB del propio `cat`, que el núcleo muestra como un archivo. Busca `State`, `VmRSS` (memoria en uso) y `Threads`.
2. `grep ctxt /proc/$$/status` mira a tu intérprete de comandos: `$$` es su PID. Córrelo dos veces, con unos segundos entre una y otra, tecleando algo en medio.

**Qué observar:** el estado de `cat` es `R (running)`: en Linux «listo» y «en ejecución» comparten la letra R. Tu intérprete está casi siempre en `S (sleeping)`, bloqueado esperando una tecla. Los cambios de contexto **voluntarios** (`voluntary_ctxt_switches`) son los de un proceso que se bloquea solo, como el intérprete al esperar una tecla; los **involuntarios** (`nonvoluntary_ctxt_switches`) son los de un proceso al que se le acabó el tiempo. En Windows y macOS ves la memoria y el número de hilos, pero el estado no sale en el mismo formato.

## El diagrama de estados: nuevo, listo, en ejecución, bloqueado y terminado

Un proceso no está siempre corriendo: hay mucha más gente que procesadores. En cada momento está en uno de cinco **estados** (*states*):

- **nuevo** (*new*): el núcleo creó su PCB y le está reservando memoria;
- **listo** (*ready*): tiene todo para correr y espera su turno de procesador;
- **en ejecución** (*running*): tiene el procesador ahora;
- **bloqueado** (*blocked* o *waiting*): no puede avanzar hasta que ocurra algo, como que termine una lectura de disco o que llegue una tecla;
- **terminado** (*terminated*): ya acabó, aunque su ficha puede seguir en la tabla un rato.

> **Imagínalo así.** Piensa en un banco con una sola ventanilla. Quien espera en la fila está **listo**: no le falta nada, solo turno. Quien está en la ventanilla está **en ejecución**. Si el cajero le dice «le falta un documento, vaya a la fotocopiadora», sale de la fila, y mientras está en la fotocopiadora está **bloqueado**: aunque la ventanilla quede libre, no puede pasar. Cuando vuelve con la copia no pasa directo a la ventanilla: se forma otra vez en la fila.

Las flechas del diagrama son seis, y cada una la decide el núcleo:

1. **Admitido** (*admitted*): nuevo a listo, cuando el PCB y la memoria están listos.
2. **Despachado** (*dispatched*): listo a en ejecución, cuando el **planificador** (*scheduler*), la parte del núcleo que elige quién corre, le da el procesador.
3. **Expropiado** (*preempted*): en ejecución a listo, cuando un temporizador interrumpe porque se acabó su **cuanto** (*time slice*), el tiempo máximo que puede tener el procesador de una vez. En el juguete el cuanto será de 2 ms; cómo se elige a quién despachar y cuánto dura el cuanto es el tema del capítulo 5.
4. **Bloqueado**: en ejecución a bloqueado, cuando el proceso pide algo que tarda, como un `read` de disco.
5. **Desbloqueado**: bloqueado a listo, cuando llega la interrupción que esperaba.
6. **Terminado**: en ejecución a terminado, cuando llama a `exit`.

*Diagrama: **Los cinco estados y las seis transiciones.** Las cajas son los estados y las flechas numeradas, las transiciones: ① admitido (nuevo a listo), ② despachado (listo a en ejecución), ③ expropiado por fin de cuanto (en ejecución a listo), ④ lectura de disco (en ejecución a bloqueado), ⑤ el disco terminó (bloqueado a listo) y ⑥ `exit` (en ejecución a terminado). Abajo a la izquierda, la flecha que no existe: de bloqueado no se pasa a en ejecución.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/03-procesos.html#03-diagrama-3))

Fíjate en lo que **no** hay: un proceso bloqueado nunca pasa directo a ejecución, siempre pasa por listo, y solo el núcleo despacha. Y solo el proceso decide dos de las flechas (④ y ⑥, porque pide algo o termina); las demás las impone el núcleo.

> **Laboratorio interactivo: El diagrama de estados en vivo: lanza procesos en el sistema de juguete, bloquéalos en una lectura de disco y mira cómo viajan entre colas**
>
> Crea un proceso y llévalo de nuevo a listo y a ejecución. Bloquea el que corre con una lectura de disco y mira que el procesador queda libre; desbloquéalo y fíjate en que vuelve al final de la cola, no al procesador. Termina un proceso y mira que queda como zombi hasta que la consola lo recoge, algo que solo puede hacer si está en ejecución. Llena la tabla de 8 entradas y mira que ya no puedes crear más.
>
> Un solo procesador y una tabla de 8 entradas. Los botones que no se pueden usar en este momento aparecen apagados y la lectura dice por qué. La consola (PID 2) es la padre de todo lo que crees: solo ella puede recoger zombis, y para llamar a wait tiene que estar en ejecución.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/03-procesos.html#03-lab-2

En Linux, el comando `ps` muestra el estado con una letra: `R` para listo o en ejecución, `S` y `D` para dos clases de bloqueo, `T` para detenido y `Z` para zombi.

## Crear procesos en Unix: `fork`, `exec` y `wait`, y en Windows: `CreateProcess`

¿Quién crea un proceso? Otro proceso. Unix lo hace con **dos** llamadas que se combinan, y esa separación es una de sus ideas más elegantes.

> **Imagínalo así.** Imagina que tienes una hoja con tus tareas de hoy. `fork` es sacar una fotocopia exacta de la hoja y dársela a un empleado nuevo: ahora hay dos empleados con la misma hoja, cada uno en el mismo renglón. `exec` es que ese empleado borre la hoja y la reemplace por una receta distinta: sigue siendo el mismo empleado, con su mismo puesto, pero ahora hace otra cosa. `wait` es que tú te sientes a esperar hasta que termine y te cuente cómo le fue.

- **`fork`** crea un proceso **idéntico** al que la llama: copia su espacio de direcciones y su PCB. Es la única llamada que se hace una vez y **vuelve dos veces**: al padre le devuelve el PID del hijo y al hijo le devuelve 0. Así el programa sabe de qué lado está. (Copiar toda la memoria sería carísimo; en el capítulo 10 se verá cómo los sistemas reales evitan casi toda la copia con *copy-on-write*. Para entender qué pasa, imagina que la copia es completa.)
- **`exec`** **reemplaza** el programa del proceso: descarta su espacio de direcciones, carga otro programa y empieza en su primera instrucción. El PID no cambia, ni los archivos abiertos. Si funciona, **no vuelve**: lo que seguía en el código viejo ya no existe.
- **`wait`** bloquea al padre hasta que un hijo termine y le entrega su **código de salida** (*exit status*).

```
pid_t pid = fork();
if (pid == 0) {
    execl("/bin/ls", "ls", "-l", NULL);   /* el hijo se convierte en ls */
    _exit(127);                           /* solo se llega aquí si exec falló */
}
int estado;
waitpid(pid, &estado, 0);                 /* el padre espera al hijo */
```

Esto es exactamente lo que hace tu intérprete de comandos cada vez que escribes un comando: `fork`, `exec` en el hijo y `wait` en el padre (o no espera, si terminas la línea con `&`). Que sean dos llamadas deja una ventana útil entre ellas: el hijo puede, antes del `exec`, redirigir sus descriptores 0, 1 y 2 o cambiar de directorio, y es así como funcionan `ls > salida.txt` y las tuberías.

En el juguete, estas llamadas son las de los números 4 (`fork`), 5 (`exec`), 6 (`wait`) y 7 (`getpid`), y se piden igual que `write` en el capítulo [2](https://aaramirez.github.io/sistemas-operativos/02-llamadas-al-sistema.html): el número en `a7`, el argumento en `a0`, `ecall`, y el resultado en `a0`. La consola crea a `lista` así.

*Diagrama: **La consola lanza `lista`.** Tres participantes: la consola (PID 2), el núcleo y el hijo (PID 3). ① La consola ejecuta `ecall` con `a7` = 4 (`fork`). ② El núcleo copia el PCB y el espacio de direcciones y crea el PID 3. ③ `fork` vuelve dos veces: `a0` = 3 en la consola y `a0` = 0 en el hijo. ④ La consola llama a `wait` (`a7` = 6) y se bloquea. ⑤ El hijo llama a `exec` (`a7` = 5): el núcleo reemplaza su espacio y carga `lista` en 0x0000. ⑥ `lista` suma y llama a `exit(25)`. ⑦ El núcleo deja al PID 3 como zombi y despierta a la consola. ⑧ `wait` devuelve 3 y el código de salida 25. A la derecha, las tres fases: crear, esperar y terminar.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/03-procesos.html#03-diagrama-4))

**En Windows**, el diseño es otro. La llamada de la API (*Application Programming Interface*, interfaz de programación de aplicaciones) de Win32 es **`CreateProcess`**: una sola llamada que crea un proceso nuevo, carga el programa indicado y le da su primer hilo, sin pasar por una copia del padre. Devuelve un identificador del proceso y otro de su hilo, y el padre puede esperar con `WaitForSingleObject`. No hay árbol obligatorio: el proceso guarda el PID de su creador, pero no hereda un papel especial.

```
STARTUPINFO si = { sizeof si };
PROCESS_INFORMATION pi;
CreateProcess(NULL, "notepad.exe", NULL, NULL, FALSE, 0, NULL, NULL, &si, &pi);
WaitForSingleObject(pi.hProcess, INFINITE);
```

Las dos maneras tienen costos distintos. `fork` + `exec` copia (o finge copiar) un espacio de direcciones que `exec` va a tirar enseguida, por lo que Unix tiene variantes como `posix_spawn`; `CreateProcess` tiene una lista larga de parámetros porque todo debe decidirse de una vez. Los lenguajes ocultan la diferencia: `subprocess` de Python o `Process` de Java llaman a una u otra según el sistema.

> **Laboratorio interactivo: Simulador de `fork`: ejecuta un programa con dos o tres `fork` y mira crecer el árbol de procesos y lo que imprime cada uno**
>
> Elige el programa y el número de `fork`, y mueve el paso para ver nacer los procesos uno a uno. Con `fork` seguidos cuenta los procesos: son 2^n. Cambia al bucle donde el hijo sale con `break` y mira que ya no se multiplican. Agrega el `wait` y mira que el padre imprime después de sus hijos. Pulsa «Otro orden» y compara las líneas impresas: los mismos procesos, otro orden.
>
> El sistema de juguete lanza el programa como el PID 3 desde la consola (PID 2); los hijos reciben los PID 4, 5, 6… en el orden en que se crean. En cada paso el planificador elige al azar uno de los procesos que pueden avanzar: «Otro orden» cambia esa elección. Un proceso que termina queda como zombi hasta que su padre hace wait; si el padre termina antes, init adopta a los hijos que siguen vivos.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/03-procesos.html#03-lab-1

### Práctica (en la terminal): Mira el árbol de procesos de tu sesión

Vas a listar los procesos con su padre para ver de qué cuelga tu terminal. Son comandos de solo lectura.

```
# Windows (PowerShell)
Get-CimInstance Win32_Process | Select-Object ProcessId, ParentProcessId, Name

# macOS
ps -ax -o pid,ppid,command

# Linux
pstree -p
ps -ef --forest
```

1. Busca el PID de tu terminal (`$PID` en PowerShell, `echo $$` en macOS y Linux) y sube de padre en padre hasta llegar a un proceso sin padre o con el PID 1 (en Windows, el 4 o el 0).
2. Abre otra ventana de terminal y busca el nuevo proceso: ¿quién es su padre?

**Qué observar:** que cada proceso tiene un padre, y que tu terminal cuelga de un proceso del sistema gráfico o de inicio de sesión, y a su vez de `init` o `systemd` en Linux y de `launchd` en macOS. En Windows el árbol es menos estricto: un proceso puede tener como padre a otro que ya terminó, y el número de padre no apunta a nada. Mira cada intérprete de comandos que abriste: es hijo de tu terminal y los comandos que lanzas son sus hijos.

## Procesos huérfanos y zombis

Cuando un proceso termina, el núcleo libera su memoria y sus archivos abiertos, pero **no puede borrar su PCB todavía**: tiene que quedar el código de salida para que el padre lo recoja con `wait`. Un proceso que terminó y cuyo padre aún no lo ha recogido es un **zombi** (*zombie*): ocupa una entrada de la tabla y nada más. Los zombis no consumen procesador ni memoria; el daño es que la tabla tiene un tamaño fijo (8 entradas en el juguete), así que un padre que crea hijos y nunca hace `wait` acaba por llenarla.

> **Imagínalo así.** Un empleado renuncia, pero su ficha de personal no se archiva hasta que Recursos Humanos firme la liquidación. Mientras tanto, la ficha ocupa un casillero y el empleado ya no está. El zombi es esa ficha.

Lo contrario es el **huérfano** (*orphan*): un proceso cuyo padre terminó antes que él. Sin padre, nadie haría `wait` por él cuando acabe. Por eso Unix tiene una regla: **el núcleo se lo entrega normalmente a `init`** (PID 1; en Linux puede ser un *subreaper*, como el PID 1 de un contenedor), que cambia su PPID a 1. `init` hace `wait` sin parar, así que recoge a todos los huérfanos cuando mueren y los zombis de huérfanos nunca se acumulan.

*Diagrama: **Zombis y huérfanos.** Tres árboles pequeños. A la izquierda, un zombi: `lista` (PID 3) ejecutó `exit(25)` pero la consola (PID 2) no ha hecho `wait`, así que su entrada sigue en la tabla. En el centro, antes de la adopción: un proceso de ejemplo, `copia` (PID 4), termina mientras su hijo (PID 5) sigue corriendo. A la derecha, después: `init` (PID 1) adopta al hijo, cuyo PPID pasa a ser 1.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/03-procesos.html#03-diagrama-5))

Por eso un programa bien escrito siempre hace `wait` por los hijos que crea (o le dice al núcleo que no le interesa su salida), y por eso un zombi persistente en la lista de procesos no se arregla matándolo: ya está muerto. Lo que hay que corregir es el padre.

### Práctica (en la terminal): Provoca un zombi y mira cómo se ve

Vas a crear un hijo que termina enseguida mientras su padre, un script de Python, duerme 20 segundos sin hacer `wait`. En Windows no existe `fork`: usa WSL (*Windows Subsystem for Linux*, subsistema de Windows para Linux) con la línea de Linux.

```
# macOS y Linux
python3 -c "import os,time; os.fork() or os._exit(0); time.sleep(20)" &
sleep 1
ps -o pid,ppid,stat,command
```

1. Mira la columna `STAT`: el hijo aparece con una `Z`, y en Linux su comando sale como `[python3] <defunct>`.
2. Espera 20 segundos y vuelve a ejecutar el último comando.

**Qué observar:** que el zombi tiene como PPID al propio `python3` que lo creó, que aparece en la tabla aunque ya no ejecuta nada, y que desaparece cuando su padre termina: el núcleo se lo entrega a `init`, que lo recoge.

## Señales y comunicación entre procesos: tuberías, memoria compartida y *sockets* locales

Los procesos están aislados a propósito: uno no puede leer la memoria de otro. Pero a veces necesitan hablar. Hay dos clases de recursos: avisos cortos y canales de datos.

Una **señal** (*signal*) es un aviso que el núcleo entrega a un proceso, como una interrupción de software. Cada una tiene un nombre y un número. `SIGINT` es la que se envía con Ctrl+C; `SIGTERM` pide terminar con cortesía y `SIGKILL` termina al proceso sin preguntar y no se puede atrapar; `SIGSEGV` la manda el núcleo cuando el proceso toca una dirección que no le corresponde, y `SIGCHLD` avisa al padre de que un hijo terminó. Un proceso puede instalar un **manejador de señal** (*signal handler*), una función que se ejecuta cuando llega, o dejar la acción por omisión, que casi siempre es terminar. Windows no tiene señales como tales: usa eventos de consola y llamadas como `TerminateProcess`.

Para pasar **datos** hay tres mecanismos, todos pedidos al núcleo con llamadas al sistema:

- **Tuberías** (*pipes*): un canal en una sola dirección con un búfer del núcleo (64 KiB por omisión en Linux). Es lo que conecta `ls | wc -l`: el intérprete crea la tubería con `pipe`, hace `fork` de dos procesos y conecta la salida del primero con la entrada del segundo. Si el búfer se llena, el escritor se bloquea; si está vacío, el lector se bloquea.
- **Memoria compartida** (*shared memory*): dos procesos piden al núcleo que una misma región de memoria física aparezca en el espacio de direcciones de ambos (con `shm_open` y `mmap` en POSIX (*Portable Operating System Interface*, interfaz portable de sistemas operativos), `CreateFileMapping` en Windows). Es lo más rápido, porque no copia, pero deja la coordinación en manos de los procesos: ver el capítulo 6.
- ***Sockets* locales** (*local sockets*, o de dominio Unix): como una conexión de red, pero entre dos procesos de la misma máquina, con un nombre que parece un archivo. El servidor gráfico de X11 usa uno para hablar con sus clientes.

En conjunto se les llama **comunicación entre procesos** o **IPC** (*Inter-Process Communication*). Cada una elige un punto distinto entre simplicidad, velocidad y flexibilidad; en un navegador moderno conviven varias.

## Cambio de contexto: qué se guarda y qué se restaura

Quedó una pregunta: cuando el núcleo quita el procesador al PID 3 para dárselo a otro, ¿cómo logra que el PID 3 continúe después como si nada? Guardando todo lo necesario en su PCB y restaurándolo luego. A esa operación se le llama **cambio de contexto** (*context switch*).

> **Imagínalo así.** Lees un libro y suena el teléfono. Para atender sin perder el hilo, pones un marcapáginas y anotas cualquier idea que tengas a medias. Cuando cuelgas, abres el libro en el marcapáginas, relees tu nota y sigues. El cambio de contexto es ese marcapáginas, con la diferencia de que el núcleo lo hace miles de veces por segundo.

Los pasos, en el juguete, son estos:

1. Una **interrupción del temporizador** o una llamada que bloquea manda al procesador al núcleo (modo S): `sepc` guarda por dónde iba el proceso.
2. El núcleo **guarda el contexto** del proceso que sale: el contador de programa y los registros `x1` a `x31` van a su PCB. Son los 128 bytes de antes. Su estado pasa a listo o bloqueado.
3. El planificador **elige** quién sigue.
4. El núcleo **carga la tabla de páginas** del proceso que entra (en RISC-V, el registro `satp`, a partir del capítulo 9).
5. **Restaura** del PCB del que entra el contador de programa y los registros.
6. `sret` vuelve a modo U y el proceso que entra sigue en la instrucción donde se había quedado, sin enterarse de que se fue.

*Diagrama: **Un cambio de contexto del proceso A al B.** Cuatro participantes: el proceso A (modo U), el núcleo (modo S), la tabla de procesos con los PCB y el proceso B (modo U). ① El temporizador interrumpe a A. ② El núcleo guarda `pc` y `x1…x31` de A en su PCB (128 bytes) y A queda listo. ③ El planificador elige a B. ④ El núcleo lee el PCB de B y carga su tabla de páginas en `satp`. ⑤ Restaura los registros de B. ⑥ `sret` devuelve el control a B en modo U.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/03-procesos.html#03-diagrama-6))

Un sistema real guarda además lo que su procesador tenga: los registros de coma flotante y los vectoriales, el puntero de pila y los de segmento. Y el costo no está solo en copiar registros: la operación toma unos microsegundos, pero el proceso que entra encuentra **fría** la caché (capítulo [12 de Arquitectura](https://aaramirez.github.io/arquitectura-del-computador/12-la-cache.html)) y la TLB (*Translation Lookaside Buffer*, la caché de traducciones de direcciones), llenas de datos del anterior. Por eso el costo real de cambiar de proceso es mayor que el de la copia, y por eso el cuanto no puede ser demasiado corto.

Cambiar entre dos **hilos** del mismo proceso es más barato, porque no hay que cambiar de tabla de páginas: es el tema del capítulo [4](https://aaramirez.github.io/sistemas-operativos/04-hilos.html).

> **Un caso real.** Una **bomba de bifurcaciones** (*fork bomb*) es un programa de una sola línea que se llama a sí mismo dos veces, y cada copia repite lo mismo: en pocos segundos los procesos se duplican hasta llenar la tabla de procesos de la máquina. Con la tabla llena, ni siquiera el administrador puede lanzar un comando para matarlos. Las defensas son límites: un máximo de procesos por usuario (`ulimit -u` en Linux y macOS) o por contenedor. Es el ejemplo extremo de por qué la tabla de procesos es finita, y de por qué un `fork` sin `wait` en un servidor es un error grave.

> **En la práctica.** **Un proceso por pestaña.** Cuando Google Chrome apareció, en 2008, decidió que cada pestaña correría en su propio proceso. La razón es el aislamiento que da el proceso: si una página tiene un error y se cuelga, solo cae esa pestaña, y como un proceso no puede leer la memoria de otro, una página maliciosa tiene que vencer además a la barrera del núcleo para ver tus otras pestañas. Los navegadores de hoy separan por sitio, no solo por pestaña, y reparten el trabajo en procesos para la interfaz, el dibujo y las extensiones. Abre el Administrador de tareas o `top` y cuenta los procesos de tu navegador: cada uno es una entrada en la tabla.

## La idea clave

Un proceso es la unidad de aislamiento: un **programa en ejecución** con su propio espacio de direcciones (texto, datos, montículo y pila), su estado guardado en un **PCB** de la **tabla de procesos** y una vida que el núcleo administra: nuevo, listo, en ejecución, bloqueado, terminado. Los procesos nacen de otros procesos, en Unix con **`fork`** (copia), **`exec`** (reemplazo) y **`wait`** (recoger el código de salida), y en Windows con **`CreateProcess`**. Un proceso que termina sin que su padre haga `wait` es un **zombi**, y si el padre muere antes, `init` adopta al **huérfano**. El **cambio de contexto** guarda los registros en el PCB y restaura los del siguiente: es lo que permite que muchos procesos compartan un procesador, a cambio de un costo que no se ve en el código.

## Pruébate

### Pruébate

- **¿En qué se parecen y en qué se diferencian un programa y un proceso?**
  Respuesta: Un programa es un archivo con instrucciones, quieto en disco; un proceso es ese programa en ejecución, con memoria, registros, archivos abiertos y un estado. Un mismo programa puede dar muchos procesos a la vez.
- **Un programa ejecuta `fork()` tres veces seguidas y luego imprime una línea. ¿Cuántas líneas salen y por qué?**
  Respuesta: Ocho (2³): cada `fork` duplica a todos los procesos que existen en ese momento, y todos llegan al `printf`.
- **¿Por qué un proceso bloqueado no puede pasar directo a «en ejecución» cuando termina la lectura de disco?**
  Respuesta: Porque solo el planificador despacha, y porque el procesador puede estar ocupado por otro. El proceso pasa a listo y espera su turno en la cola.
- **¿Qué es un zombi, qué recursos consume y cómo se elimina?**
  Respuesta: Un proceso que terminó y cuyo padre no ha hecho `wait`. Solo ocupa su entrada en la tabla y el código de salida, no memoria ni procesador. Se elimina cuando el padre llama a `wait` o termina (entonces `init` lo recoge).
- **¿Por qué se necesita guardar `x1…x31` y el contador de programa en el cambio de contexto, pero no la memoria del proceso?**
  Respuesta: Porque los registros son lo único que el nuevo proceso sobrescribiría, y son pocos (128 bytes); la memoria de cada proceso ya está aparte, en sus propios marcos, y no se mueve.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué trae por dentro un archivo ELF y cómo sabe el núcleo dónde cargar el texto y los datos?
   Pista: busca «ELF header program headers segments».
2. ¿Qué hace la bandera `CLONE_VM` de `clone` y por qué `vfork` se puede ver como un caso particular de ella?
   Pista: busca «clone CLONE_VM CLONE_VFORK man page».
3. ¿Qué es un *pidfd* y por qué es más seguro que usar un PID para señalar a un proceso?
   Pista: busca «Linux pidfd_open PID reuse race».
4. ¿Qué es un *Job object* de Windows y qué parte de Linux se le parece?
   Pista: busca «Windows job objects process group limits».
5. ¿Por qué el sistema de archivos `/proc` de Linux no ocupa espacio en disco?
   Pista: busca «procfs virtual filesystem».

## Para saber más

### Para saber más

- [Operating Systems: Three Easy Pieces, «The Abstraction: The Process»](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-intro.pdf) · el proceso, sus estados y la lista de procesos, en inglés
- [Operating Systems: Three Easy Pieces, «Interlude: Process API»](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-api.pdf) · fork, exec y wait con ejemplos y el porqué de su diseño, en inglés
- [Manual de Linux: fork(2)](https://man7.org/linux/man-pages/man2/fork.2.html) · qué copia y qué no copia fork, en inglés
- [Manual de Linux: wait(2)](https://man7.org/linux/man-pages/man2/wait.2.html) · los zombis y cómo se recogen, en inglés
- [Documentación de Microsoft: Creating Processes](https://learn.microsoft.com/en-us/windows/win32/procthread/creating-processes) · CreateProcess con un ejemplo completo, en inglés
- [xv6: a simple, Unix-like teaching operating system (RISC-V)](https://pdos.csail.mit.edu/6.828/2023/xv6/book-riscv-rev3.pdf) · el capítulo 7, Scheduling, y el 1, Operating system interfaces, siguen la vida de un proceso con código real, en inglés

---

# Hilos: varias ejecuciones en un mismo proceso

*Un proceso es un recinto aislado con una sola línea de ejecución. Pero casi todos los programas que usas, un navegador, un editor, un servidor, hacen varias cosas a la vez dentro del mismo recinto. Este capítulo parte el proceso en dos: lo que es del recinto (memoria, archivos) y lo que es de cada ejecución (pila, registros). Esa partición se llama hilo, y le da al sistema de juguete dos llamadas nuevas, `hilo_crear` e `hilo_unir`.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-operativos/04-hilos.html.

El material de Computación está en proceso de curado: puede tener errores.

## Por qué hilos: concurrencia sin pagar un proceso entero

En el [capítulo 3](https://aaramirez.github.io/sistemas-operativos/03-procesos.html) un proceso tenía una sola línea de ejecución: un contador de programa que avanza por el código. Eso alcanza para el programa de la lista, que suma cinco números y termina. No alcanza para un editor que debe revisar la ortografía mientras tú escribes, ni para un servidor que atiende a mil clientes a la vez.

> **Imagínalo así.** Una cocina de restaurante tiene una sola despensa, una sola nevera y un solo libro de recetas, pero varios cocineros. Cada cocinero tiene sus propias manos y su propia tabla de picar, y está en un paso distinto del pedido. Si en lugar de contratar un cocinero más abrieras un restaurante entero (con su despensa, su nevera y su libro), la cocina nueva sería más segura pero carísima, y los dos restaurantes no podrían compartir el caldo. Un **proceso** es el restaurante; un **hilo** (*thread*) es el cocinero.

Un **hilo** es una línea de ejecución dentro de un proceso: tiene su propio contador de programa, sus propios registros y su propia pila, pero trabaja sobre la memoria y los archivos del proceso. Un proceso tiene al menos uno; con varios, el proceso hace varias cosas a la vez (en un solo núcleo, por turnos; en varios, de verdad en paralelo, como en el [capítulo 14 de Arquitectura](https://aaramirez.github.io/arquitectura-del-computador/14-multinucleo-y-energia.html)).

¿Por qué no usar varios procesos? Se puede, pero tres cosas salen caras:

- **Crear.** Un proceso nuevo necesita su espacio de direcciones, su tabla de páginas y su PCB (el bloque de control, *Process Control Block*, del capítulo 3). Un hilo solo necesita una pila y unos registros guardados.
- **Cambiar.** Pasar de un proceso a otro obliga a cambiar la tabla de páginas, y con ella a vaciar o invalidar parte de la TLB (la caché de traducciones). Pasar de un hilo a otro del mismo proceso no cambia de memoria, así que es más barato.
- **Compartir.** Dos procesos aislados solo comparten datos por una tubería, memoria compartida o un *socket*, todos con copias o trámites. Dos hilos ven la misma variable con solo nombrarla.

*Diagrama: **Dos procesos frente a un proceso con tres hilos.** A la izquierda, los procesos A y B: cada uno con su texto, sus datos, su montículo, sus archivos abiertos y una pila con registros, separados por una frontera. A la derecha, un proceso con tres hilos: el texto, los datos, el montículo, los archivos abiertos y los manejadores de señales son una sola copia compartida (arriba); cada hilo agrega únicamente su pila y sus registros (abajo). Abajo del todo, la regla: el hilo es lo que el planificador reparte, y el proceso, el dueño de los recursos.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/04-hilos.html#04-diagrama-1))

Para ver cuánto más barato es, mide. Esta práctica crea 200 hilos y 200 procesos que no hacen nada y cronometra los dos.

### Práctica (en la terminal): Compara el costo de crear 200 hilos y 200 procesos

Vas a correr un programa de Python que crea y espera 200 hilos y luego 200 procesos vacíos. No necesita instalar nada más que Python 3. Es de solo lectura: no toca archivos ni configuración. Guarda el programa como `hilos_vs_procesos.py`.

```
import threading, multiprocessing, time

def nada():
    pass

if __name__ == "__main__":
    t0 = time.perf_counter()
    hs = [threading.Thread(target=nada) for _ in range(200)]
    for h in hs: h.start()
    for h in hs: h.join()
    t1 = time.perf_counter()
    ps = [multiprocessing.Process(target=nada) for _ in range(200)]
    for p in ps: p.start()
    for p in ps: p.join()
    t2 = time.perf_counter()
    print(f"200 hilos:    {(t1 - t0) * 1000:8.1f} ms")
    print(f"200 procesos: {(t2 - t1) * 1000:8.1f} ms")
    print(f"los procesos tardaron {(t2 - t1) / (t1 - t0):.0f} veces más")
```

Ahora córrelo:

```
# Windows (PowerShell)
python hilos_vs_procesos.py

# macOS
python3 hilos_vs_procesos.py

# Linux
python3 hilos_vs_procesos.py
```

1. Corre el programa dos o tres veces y anota la proporción.
2. Compara tu resultado con el de otra persona, o con el tuyo en otro sistema operativo.

**Qué observar:** que crear un proceso cuesta de decenas a cientos de veces más que crear un hilo. En Windows y macOS, `multiprocessing` crea cada proceso desde cero (arranca un intérprete nuevo); en Linux, hasta Python 3.13, usa `fork` (desde la 3.14 el valor por omisión es `forkserver`), que es más barato, pero sigue perdiendo. La proporción medida puede variar según el sistema y la versión de Python. En una máquina de prueba con Windows, los 200 hilos tardaron unos 40 ms y los 200 procesos, más de 5 segundos: una diferencia de unas 140 veces.

## Qué comparten (código, montículo, archivos) y qué es propio (pila, registros)

La regla cabe en una línea: **los hilos comparten todo menos la pila y los registros**. Con más detalle:

| Del proceso (compartido por todos los hilos) | De cada hilo (propio) |
|---|---|
| Código (texto) | Contador de programa (`pc`) y registros |
| Variables globales (datos) | Pila: variables locales y direcciones de retorno |
| Montículo (*heap*) | Identificador del hilo (TID, *thread ID*) |
| Tabla de páginas | Estado (listo, en ejecución, bloqueado) |
| Archivos abiertos | Máscara de señales y prioridad |
| Identificador del proceso (PID, *process ID*), usuario y permisos | Almacenamiento local del hilo (TLS, *Thread-Local Storage*) |

En el sistema de juguete esto se ve en el mapa de memoria del capítulo 3, con una diferencia. El proceso conserva una sola vez el texto desde 0x0000, los datos desde 0x1000 y el montículo desde 0x2000 hacia arriba. Pero la pila que antes bajaba desde 0xFFFF ahora es la del primer hilo, **T0**, y cada hilo nuevo recibe otra página de 4 KiB para la suya: la de **T1** tiene su tope en 0xEFFF y la de **T2**, en 0xDFFF. Cada pila crece hacia abajo dentro de su página, como la de las funciones del [capítulo 7 de Arquitectura](https://aaramirez.github.io/arquitectura-del-computador/07-funciones-y-pila.html).

*Diagrama: **El espacio de direcciones de un proceso con tres hilos en el juguete.** Una columna de 16 páginas de 4 KiB, de la dirección 0x0000 arriba a la 0xFFFF abajo: la página 0 es el texto, la 1 los datos, las páginas 2 y 3 son un montículo de ejemplo que crece hacia direcciones mayores (hacia abajo en el dibujo), las páginas 4 a 12 están libres, y las páginas 0xD, 0xE y 0xF son las pilas de T2, T1 y T0, cada una con su `sp` que crece hacia direcciones menores (hacia arriba en el dibujo). Una llave marca las tres primeras regiones como compartidas, y otra marca las tres pilas como propias. A la derecha, las reglas (el total no puede pasar de 16 páginas) y el tope de cada pila.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/04-hilos.html#04-diagrama-2))

Tres consecuencias:

- Una variable global, como un contador en la página de datos, la ven y la cambian todos los hilos. Es lo que hace útiles a los hilos, y lo que los hace peligrosos.
- Una variable local vive en la pila de quien la declaró. Otro hilo no la ve por accidente. **Pero** si el hilo le pasa a otro un puntero a esa variable, el otro hilo puede leer y escribir en esa pila, porque la memoria es la misma. Un puntero a una variable local que ya salió de su función es un error clásico.
- Cada hilo gasta una pila. Con direcciones de 16 bits y 16 páginas, el juguete tiene un límite visible: texto + datos + montículo + una pila por hilo no pueden pasar de 16 páginas. En una máquina real el espacio es enorme, pero cada pila reserva también un trozo (8 MiB de espacio virtual por omisión para un hilo de Linux con la biblioteca de C de GNU, *GNU C Library*, glibc; 1 MiB en Windows), y mil hilos reservan mil trozos.

> **Laboratorio interactivo: Mapa de memoria de un proceso con varios hilos: mueve el número de hilos y el montículo, y escribe variables globales y locales**
>
> Elige cuántos hilos tiene el proceso y cuántas páginas de montículo, y mira cómo se reparte el espacio de 16 páginas. Sube el montículo o los hilos hasta que choquen. Selecciona un hilo y pulsa «Escribir la global x»: todos los hilos ven el cambio. Pulsa «Escribir la local y»: solo lo ve ese hilo.
>
> Supuestos: el espacio del proceso tiene 16 páginas de 4 KiB (direcciones de 16 bits). El texto ocupa la página 0, los datos la 1 y el montículo crece desde la 2. Cada hilo recibe una página de pila, con el tope del primero en 0xFFFF, el del segundo en 0xEFFF, y así hacia abajo. El hilo Tk escribe el valor 11·(k+1).
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/04-hilos.html#04-lab-1

En el juguete, el PCB del capítulo 3 se reparte en dos. El **PCB** conserva lo del proceso: la tabla de páginas, los archivos abiertos, el PID del padre. Un **bloque de control del hilo** (*thread control block*, TCB) guarda lo de cada hilo: su estado, sus 31 registros y su `pc`, y el tope de su pila. En el capítulo 3 los registros estaban en el PCB porque cada proceso tenía un solo hilo; ahora hay un TCB por hilo, y es el TCB lo que el núcleo guarda y restaura en un cambio de contexto. Linux y Windows hacen lo mismo con otros nombres (Linux, como se verá, usa una sola estructura para ambos).

## Hilos de núcleo y de usuario; los modelos 1:1, N:1 y N:M

Un hilo puede existir en dos lugares. Un **hilo de núcleo** (*kernel thread*) lo conoce y lo planifica el núcleo: aparece en su tabla, el planificador lo despacha a un procesador y, si se bloquea, el núcleo lo sabe. Un **hilo de usuario** (*user thread*) lo crea y lo reparte una biblioteca dentro del propio proceso, sin que el núcleo se entere: para el núcleo, el proceso es una sola línea de ejecución.

> **Imagínalo así.** Piensa en un edificio de oficinas con una sola puerta giratoria (el hilo de núcleo, que el administrador del edificio ve y cuenta). Dentro de una oficina, un jefe de turno puede repartir el trabajo entre varios empleados sin que la administración se entere: cambia al empleado cada pocos minutos con una nota en una pizarra. Es rápido, pero si el empleado que tenía el teléfono se queda esperando una llamada larga, el jefe no puede pasar a otro empleado por el mismo teléfono, y toda la oficina espera. La administración, por su parte, solo ve una persona en la puerta.

De cómo se emparejan los hilos de usuario con los de núcleo salen tres modelos:

- **1:1.** Cada hilo de usuario tiene su propio hilo de núcleo. El núcleo ve y reparte todos. Si uno se bloquea (esperando un disco, por ejemplo), los otros siguen. Cuesta una llamada al sistema crear cada hilo. Es el modelo de **Linux** (desde la biblioteca NPTL, *Native POSIX Thread Library*, de 2003; antes usó LinuxThreads), de **Windows** y de **macOS**.
- **N:1.** Muchos hilos de usuario sobre un solo hilo de núcleo. Crear y cambiar de hilo es una función dentro del proceso, sin cruzar a ningún núcleo, y es muy barato. Pero el núcleo ve una sola línea de ejecución: **no aprovecha varios procesadores**, y si un hilo se bloquea en una llamada al sistema, **se bloquean todos**. Fue el modelo de los «hilos verdes» (*green threads*) de las primeras máquinas virtuales de Java.
- **N:M.** N hilos de usuario sobre M hilos de núcleo (con M menor o igual que N). Intenta lo mejor de los dos: hilos baratos y paralelismo real. Lo paga con complejidad: hay dos planificadores, el del núcleo y el de la biblioteca, que no se hablan, y el segundo tiene que enterarse de que un hilo de núcleo se bloqueó para reasignar el trabajo. Solaris lo intentó y lo abandonó a comienzos de los 2000 por esa complejidad. Hoy vuelve en los *runtimes* de Go y de Java con hilos virtuales, con otra receta (la siguiente sección).

*Diagrama: **Tres modelos para repartir hilos de usuario sobre hilos de núcleo.** Tres columnas, cada una con cuatro hilos de usuario (U1 a U4) arriba, una frontera entre el modo usuario y el modo núcleo, y los hilos de núcleo (K) abajo. En 1:1, cuatro K, uno para cada U: si U2 se bloquea, los demás siguen. En N:1, un solo K: si U2 se bloquea, se bloquea todo el proceso. En N:M con M = 2, dos K sobre los cuatro U: se pierde un hilo de núcleo, pero el *runtime* puede reasignar el resto. Debajo de cada columna, los sistemas que usan ese modelo.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/04-hilos.html#04-diagrama-3))

Para ver la diferencia hay que bloquear un hilo y mirar a los demás.

> **Laboratorio interactivo: Modelos 1:1, N:1 y N:M: bloquea un hilo de usuario en una lectura y mira si los demás siguen corriendo**
>
> Elige el modelo y, en N:M, cuántos hilos de núcleo hay. Marca la casilla de la lectura bloqueante de U2 y mira en la rejilla quién se detiene. Prueba los tres modelos con y sin bloqueo, y luego marca «E/S no bloqueante» para ver cómo un *runtime* esquiva el problema sin ayuda del núcleo.
>
> Supuestos: cuatro núcleos físicos; cuatro hilos de usuario (U1 a U4) de 10 unidades de 1 ms cada uno; los hilos de núcleo reparten por turnos, una unidad por tick. En 1:1 hay cuatro hilos de núcleo. Con la lectura bloqueante, el hilo de núcleo que la hizo queda dormido 6 ms; con E/S no bloqueante, el hilo de usuario espera aparcado y el hilo de núcleo sigue con otro.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/04-hilos.html#04-lab-2

Por qué importa la **E/S no bloqueante** (*non-blocking I/O*): en N:1 y en N:M, el *runtime* no puede dejar que un hilo se duerma dentro del núcleo, porque se dormiría el hilo de núcleo entero. Así que convierte la lectura en un pedido «avísame cuando haya datos» (con `epoll`, `kqueue` o IOCP, *I/O Completion Ports*, que son del capítulo de entrada y salida), aparca el hilo de usuario en una cola propia y sigue con otro. Cuando llegan los datos, lo vuelve a poner en marcha. El núcleo nunca ve el bloqueo.

## pthreads y los hilos de Windows

Cada familia de sistemas ofrece su interfaz para crear hilos. En Unix es **pthreads** (*POSIX threads*, hilos de POSIX, la interfaz portable de Unix que se vio en el [capítulo 2](https://aaramirez.github.io/sistemas-operativos/02-llamadas-al-sistema.html)), definida desde 1995. Las dos llamadas básicas son `pthread_create`, que arranca un hilo en una función, y `pthread_join`, que espera a que un hilo termine y recoge lo que devolvió:

```
#include <pthread.h>
#include <stdio.h>

void *saluda(void *arg) {
    printf("hola desde el hilo %ld\n", (long)arg);
    return NULL;
}

int main(void) {
    pthread_t t1, t2;
    pthread_create(&t1, NULL, saluda, (void *)1);
    pthread_create(&t2, NULL, saluda, (void *)2);
    pthread_join(t1, NULL);
    pthread_join(t2, NULL);
    return 0;
}
```

Con `gcc -pthread saluda.c` el programa imprime las dos líneas, y **el orden puede cambiar de una corrida a otra**: lo decide el planificador, no el programa. Sin los `pthread_join`, `main` podría terminar, y con ella el proceso entero, antes de que los hilos impriman.

En Windows la función equivalente es `CreateThread`, que devuelve un `HANDLE` (un identificador del objeto hilo), y la espera es `WaitForSingleObject` sobre ese identificador. Los programas en C suelen preferir `_beginthreadex`, que además prepara la biblioteca estándar de C. Una diferencia de fondo: en Windows **el proceso no ejecuta nada por sí mismo**: es un contenedor de recursos, y `CreateProcess` crea también su primer hilo, el hilo principal. El planificador de Windows solo reparte hilos.

| Idea | pthreads (POSIX) | Windows | Juguete |
|---|---|---|---|
| Crear un hilo | `pthread_create` | `CreateThread` | `hilo_crear` (8) |
| Esperar a que termine | `pthread_join` | `WaitForSingleObject` | `hilo_unir` (9) |
| Identificador | `pthread_self` | `GetCurrentThreadId` | `getpid` solo da el del proceso |
| Terminar solo este hilo | `pthread_exit` | `ExitThread` | volver de la función |

En el juguete, `hilo_crear` recibe en `a0` la dirección de la función de entrada y en `a1` el tope de la pila nueva, y devuelve en `a0` el identificador del hilo. `hilo_unir` recibe ese identificador y bloquea al llamador hasta que el hilo termina. Y `exit` (la llamada 3), la llame quien la llame, termina **el proceso entero**, con todos sus hilos: es lo mismo que sucede en C cuando `main` retorna.

## Hilos ligeros de hoy: las *goroutines* y los hilos virtuales de Java vistos desde el núcleo (los modelos de concurrencia de las aplicaciones están en Backend y APIs)

Los hilos 1:1 son baratos comparados con un proceso, pero no gratis: cada uno ocupa una pila de varios KiB reservada, una entrada en las tablas del núcleo y un cambio de contexto cuando se alterna. Para un servidor con cien mil conexiones, uno por conexión es demasiado. De ahí el regreso de N:M, con una receta nueva: los hilos de usuario son muy baratos y el *runtime* sabe de E/S.

Una **goroutine** (*goroutine*) de Go es un hilo de usuario con una pila inicial de unos pocos KiB (2 KiB desde hace años) que crece cuando hace falta. El *runtime* de Go reparte las goroutines sobre un pequeño número de hilos de núcleo con tres piezas: **G**, la goroutine; **M** (*machine*), un hilo de núcleo; y **P** (*processor*), un procesador lógico que da permiso de ejecutar Go. Por omisión hay tantos P como procesadores (`GOMAXPROCS`). Cuando una goroutine hace una llamada al sistema bloqueante, su M se queda dormido en el núcleo, pero el *runtime* le **quita el P** y se lo da a otro M para que siga con las demás goroutines. Es la reasignación que el laboratorio mostró con «E/S no bloqueante».

Los **hilos virtuales** (*virtual threads*) de Java, definitivos en Java 21 (JEP, *JDK Enhancement Proposal*, propuesta de mejora de Java, número 444; septiembre de 2023), siguen la misma idea. Un hilo virtual es un objeto de la máquina virtual de Java, con una pila que vive en el montículo y crece según se usa. Cuando corre, se **monta** en un hilo de núcleo llamado *carrier* (portador); cuando hace E/S bloqueante, la máquina virtual lo **desmonta**, guarda su pila y libera al portador para otro hilo virtual. Por eso se pueden tener millones de hilos virtuales con pocas docenas de portadores.

Vistos desde el núcleo, ninguno de los dos existe. El núcleo ve unos pocos hilos 1:1 muy ocupados; todo lo demás es estructura de datos del *runtime*. Cómo programar con ellos, qué patrones de concurrencia usan los servidores y cuándo conviene un modelo u otro está en [Backend y APIs](https://aaramirez.github.io/backend/temario.html).

> **En la práctica.** **De un hilo por conexión a un puñado de hilos.** A finales de los años noventa se llamó «el problema C10k» (Dan Kegel, 1999) a servir diez mil conexiones simultáneas en un solo servidor. Con un hilo (o proceso) por conexión, diez mil conexiones eran diez mil pilas y diez mil entradas en el planificador, y los servidores tradicionales se ahogaban. La respuesta fue sacar la espera del núcleo: pocos hilos, cada uno atendiendo muchas conexiones con E/S no bloqueante (`epoll` en Linux). Los servidores como nginx y las plataformas como Node.js nacieron de esa respuesta, y Go y Java 21 la llevan dentro del *runtime*, para que el programador siga escribiendo código «un hilo por conexión» que es barato por debajo.

## El hilo en Linux como un proceso que comparte: `clone`

Linux hizo una elección poco común: **no tiene una estructura distinta para hilos**. Todo lo que el planificador reparte es una **tarea** (*task*, la estructura `task_struct`), tenga el nombre de hilo o de proceso. La diferencia entre las dos está en qué comparten, y eso lo decide una llamada al sistema, **`clone`**, con una lista de banderas:

- `CLONE_VM`: comparten el espacio de direcciones (la misma tabla de páginas).
- `CLONE_FILES`: comparten la tabla de archivos abiertos.
- `CLONE_FS`: comparten el directorio actual y la raíz.
- `CLONE_SIGHAND`: comparten los manejadores de señales.
- `CLONE_THREAD`: la tarea nueva queda en el mismo **grupo de hilos** (*thread group*).

Un `fork` es un `clone` **sin** esas banderas: la tarea nueva recibe una copia de todo (con *copy-on-write*, el truco del capítulo de paginación bajo demanda). Un `pthread_create` es un `clone` **con** todas: la tarea nueva usa lo mismo que la que la creó, y solo se le da una pila propia. La biblioteca `libc` hace el trabajo de reservar esa pila con `mmap`.

*Diagrama: **De `pthread_create` a `clone` en Linux.** Cuatro participantes con su línea de vida: el programa, la biblioteca NPTL de glibc, el núcleo y el hilo nuevo. ① El programa llama a `pthread_create`. ② La biblioteca reserva la pila con `mmap` (8 MiB por omisión en x86-64). ③ Llama a `clone` con las banderas `CLONE_VM`, `CLONE_FILES`, `CLONE_FS`, `CLONE_SIGHAND` y `CLONE_THREAD`, entre otras, la pila nueva y el almacenamiento local. ④ El núcleo crea una tarea nueva que comparte la memoria y los archivos, y le asigna un TID. ⑤ `clone` vuelve con el TID y `pthread_create` devuelve 0. ⑥ El planificador despacha al hilo nuevo, que ejecuta la función con su pila. Abajo, las equivalencias del juguete (`hilo_crear` es la llamada 8 y `hilo_unir`, la 9) y cómo se ve un hilo en `ps -eLf`.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/04-hilos.html#04-diagrama-4))

Hay dos números por tarea, y conviene no confundirlos. El **TID** (identificador de hilo) es único para cada tarea. El **TGID** (*thread group ID*, identificador del grupo de hilos) es el mismo para todas las tareas del mismo proceso, y es lo que `getpid` devuelve. El primer hilo de un proceso tiene TID igual a su PID; los demás tienen TID propios y el mismo PID. Para eso existe `gettid`. En `/proc`, cada proceso tiene una carpeta con su PID, y dentro de ella `task/` con una subcarpeta por hilo.

Esto explica detalles que parecen caprichos. Si mandas una señal a un PID, la recibe **uno cualquiera** de los hilos del grupo. Si un hilo llama a `exec`, el núcleo destruye a todos los demás, porque el programa que empieza es otro. Si un hilo llama a `fork`, solo el hilo que llamó queda copiado en el hijo, porque los otros no existen en la copia. Y `exit_group` (lo que usa `exit` de la biblioteca de C) termina todas las tareas del grupo, mientras el `exit` crudo termina solo la que lo llamó.

### Práctica (en la terminal): Cuenta los hilos de los programas que tienes abiertos

Vas a listar los programas con más hilos de tu sesión. Son comandos de solo lectura. En macOS, `top` pide la salida de una sola muestra con `-l 1`.

```
# Windows (PowerShell)
Get-Process | Sort-Object { $_.Threads.Count } -Descending | Select-Object -First 5 Name, @{n='Hilos';e={$_.Threads.Count}}
(Get-Process -Id $PID).Threads.Count

# macOS
top -l 1 -n 5 -o th -stats pid,command,th
ps -M -p $$

# Linux
ps -eo nlwp,pid,comm --sort=-nlwp | head -6
ps -eLf | head -8
```

1. Mira cuántos hilos tiene el navegador o el editor que tengas abierto. Elige un programa y repite el comando un minuto después.
2. En Linux, fíjate en las columnas `PID` y `LWP` (*lightweight process*, el TID) de `ps -eLf`: el primer hilo de cada proceso tiene los dos números iguales.

**Qué observar:** que un programa que parece hacer una sola cosa tiene decenas de hilos: uno para la interfaz, otros para la red, el disco, los gráficos y las tareas de fondo. En una máquina de prueba con Windows, el sistema tenía un proceso con más de 200 hilos y un cliente de sincronización de archivos con unos 160. El número cambia con lo que haces: abre una pestaña nueva y vuelve a contar.

## El problema que queda abierto: dos hilos tocan el mismo dato

Todo lo que hace a los hilos útiles (ver la misma memoria) trae un problema. Imagina dos hilos que suman 1 a la variable `contador`, que vale 5. En C es una línea, `contador++`. En la máquina del curso son tres instrucciones:

```
lw   t0, contador     # lee 5 desde la memoria a un registro
addi t0, t0, 1        # suma 1 al registro: 6
sw   t0, contador     # escribe 6 en la memoria
```

El núcleo puede cambiar de hilo **entre cualquier par de instrucciones** (por una interrupción del reloj, la que veremos en el capítulo de planificación). Si T1 ejecuta `lw` y justo después el núcleo pasa a T2, que ejecuta las tres, cuando T1 retoma ya tiene un `5` en su registro: suma uno, escribe `6` y **borra** el 6 que T2 acababa de escribir. Dos incrementos, un solo efecto.

*Diagrama: **Una condición de carrera con `contador++`.** Tres participantes: el hilo T1, la variable `contador` en la memoria (con valor 5) y el hilo T2. ① T1 ejecuta `lw` y lee 5. ② T2 ejecuta `lw` y también lee 5, porque T1 todavía no escribió. ③ T1 suma y tiene 6. ④ T2 suma y también tiene 6. ⑤ T1 escribe 6. ⑥ T2 escribe 6. El resultado es 6 y debía ser 7: la actualización de T1 se perdió. Abajo, la consecuencia a escala: con 1.000 incrementos por hilo, lo correcto es 2.000 y el peor caso teórico es 2.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/04-hilos.html#04-diagrama-5))

Es una **condición de carrera** (*race condition*): el resultado depende de cómo se intercalan los hilos. Si cada uno repite el incremento 1.000 veces, lo correcto es **2.000**, y sin ningún cuidado lo que sale cambia en cada corrida. Existe incluso un resultado teórico absurdo, **2**, cuando cada hilo pisa casi siempre el trabajo del otro. Dar un orden a esos accesos, con cerrojos y operaciones atómicas, es el tema de los capítulos de sincronización de la parte 2. Por ahora, la lección es la del título: compartir memoria da hilos baratos y, por lo mismo, peligrosos.

> **Un caso real.** En 1985 y 1987, el Therac-25, una máquina de radioterapia, provocó seis accidentes con dosis de radiación muy superiores a las debidas, con al menos tres muertes. Entre las causas que reconstruyó la investigación posterior estaba una condición de carrera: el programa tenía varias tareas que compartían variables sin coordinarse, y si el operador editaba los parámetros del tratamiento muy rápido (en pocos segundos), la tarea que movía el equipo usaba una configuración vieja mientras la pantalla mostraba la nueva. Nadie encontró el defecto en las pruebas porque dependía de una intercalación poco frecuente. Es el ejemplo clásico de por qué una carrera es peligrosa: la mayor parte del tiempo el programa funciona.

## La idea clave

Un **hilo** es una línea de ejecución dentro de un proceso: tiene su propia **pila** y sus propios **registros**, y comparte con los demás hilos el código, los datos, el montículo y los archivos. Por eso crear un hilo y cambiar entre hilos cuesta una fracción de lo que cuesta con procesos. Según quién los reparta hay tres modelos: **1:1**, con un hilo de núcleo por hilo de usuario (Linux, Windows, macOS); **N:1**, barato pero que se bloquea entero y no usa varios procesadores; y **N:M**, que combina lo mejor de ambos con un *runtime* que esquiva los bloqueos (Go, hilos virtuales de Java). En Linux un hilo es una tarea creada con `clone` y las banderas que comparten memoria y archivos. Y todo lo que se comparte es un riesgo: dos hilos que tocan el mismo dato sin orden producen condiciones de carrera.

## Pruébate

### Pruébate

- **¿Qué comparten y qué no los hilos de un mismo proceso?**
  Respuesta: Comparten el código, los datos, el montículo, la tabla de páginas y los archivos abiertos. Cada uno tiene su propia pila, su contador de programa y sus registros.
- **En el juguete, un proceso tiene tres hilos y el tope de la pila de T0 es 0xFFFF. ¿Dónde está el tope de la pila de T2?**
  Respuesta: En 0xDFFF: cada pila ocupa una página de 4 KiB (0x1000), así que T1 baja a 0xEFFF y T2 a 0xDFFF.
- **¿Por qué en el modelo N:1 un solo hilo que se bloquea en una lectura detiene a todos?**
  Respuesta: Porque el núcleo ve un solo hilo de núcleo por proceso: al dormirse ese hilo en la llamada al sistema, ninguno de los hilos de usuario que se repartían encima puede ejecutarse.
- **¿Qué diferencia hay entre un `fork` y un `pthread_create` en Linux, vistos como `clone`?**
  Respuesta: Los dos son un `clone`. `fork` no comparte nada (la tarea nueva recibe una copia de la memoria y de los archivos); `pthread_create` usa banderas como `CLONE_VM` y `CLONE_FILES`, que hacen que la tarea nueva use la misma memoria y los mismos archivos.
- **Dos hilos ejecutan `contador++` en un contador que vale 5, y el resultado final es 6. ¿Cómo pasó?**
  Respuesta: Los dos leyeron 5 antes de que alguno escribiera, los dos sumaron 1 en su registro y los dos escribieron 6. Se perdió una actualización: es una condición de carrera.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el almacenamiento local de hilo (TLS) y cómo hace el compilador para que cada hilo vea su propia copia de una variable con el mismo nombre?
   Pista: busca «thread-local storage fs register tp».
2. ¿Cómo crece la pila de una goroutine cuando se llena, y por qué Go dejó de usar pilas segmentadas?
   Pista: busca «Go contiguous stacks hot split problem».
3. ¿Qué es el bloqueo global del intérprete de CPython (*Global Interpreter Lock*, GIL) y qué implica para los hilos de un programa en Python?
   Pista: busca «Python GIL global interpreter lock threads».
4. ¿Qué es el robo de trabajo (*work stealing*) en el planificador de un *runtime*?
   Pista: busca «work stealing scheduler Go Java ForkJoinPool».

## Para saber más

### Para saber más

- [Operating Systems: Three Easy Pieces, «Concurrency: An Introduction»](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-intro.pdf) · hilos, la pila de cada uno y la condición de carrera con un contador, en inglés
- [Manual de Linux: clone(2)](https://man7.org/linux/man-pages/man2/clone.2.html) · la lista completa de banderas y la diferencia entre PID, TID y TGID, en inglés
- [Manual de Linux: pthreads(7)](https://man7.org/linux/man-pages/man7/pthreads.7.html) · la interfaz POSIX de hilos y cómo la implementa NPTL en Linux, en inglés
- [JEP 444: Virtual Threads](https://openjdk.org/jeps/444) · el diseño de los hilos virtuales de Java 21, en inglés
- [Microsoft Learn: Creating Threads](https://learn.microsoft.com/en-us/windows/win32/procthread/creating-threads) · CreateThread y el hilo como unidad de planificación en Windows, en inglés

---

# Planificación de la CPU

*Tu equipo tiene decenas de procesos y unos pocos núcleos. Cada pocos milisegundos el núcleo decide quién corre ahora, y esa decisión lo cambia todo: si el cursor responde al instante, si un cálculo largo termina hoy o mañana, si alguien se queda esperando para siempre. Este capítulo reparte cinco procesos de juguete con seis políticas distintas y mide quién gana y quién pierde en cada una.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-operativos/05-planificacion.html.

El material de Computación está en proceso de curado: puede tener errores.

## Qué se mide: tiempo de retorno, de espera, de respuesta, rendimiento y equidad

Hasta el capítulo anterior, cada proceso o hilo parecía tener un procesador para él solo. No es así: hay muchos más hilos listos que núcleos. Cuando uno termina su turno, otro tiene que ocupar su lugar, y quien lo decide es el **planificador** (*scheduler*), la parte del núcleo que elige, de entre los procesos **listos** (*ready*), cuál usa la CPU (*Central Processing Unit*, unidad central de procesamiento). Ya viste en el [capítulo 3](https://aaramirez.github.io/sistemas-operativos/03-procesos.html) que un proceso listo espera en una cola; aquí se decide en qué orden sale de ella.

> **Imagínalo así.** Piensa en la caja única de una tienda pequeña. Quien atiende tiene que decidir a quién cobra primero: ¿a quien llegó antes?, ¿a quien lleva una sola barra de pan?, ¿a quien tiene prisa? Cualquier regla que elija favorece a alguien y hace esperar a otro. Un planificador es esa regla, repetida mil veces por segundo, sin poder preguntarle a nadie.

Para comparar reglas hacen falta medidas. Un proceso alterna **ráfagas de CPU** (*CPU bursts*), en las que calcula, con esperas de **E/S** (*I/O*, entrada y salida), en las que no usa el procesador. Para simplificar, en este capítulo cada proceso es una sola ráfaga: llega, usa la CPU un tiempo fijo y termina. Con eso se definen las cinco medidas del capítulo:

- **Tiempo de retorno** (*turnaround time*): desde que el proceso llega hasta que termina. Es lo que siente quien lanzó un trabajo largo.
- **Tiempo de espera** (*waiting time*): el tiempo que pasó listo sin correr. Es el retorno menos la ráfaga.
- **Tiempo de respuesta** (*response time*): desde que llega hasta la primera vez que corre. Es lo que siente quien teclea y espera ver una letra.
- **Rendimiento** (*throughput*): cuántos procesos terminan por unidad de tiempo.
- **Equidad** (*fairness*): que nadie se quede esperando mucho más de lo que le toca, y que nadie se muera de hambre.

Ninguna política gana en todo. Y eso se ve mejor con números, así que el capítulo usa una sola carga, la misma para todas las políticas. Son cinco procesos de juguete, con tiempos en milisegundos (ms) y la prioridad 1 como la más alta:

| Proceso | Llega en | Ráfaga | Prioridad |
|---|---|---|---|
| A | 0 | 8 | 3 |
| B | 1 | 4 | 1 |
| C | 2 | 9 | 4 |
| D | 3 | 5 | 2 |
| E | 4 | 2 | 5 |

En total son 28 ms de trabajo: si la CPU nunca se queda ociosa, el último proceso termina en el milisegundo 28 con cualquier política. Lo que cambia es el orden, y el orden reparte la espera. El **diagrama de Gantt** (*Gantt chart*) es una barra de tiempo en la que cada tramo muestra quién usó la CPU: es la figura de todo el capítulo.

## FCFS y el efecto convoy

La regla más simple es **FCFS** (*First-Come, First-Served*, primero en llegar, primero en ser atendido): una cola, sin expropiar. El que llega espera su turno y, cuando corre, corre hasta terminar.

*Diagrama: **La misma carga, tres políticas.** Arriba, los cinco procesos con su llegada, su ráfaga y su prioridad. Debajo, tres diagramas de Gantt con el mismo eje de tiempo, de 0 a 28 ms: FCFS (A, B, C, D, E en el orden de llegada), SJF (A, E, B, D, C) y SRTF (A parte en el milisegundo 1 y reanuda en el 12). Bajo cada barra están los tres promedios: retorno, espera y respuesta.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/05-planificacion.html#05-diagrama-1))

Con la carga del capítulo, FCFS da A de 0 a 8, B de 8 a 12, C de 12 a 21, D de 21 a 26 y E de 26 a 28. Los promedios son de 17,0 ms de retorno, 11,4 ms de espera y 11,4 ms de respuesta (en FCFS, un proceso espera lo mismo que tarda en responder, porque cuando empieza ya no se detiene). Es justa en el orden de llegada, simple de programar y mala si hay una ráfaga larga delante.

Esa es la trampa del **efecto convoy** (*convoy effect*): un proceso largo que ocupa la CPU hace esperar a una fila de procesos cortos, como un camión lento en una carretera de un carril. Si en lugar de A de 8 ms, el primero en llegar fuera de 24 ms y los otros cuatro, de 2, 2, 1 y 3 ms, FCFS daría una espera promedio de 19,4 ms entre los cinco, mientras que SRTF la deja en 2,4 ms.

> **Laboratorio interactivo: Simulador de planificación: carga procesos con su llegada y su ráfaga, elige el algoritmo y mira el diagrama de Gantt y los tiempos promedio**
>
> Elige FCFS y la carga A–E: debes ver los promedios de 17,0, 11,4 y 11,4 ms. Cambia la ráfaga de A de 8 a 30 y mira cómo crece la espera de todos. Pulsa «Probar el efecto convoy» y compara FCFS con SRTF. Después edita llegadas, ráfagas y prioridades a tu gusto: el simulador te dice cuál política gana en espera y cuál en respuesta.
>
> Todo se mide en milisegundos enteros. En Round Robin, el proceso que llega entra a la cola antes que el que acaba de agotar su cuanto. Prueba cambiar una ráfaga o una llegada y fíjate qué política cambia más.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/05-planificacion.html#05-lab-1

## SJF y SRTF: la menor espera, imposibles sin adivinar el futuro

Si se pudiera elegir, convendría atender primero al más corto. Es la regla de **SJF** (*Shortest Job First*, el trabajo más corto primero), sin expropiar: cuando la CPU queda libre, entra el listo con la ráfaga más corta. Con la carga del capítulo: A (el único que hay en el milisegundo 0) corre de 0 a 8; luego, de los cuatro que ya llegaron, E (2 ms), B (4), D (5) y C (9) en ese orden. Los promedios bajan a 13,8 ms de retorno y 8,2 ms de espera.

La versión que expropia se llama **SRTF** (*Shortest Remaining Time First*, el menor tiempo restante primero): cada vez que llega un proceso, se compara lo que le falta al que corre con la ráfaga del recién llegado, y gana el menor. Aquí B llega en el milisegundo 1 con 4 ms y A todavía debe 7: A cede, B corre de 1 a 5, y A solo vuelve cuando nadie más corto lo supera, de 12 a 19. Los promedios son los mejores del capítulo: 12,2 ms de retorno, 6,6 de espera y 4,4 de respuesta.

SJF es **óptimo** (*optimal*) para el tiempo de espera promedio cuando todos los procesos llegan a la vez: no existe un orden que lo deje más bajo. Con llegadas escalonadas, como en esta carga, ya no lo es, porque no puede quitarle la CPU a A: SJF da 8,2 ms de espera y SRTF, 6,6, que es el mínimo posible. La demostración es la intuición de la caja de la tienda: dejar pasar a quien lleva una barra antes que a quien lleva un carrito lleno ahorra más espera total que la que cuesta. Pero tienen dos problemas:

1. **Hay que conocer la ráfaga** antes de que ocurra, y nadie la sabe. Los sistemas reales la estiman con un **promedio exponencial** de las ráfagas anteriores: la predicción siguiente es τ(n+1) = α · t(n) + (1 − α) · τ(n), donde t(n) es la ráfaga que acaba de medirse y α pesa cuánto se confía en lo último que ocurrió.
2. **Los largos pueden esperar sin fin** (*starvation*, inanición): si siguen llegando procesos cortos, uno largo nunca corre. En la carga del capítulo, C, el de 9 ms, corre al final en SJF y en SRTF.

## Round Robin y el tamaño del cuanto

Para que nadie espere sin fin y para que todos respondan pronto, está **Round Robin** (*RR*, turno rotatorio): cada proceso corre como máximo un **cuanto** o **quantum** (*time slice*, rebanada de tiempo), y si no termina, vuelve al final de la cola. Lo que fuerza el cambio es el temporizador: cuando el cuanto se agota, llega una interrupción del reloj, el núcleo guarda al proceso y pasa al siguiente (la interrupción y el cambio de modo son las del [capítulo de Arquitectura sobre interrupciones y privilegios](https://aaramirez.github.io/arquitectura-del-computador/13-interrupciones-y-privilegios.html)).

*Diagrama: **Un cuanto que se agota, paso a paso.** Cuatro participantes: el proceso A en modo usuario, el temporizador, el núcleo con su planificador y el proceso B. ① A calcula. ② El temporizador interrumpe cuando se acaba el cuanto de A. ③ El núcleo guarda los registros de A en su bloque de control. ④ El planificador pone a A al final de la cola de listos y elige a B. ⑤ El núcleo restaura los registros de B y su tabla de páginas. ⑥ Una instrucción de regreso devuelve el control a B, en modo usuario. A la derecha, las tres fases: entrada, decisión y cambio, y salida.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/05-planificacion.html#05-diagrama-2))

Un detalle de la cola: si un proceso llega justo cuando otro agota su cuanto, quien llega entra a la cola **antes**. Con esa regla y un cuanto de 2 ms, la carga del capítulo da este orden: A 0–2, B 2–4, C 4–6, A 6–8, D 8–10, E 10–12, B 12–14, C 14–16, A 16–18, D 18–20, C 20–22, A 22–24, D 24–25 y C 25–28. Son 13 cambios de proceso. La respuesta promedio es de 2,8 ms, mucho mejor que los 11,4 de FCFS, y el retorno promedio sube a 18,6 ms, el peor del capítulo.

*Diagrama: **Round Robin con tres cuantos.** Tres diagramas de Gantt de la misma carga. Con cuanto de 1 ms, la barra se parte en 28 tajadas y hay 25 cambios de proceso; la respuesta promedio es de 1,2 ms. Con 2 ms hay 13 cambios y 2,8 ms de respuesta. Con 4 ms hay 8 cambios y 6,0 ms. En los tres el retorno promedio es de 18,6 ms y la espera, de 13,0 ms.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/05-planificacion.html#05-diagrama-3))

El tamaño del cuanto es el dilema de Round Robin. Cada cambio de proceso cuesta: se guardan y restauran registros, se cambia la tabla de páginas y se enfría la caché (los costos están en el capítulo de [Memoria virtual](https://aaramirez.github.io/sistemas-operativos/09-memoria-virtual.html) y en el de [Arquitectura sobre la caché](https://aaramirez.github.io/arquitectura-del-computador/12-la-cache.html)). Con un cuanto muy corto, la CPU se va en cambiar de proceso; con uno muy largo, Round Robin se vuelve FCFS: con un cuanto de 9 ms o más, ninguna ráfaga de la carga se parte y se obtiene exactamente FCFS. Los sistemas reales eligen cuantos de unos pocos milisegundos a unas decenas, de modo que el costo del cambio, de microsegundos, quede por debajo de una fracción pequeña del cuanto.

Hay una sorpresa con esta carga: el retorno de Round Robin es 18,6 ms con cuantos de 1, 2 y 4, pero con un cuanto de 3 ms sube a 20,2 y con uno de 5 baja a 18,2. No existe una relación simple entre el cuanto y el retorno. Lo que sí es predecible es la respuesta, que crece con el cuanto (1,2; 2,8; 6,0 ms), y la cantidad de cambios, que baja (25, 13, 8).

> **Laboratorio interactivo: Mueve el cuanto de Round Robin de 1 a 100 ms y mira cómo cambian la respuesta y el costo de los cambios de contexto**
>
> Mueve el cuanto con la barra y mira el diagrama de Gantt, el número de cambios y la respuesta promedio. Sube el costo de cada cambio de contexto y mira qué fracción de la CPU se pierde con un cuanto de 1 ms. Busca el cuanto a partir del cual Round Robin da lo mismo que FCFS.
>
> Carga A–E del curso (28 ms de trabajo). El costo del cambio se suma aparte de los promedios, para ver el precio sin mover las demás cifras. En la gráfica, la línea azul es la respuesta promedio y la roja, la CPU perdida; las dos comparten la escala de la izquierda en ms y de la derecha en %.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/05-planificacion.html#05-lab-2

### El sistema de juguete gana su planificador

El sistema de juguete del curso ya tiene procesos e hilos. Ahora recibe una **cola de listos** y un planificador **Round Robin con cuanto de 2 ms**. El temporizador del computador del curso interrumpe cada milisegundo; el manejador descuenta del cuanto del proceso en ejecución, y cuando llega a cero llama al planificador, que guarda los registros en el TCB (*Thread Control Block*, bloque de control del hilo, desde el [capítulo 4](https://aaramirez.github.io/sistemas-operativos/04-hilos.html)), mueve el proceso al final de la cola y restaura los del siguiente. Un proceso también puede ceder voluntariamente con la llamada **`yield`**, la número 10 de su tabla: pasa al final de la cola sin esperar a que el temporizador lo obligue. Con esto, `init`, `consola` y `lista` comparten la CPU y, aunque `lista` solo suma cinco números, la consola sigue respondiendo.

## Prioridades, inanición y envejecimiento

A veces no todos los procesos valen lo mismo: el que atiende el teclado importa más que el que reindexa archivos. Con **prioridades** (*priorities*), cada proceso lleva un número y la CPU es del listo más importante (en este capítulo, siguiendo la costumbre de Unix, un número **menor** es más urgente: la prioridad 1 es la más alta). Puede ser sin expropiar, o con expropiación, en cuyo caso un recién llegado más urgente le quita la CPU al que corre.

*Diagrama: **Prioridades con y sin expropiación.** Dos diagramas de Gantt con la prioridad de cada proceso (A 3, B 1, C 4, D 2, E 5). Sin expropiación: A corre de 0 a 8 aunque B, más urgente, llegue en el 1; luego B, D, C y E. Con expropiación: B le quita la CPU a A en el milisegundo 1 y, cuando B termina, D, más urgente que A, corre antes que él. E, la menos urgente, corre al final en los dos casos.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/05-planificacion.html#05-diagrama-4))

Con la carga del capítulo, sin expropiar: A 0–8, B 8–12, D 12–17, C 17–26 y E 26–28, con 16,2 ms de retorno y 10,6 de espera. Con expropiación: A 0–1, B 1–5, D 5–10, A 10–17, C 17–26 y E 26–28, con 15,2 y 9,6 ms, y una respuesta de 7,8 ms. SJF es en realidad un caso particular de prioridades: la prioridad es la duración de la ráfaga.

El problema es el mismo de SJF: la **inanición** (*starvation*), un proceso de baja prioridad que nunca corre porque siempre hay uno más urgente. E tuvo suerte aquí porque la carga es finita; en un sistema real, con procesos llegando sin parar, esperaría para siempre. El remedio es el **envejecimiento** (*aging*): cada cierto tiempo de espera, el núcleo le sube un punto de prioridad al proceso. Si E espera lo suficiente, termina siendo el más urgente y corre.

## La cola multinivel con retroalimentación (MLFQ): aprender del comportamiento del proceso

SJF necesita conocer el futuro; Round Robin trata igual al que teclea y al que calcula. La **cola multinivel con retroalimentación** (*Multi-Level Feedback Queue*, **MLFQ**), inventada en el sistema CTSS (*Compatible Time-Sharing System*) del MIT en los años sesenta y descrita con claridad en el libro de Arpaci-Dusseau, aprende de lo que ve. Sus reglas, en versión corta:

1. Hay varias colas con prioridades distintas. El planificador siempre elige de la cola más alta que tenga un proceso listo, y dentro de cada cola reparte con Round Robin.
2. Un proceso nuevo entra en la cola más alta.
3. Si un proceso **agota su cuanto**, baja a la cola siguiente: parece un proceso de cálculo.
4. Si **se bloquea antes de agotarlo** (esperando una tecla, un disco), se queda donde está: parece un proceso interactivo.
5. Cada cierto tiempo, el **refuerzo de prioridad** (*priority boost*) devuelve a todos a la cola más alta.

*Diagrama: **MLFQ con tres colas.** Q0 tiene cuanto de 2 ms, Q1 de 4 ms y Q2 de 8 ms. Un proceso nuevo entra en Q0; una flecha baja a la cola siguiente cuando agota el cuanto, otra lo deja en su cola si se bloquea antes, y una flecha punteada devuelve todos a Q0 en el refuerzo. El planificador elige siempre de la cola más alta con procesos listos.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/05-planificacion.html#05-diagrama-5))

La belleza de estas reglas es que el proceso interactivo nunca avisa que lo es, pero se porta como tal y por eso se queda arriba, y el de cálculo se hunde hasta Q2, donde corre cuando nadie más quiere la CPU. Las dos últimas reglas existen por los problemas que traen las anteriores. Sin el refuerzo, un proceso de cálculo en Q2 sufre inanición si hay suficientes interactivos; con él, tiene su turno aunque sea breve. Y un proceso **tramposo** puede pedir una E/S justo antes de agotar el cuanto, una y otra vez, para quedarse siempre en Q0 con casi toda la CPU; la defensa es contar el tiempo total que lleva en una cola, se bloquee o no, y bajarlo cuando suma un cuanto.

> **Laboratorio interactivo: MLFQ en acción: un proceso interactivo y uno de cálculo compiten, y mira cómo el planificador los separa**
>
> Con los valores iniciales, un proceso interactivo (1 ms de CPU y 3 de espera) compite con uno de cálculo: mira cómo uno se queda en Q0 y el otro baja a Q2. Sube a cuatro interactivos y observa cómo el de cálculo casi no corre; activa el refuerzo y míralo volver a Q0. Agrega el tramposo y luego la regla anti-trampa.
>
> Tres colas con cuantos de 2, 4 y 8 ms. Todo proceso nace en Q0; al agotar el cuanto baja una cola, y al bloquearse antes se queda. Un borde naranja marca el instante del refuerzo, cuando todos vuelven a Q0. El interactivo y el de cálculo del capítulo son los dos primeros renglones.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/05-planificacion.html#05-lab-3

Con cuatro interactivos y sin refuerzo, el proceso de cálculo recibe 2 de los 80 ms del laboratorio, un 2,5 %; con un refuerzo cada 20 ms recibe 8 ms, un 10 %. Con un interactivo y un tramposo, sin la regla el tramposo recibe 39 de los 80 ms (49 %) y el de cálculo, 21 (26 %); con la regla, el tramposo baja a 30 ms y el de cálculo sube a 36 (45 %). La regla tiene un costo: castiga también al interactivo honesto, que gasta 2 ms en total y baja de cola hasta el próximo refuerzo (de 20 a 14 ms de CPU en este caso).

## Planificadores reales: CFS y EEVDF en Linux, prioridades dinámicas en Windows

Los sistemas reales mezclan las ideas anteriores. Linux distingue clases de planificación (*scheduling classes*): `SCHED_OTHER`, la normal, para casi todo; `SCHED_FIFO` y `SCHED_RR`, de **tiempo real** (*real time*: el sistema se compromete a atender cada tarea dentro de un plazo) con prioridades fijas; y `SCHED_DEADLINE`, que reserva tiempo con plazos. Para los procesos normales, de 2007 a 2023 usó **CFS** (*Completely Fair Scheduler*, planificador completamente justo), de Ingo Molnár, que dejó de pensar en colas y cuantos fijos. Su idea es llevar la cuenta del **tiempo virtual de ejecución** (`vruntime`) de cada tarea y correr siempre la que menos haya gastado. Las tareas viven en un árbol ordenado por `vruntime` y la de más a la izquierda es la siguiente.

La prioridad entra por el **nice** (*nice value*, «amabilidad»: cuanto más alto, más le cede el proceso a los demás), un valor de −20 a 19 que se traduce en un **peso**: nice 0 pesa 1024 y nice 19, 15. El `vruntime` de una tarea crece como el tiempo real multiplicado por 1024 y dividido por su peso: la de nice 19 avanza unas 68 veces más rápido que la de nice 0, y por eso se le da turno muy pocas veces. Es lo que verás en la práctica de abajo.

*Diagrama: **CFS: corre el que menos tiempo virtual ha gastado.** Cuatro tareas con su `vruntime`: B es la menor y corre ahora, seguida de C y A. D tiene nice 19, con un peso de 15 frente a 1024, de modo que su `vruntime` crece mucho más deprisa y recibe muy poca CPU. Al terminar su turno, la tarea vuelve a ocupar su lugar según el nuevo valor.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/05-planificacion.html#05-diagrama-6))

### Práctica (en la terminal): Lanza dos cálculos largos con distinta prioridad y mira cuánta CPU recibe cada uno

Vas a crear dos procesos que no hacen más que girar en un ciclo, los fuerzas a competir por el mismo núcleo y comparas cuánto tiempo de CPU acumula cada uno en cinco segundos. Los comandos solo tocan los procesos que lanzas tú; al final los detienes.

```
# Windows (PowerShell)
$a = Start-Process powershell -ArgumentList '-NoProfile','-Command','while($true){}' -PassThru -WindowStyle Hidden
$b = Start-Process powershell -ArgumentList '-NoProfile','-Command','while($true){}' -PassThru -WindowStyle Hidden
$a.ProcessorAffinity = 1; $b.ProcessorAffinity = 1; $b.PriorityClass = 'Idle'
Start-Sleep 5
Get-Process -Id $a.Id,$b.Id | Select-Object Id,PriorityClass,TotalProcessorTime
Stop-Process -Id $a.Id,$b.Id

# macOS
for i in $(seq $(sysctl -n hw.ncpu)); do nice -n 0 yes > /dev/null & done
nice -n 19 yes > /dev/null &
sleep 5
ps -o pid,nice,pcpu,time,command -p "$(jobs -p | paste -sd, -)"
kill $(jobs -p)

# Linux
taskset -c 0 nice -n 0 sh -c 'while :; do :; done' &
taskset -c 0 nice -n 19 sh -c 'while :; do :; done' &
sleep 5
ps -o pid,ni,pcpu,time,cmd -p "$(jobs -p | paste -sd, -)"
kill $(jobs -p)
```

1. Compara el tiempo de CPU (`TotalProcessorTime` en Windows, `TIME` en macOS y Linux) de los dos procesos.
2. En otra terminal, mira `top` (o el Administrador de tareas en Windows) mientras corren, y repítelo con solo uno de los dos procesos.

**Qué observar:** que el proceso de prioridad normal se queda con casi todo el núcleo y el de prioridad baja recibe migajas, pero no cero: en Linux, `nice 19` recibe alrededor del 1,4 % frente a `nice 0` (los pesos de arriba son 15 contra 1024). Y que con un solo proceso, la prioridad no importa: recibe el 100 % de todos modos.

Desde Linux 6.6, en 2023, CFS fue reemplazado por **EEVDF** (*Earliest Eligible Virtual Deadline First*, primero el de plazo virtual más temprano entre los elegibles), basado en un artículo de 1995. Cada tarea recibe una parte justa y, además, un **plazo virtual** proporcional a su rebanada de tiempo (en versiones posteriores, una tarea puede pedir su propia rebanada): las tareas con rebanadas cortas, como las interactivas, tienen plazos cercanos y corren antes, sin que haya que adivinar nada con heurísticas. La idea es la misma, la justicia en tiempo virtual, pero con una noción explícita de latencia.

Windows usa un esquema de prioridades más parecido a MLFQ: 32 niveles, del 0 al 31, donde 16 a 31 son de tiempo real y 1 a 15 son «dinámicas». Una **prioridad dinámica** significa que el núcleo la sube temporalmente cuando un hilo termina una E/S o cuando su ventana pasa a primer plano, y la baja de a poco mientras consume cuantos. Dentro de cada nivel, reparte con Round Robin. El Administrador de tareas muestra la «clase de prioridad» que tú puedes cambiar, y el núcleo hace el resto.

> **Un caso real.** El planificador «O(1)» de Linux, de 2003, se basaba en prioridades y en heurísticas para adivinar qué programas eran interactivos. En 2007 lo reemplazó CFS, después de una discusión pública sobre por qué el escritorio se sentía lento bajo carga. Dieciséis años después, en 2023, CFS cedió su lugar a EEVDF, que maneja mejor la latencia de las tareas interactivas sin tantas heurísticas. La lección es que no hay planificador definitivo: cambia con las cargas de trabajo.

## Varios núcleos: afinidad, colas por núcleo y balanceo de carga (el tiempo real estricto está en Sistemas embebidos e IoT)

Con varios núcleos aparece una pregunta nueva: ¿una sola cola de listos para todos o una por núcleo? Una cola global es la más justa pero es un cuello de botella, porque todos los núcleos pelean por su cerrojo (el [capítulo 6](https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html) trata de eso). Por eso los sistemas reales tienen **una cola por núcleo** (*per-CPU run queue*), cada una con su planificador. Ganan velocidad y, además, **afinidad** (*affinity*): un proceso que vuelve al mismo núcleo encuentra sus datos todavía en la caché de ese núcleo. Se llama afinidad suave cuando el núcleo prefiere dejarlo donde estaba, y dura cuando el usuario lo exige con `taskset` en Linux o la afinidad del Administrador de tareas en Windows.

El costo es el desequilibrio: un núcleo puede tener diez procesos listos y otro, ninguno. El **balanceo de carga** (*load balancing*) lo corrige de dos maneras. Un núcleo ocioso **roba** trabajo de otro (*work stealing*), y cada cierto tiempo el núcleo mira la carga de sus vecinos y migra procesos. Migrar tiene un precio, la caché fría, así que el balanceador también considera la topología: prefiere migrar entre núcleos que comparten caché antes que entre procesadores distintos (los núcleos, las cachés y los dominios de energía están en el [capítulo de Arquitectura sobre muchos núcleos](https://aaramirez.github.io/arquitectura-del-computador/14-multinucleo-y-energia.html)).

El tiempo real **estricto**, en el que perder un plazo es una falla, usa planificadores propios con garantías demostrables, como *Rate Monotonic* y *Earliest Deadline First*; están en [Sistemas embebidos e IoT](https://aaramirez.github.io/sistemas-embebidos/temario.html).

## La idea clave

El planificador decide quién corre ahora, y toda decisión sacrifica una medida para mejorar otra. **FCFS** es simple pero sufre el efecto convoy; **SJF y SRTF** buscan la menor espera (SRTF la logra aun con llegadas escalonadas) pero necesitan adivinar la ráfaga y pueden dejar sin CPU a los largos; **Round Robin** da buena respuesta a costa de cambios de contexto, y su cuanto es un dilema entre capacidad de respuesta y desperdicio; las **prioridades** protegen lo urgente pero necesitan **envejecimiento** contra la inanición; y **MLFQ** aprende mirando cómo se porta cada proceso. Linux y Windows combinan todo esto con pesos, plazos y prioridades dinámicas, y reparten en una cola por núcleo con afinidad y balanceo. No hay un planificador óptimo para todo: cada algoritmo elige qué métrica sacrificar.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre el tiempo de espera y el de respuesta?**
  Respuesta: La espera es todo el tiempo que el proceso pasó listo sin correr, desde que llegó hasta que terminó. La respuesta es solo hasta la primera vez que corre. Con FCFS son iguales; con Round Robin la respuesta es mucho menor que la espera.
- **¿Por qué SRTF da la menor espera promedio de la carga A–E y por qué no se usa tal cual?**
  Respuesta: Porque dejar pasar primero al que le falta menos reduce la espera acumulada de todos (6,6 ms de promedio). No se usa tal cual porque el núcleo no conoce la ráfaga que le queda a cada proceso, solo puede estimarla, y porque los procesos largos pueden sufrir inanición.
- **Con la carga A–E y Round Robin, ¿qué pasa con la respuesta y con los cambios de proceso al pasar el cuanto de 2 a 4 ms?**
  Respuesta: La respuesta empeora, de 2,8 a 6,0 ms, y los cambios bajan de 13 a 8. El retorno promedio sigue en 18,6 ms.
- **¿Cómo evita el envejecimiento la inanición?**
  Respuesta: Sube poco a poco la prioridad de un proceso que lleva mucho tiempo esperando, hasta que se vuelve el más urgente y corre.
- **Un proceso pide E/S justo antes de agotar su cuanto una y otra vez. ¿Qué gana en MLFQ y cómo se le frena?**
  Respuesta: Se queda siempre en la cola más alta y se lleva casi toda la CPU. Se le frena contando el tiempo total que lleva en una cola, se bloquee o no, y bajándolo de cola cuando suma un cuanto.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un planificador de reparto proporcional como el *lottery scheduling* y cómo se compara con CFS?
   Pista: busca «lottery scheduling Waldspurger stride scheduling».
2. ¿Cómo se divide el tiempo entre contenedores con los *cgroups* de CPU (`cpu.weight` y `cpu.max`)?
   Pista: busca «cgroup v2 cpu.weight cpu.max».
3. ¿Por qué los planificadores de tiempo real usan prioridades fijas y qué garantiza *Rate Monotonic* sobre los plazos?
   Pista: busca «rate monotonic Liu Layland utilization bound».
4. ¿Cómo decide un procesador con núcleos de rendimiento y de eficiencia, como los híbridos de Intel y Apple, en cuál núcleo poner cada hilo?
   Pista: busca «Intel Thread Director hybrid scheduler».
5. ¿Qué son los planificadores en espacio de usuario que Linux permite cargar con `sched_ext`?
   Pista: busca «Linux sched_ext eBPF scheduler».

## Para saber más

### Para saber más

- [Operating Systems: Three Easy Pieces, «Scheduling: Introduction» y «Multi-Level Feedback Queue»](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-sched-mlfq.pdf) · el capítulo de MLFQ del libro, con las cinco reglas y el problema del tramposo, en inglés
- [Documentación del núcleo Linux: CFS Scheduler](https://docs.kernel.org/scheduler/sched-design-CFS.html) · el diseño de CFS contado por sus autores, en inglés
- [Documentación del núcleo Linux: EEVDF Scheduler](https://docs.kernel.org/scheduler/sched-eevdf.html) · el planificador que lo reemplazó en la versión 6.6, en inglés
- [Microsoft Learn: Scheduling Priorities](https://learn.microsoft.com/en-us/windows/win32/procthread/scheduling-priorities) · los niveles de prioridad de Windows y su aumento dinámico, en inglés

---

# Condiciones de carrera y cerrojos

*Dos hilos suman 1 al mismo contador mil veces cada uno. Debería quedar 2.000, y casi nunca queda. El motivo es que `contador++` no es una instrucción sino tres, y el planificador puede cortar a un hilo en medio. Este capítulo muestra la carrera, formula el problema de la sección crítica, prueba soluciones solo con software y llega a la que funciona: una instrucción atómica del hardware, el cerrojo que se construye sobre ella y el futex que lo hace rápido.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html.

El material de Computación está en proceso de curado: puede tener errores.

## Una condición de carrera: `contador++` no es una instrucción

Al final del capítulo de hilos quedó una pregunta abierta: dos hilos de un mismo proceso comparten el montículo y los datos, y por eso pueden tocar la misma variable al mismo tiempo. Veamos qué pasa.

> **Imagínalo así.** Dos cajeros de un banco atienden a dos clientes que depositan en la misma cuenta, que tiene 100. Cada cajero **lee** el saldo en su pantalla, **suma** el depósito de cabeza y **escribe** el resultado. Si los dos leen 100 antes de que el otro escriba, uno escribe 110 y el otro 120: la cuenta queda con 120 en vez de 130, y un depósito desapareció sin que nadie viera un error.

Eso mismo pasa con el programa más corto posible. Dos hilos ejecutan, cada uno, `contador++` mil veces con una variable `contador` que parte en 0. Debe quedar 2.000. En el computador del curso, `contador++` es una secuencia de tres instrucciones:

```
lw   t0, (contador)     # lee el valor de la memoria a un registro
addi t0, t0, 1          # le suma 1 en el registro
sw   t0, (contador)     # escribe el resultado en la memoria
```

El `(contador)` está simplificado: en el procesador real la dirección de `contador` ya estaría en otro registro, y ese sería el que va entre paréntesis.

El registro `t0` es propio de cada hilo (el núcleo lo guarda y lo restaura al cambiar de hilo), pero `contador` está en la memoria compartida. Si el temporizador corta a un hilo entre el `lw` y el `sw`, el otro puede leer, sumar y escribir, y cuando el primero retome, escribirá un valor viejo encima.

*Diagrama: **Cómo se pierde un incremento.** Tres participantes: el hilo A, la memoria con `contador` y el hilo B. ① A lee `contador`: 0. Se le agota el cuanto. ② B lee `contador`: también 0. ③ B suma 1 en su registro. ④ B escribe 1. ⑤ A retoma con su valor viejo y suma 1: su registro vale 1. ⑥ A escribe 1 y pisa el valor de B. Dos incrementos, un resultado de 1 en vez de 2.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html#06-diagrama-1))

Una **condición de carrera** (*race condition*) es un error cuyo resultado depende del orden en que se intercalan los hilos. Es la clase de error más traicionera porque casi nunca se repite igual: el programa pasa mil pruebas y falla en producción un martes, y al intentar reproducirlo en el depurador, que cambia los tiempos, desaparece. Cada intercalación posible es un resultado posible: el laboratorio las recorre.

> **Laboratorio interactivo: Carrera visible: dos hilos incrementan un contador mil veces, intercala sus instrucciones paso a paso y encuentra el resultado incorrecto**
>
> Con «Uno entero y luego el otro» el contador termina en 2.000. Con «Alternar cada k instrucciones» y k = 2 termina en 1.000. Prueba k = 3 y mira por qué da bien. Elige «El peor caso posible» para ver el mínimo, 2. Corre 20 veces al azar y compara los resultados, y luego activa el cerrojo.
>
> Cada hilo hace `contador++` el número de veces que pides. Sin cerrojo, ese incremento son tres instrucciones (`lw`, `addi`, `sw`) y el resultado correcto es el doble de los incrementos. Con el cerrojo se agregan la toma y la liberación. Un paso en que un hilo gira esperando el cerrojo cuenta como instrucción, pero no avanza.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html#06-lab-1

Lo que muestra el laboratorio es sorprendente: el resultado va de 2.000 (correcto) a un mínimo de **2**. Se puede construir una intercalación en que un hilo lee 0 al principio, el otro hace 999 incrementos, el primero escribe 1, el segundo lee ese 1, el primero hace los otros 999 y el segundo escribe 2. De 2.000 incrementos, solo quedaron dos.

### Práctica (en la terminal): Corre el contador de dos hilos sin cerrojo y con cerrojo

Vas a guardar un programa de Python que hace lo mismo que el laboratorio, con una pausa entre leer y escribir para forzar el cambio de hilo, y a correrlo tres veces. Guárdalo como `carrera.py`. Solo lee y escribe una variable en memoria.

```
import threading
import time

contador = 0
cerrojo = threading.Lock()

def sumar(n, con_cerrojo):
    global contador
    for _ in range(n):
        if con_cerrojo:
            with cerrojo:
                valor = contador
                time.sleep(0)
                contador = valor + 1
        else:
            valor = contador
            time.sleep(0)
            contador = valor + 1

def correr(con_cerrojo, n=1000):
    global contador
    contador = 0
    hilos = [threading.Thread(target=sumar, args=(n, con_cerrojo)) for _ in range(2)]
    t0 = time.perf_counter()
    for h in hilos:
        h.start()
    for h in hilos:
        h.join()
    return contador, time.perf_counter() - t0

for _ in range(3):
    a, ta = correr(False)
    b, tb = correr(True)
    print(f"sin cerrojo: {a} ({ta*1000:.1f} ms)   con cerrojo: {b} ({tb*1000:.1f} ms)   esperado: 2000")
```

```
# Windows (PowerShell)
python carrera.py

# macOS y Linux
python3 carrera.py
```

**Qué observar:** que sin cerrojo el resultado es menor de 2.000 y cambia de una corrida a otra (en una prueba salió 1.280 y 1.000), y que con cerrojo siempre es 2.000, pero tarda más: los hilos se turnan. Sin el `time.sleep(0)`, CPython (la implementación estándar de Python) casi nunca muestra la carrera, porque su cerrojo global del intérprete (el GIL, *Global Interpreter Lock*) corta a los hilos solo en puntos concretos: el error sigue ahí, escondido, y aparece en otros lenguajes o en las versiones de Python sin GIL.

## El problema de la sección crítica: exclusión mutua, progreso y espera acotada

El trozo de código que toca un dato compartido y que no se puede intercalar con otro hilo se llama **sección crítica** (*critical section*). En el ejemplo, son las tres instrucciones del `contador++`. El problema es diseñar un protocolo para que los hilos las ejecuten **de uno en uno**. Cada hilo repite este ciclo: una **sección de entrada** (*entry section*) que pide permiso, la sección crítica, una **sección de salida** (*exit section*) que avisa, y el resto del código.

*Diagrama: **El ciclo de un hilo y los tres requisitos.** Cuatro cajas en ciclo: sección de entrada, sección crítica, sección de salida y resto del código. Debajo, los tres requisitos de una solución correcta: exclusión mutua, progreso y espera acotada.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html#06-diagrama-2))

Una solución es correcta si cumple tres requisitos:

1. **Exclusión mutua** (*mutual exclusion*): como máximo un hilo está dentro de la sección crítica.
2. **Progreso** (*progress*): si nadie está dentro y alguien quiere entrar, la decisión de quién entra la toman solo los que quieren entrar, y no se pospone para siempre. Un protocolo que deje a todos esperando a que otro avise falla aquí.
3. **Espera acotada** (*bounded waiting*): existe un límite de cuántas veces otros hilos pueden entrar antes que uno que lleva esperando. Sin él, un hilo puede sufrir **inanición** (*starvation*): esperar sin fin mientras otros pasan una y otra vez.

Cumplir el primero es fácil, ¡basta con que nadie entre nunca! Lo difícil es cumplir los tres sin suponer nada sobre la velocidad de los hilos ni sobre cuántos procesadores hay. La salida más ingenua, apagar las interrupciones mientras se está dentro, evita que el temporizador corte al hilo, y los núcleos monoprocesador lo hacían así por dentro. Pero no sirve en un sistema con varios núcleos (el otro núcleo sigue corriendo), y si un programa de usuario pudiera apagarlas, un error suyo congelaría la máquina entera.

## Soluciones solo con software: el algoritmo de Peterson y por qué falla en procesadores modernos

¿Se puede resolver con variables normales y nada más? Para dos hilos, sí: el matemático Theodorus Dekker lo hizo en los años sesenta, y en 1981 Gary Peterson publicó una versión de pocas líneas. Cada hilo `i` (con `j` el otro) usa dos variables compartidas: `flag[i]`, una bandera que dice «quiero entrar», y `turn`, que dice a quién le toca ceder.

```
flag[i] = true            // quiero entrar
turn = j                  // pero, si el otro también quiere, le cedo el turno
while (flag[j] && turn == j) ;     // espero mientras el otro quiera y sea su turno
    /* sección crítica */
flag[i] = false           // ya salí
```

La idea es cortés: «tú primero». Si solo uno quiere entrar, `flag[j]` es falso y pasa. Si los dos quieren, los dos escriben `turn`, y el que lo escribió **último** es el que cede, porque `turn` queda apuntando a él. Entra el otro. Cumple los tres requisitos para dos hilos: la exclusión mutua porque nunca pueden valer a la vez `turn == 0` y `turn == 1`, el progreso porque si el otro no quiere, `flag[j]` es falso, y la espera acotada porque, cuando uno sale, el otro entra antes de que el primero pueda volver a pasar.

*Diagrama: **Peterson y su punto débil.** Arriba, el código de cada hilo y las tres variables compartidas: `flag[0]`, `flag[1]` y `turn`. Abajo, el fallo con memoria reordenada: cada hilo guarda sus escrituras en un búfer y lee la bandera del otro antes de que llegue; los dos leen falso y entran juntos.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html#06-diagrama-3))

El problema aparece al llevarlo a un procesador real. Para el algoritmo, **el orden importa**: las escrituras a `flag[i]` y a `turn` deben ser visibles para el otro hilo antes de que este lea. Pero los procesadores modernos tienen **búferes de escritura** (*store buffers*): una escritura se queda en una cola privada del núcleo y llega a la memoria compartida un poco después, y mientras tanto el núcleo ya puede leer otras direcciones. En x86 (la familia de procesadores de Intel y AMD), una lectura puede adelantarse a una escritura anterior a otra dirección; en ARM (*Advanced RISC Machines*) y en RISC-V (*Reduced Instruction Set Computer Five*, el conjunto de instrucciones abierto del curso) se puede reordenar casi todo. Y los compiladores también reordenan. Con eso, los dos hilos pueden escribir su bandera, leer la del otro **antes** de que la escritura del otro llegue, ver `false` y entrar juntos.

> **Laboratorio interactivo: El algoritmo de Peterson animado, primero con memoria secuencial y luego con reordenamiento, y el momento en que falla**
>
> Con la memoria normal, avanza los hilos en el orden que quieras (o pulsa «Un paso al azar» muchas veces): nunca entran los dos. Activa el reordenamiento y pulsa «Guion que rompe Peterson»: los dos leen false y entran. Después reinicia y prueba a vaciar el búfer del hilo 0 antes de que lea el hilo 1.
>
> Cada hilo i ejecuta una sola vuelta de Peterson: pone su bandera, cede el turno al otro y espera mientras el otro quiere entrar y es su turno. Primero prueba con la memoria normal y elige quién avanza como quieras: nunca entrarán los dos. Luego activa el reordenamiento y pulsa «Guion que rompe Peterson».
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html#06-lab-2

Se puede arreglar con **barreras de memoria** (*memory fences*), instrucciones que prohíben reordenar a través de ellas, y con eso Peterson vuelve a funcionar. Pero lo importante es la lección: con memoria normal y reordenamientos, los algoritmos «solo con software» son frágiles, funcionan para dos hilos y se complican con más. Los sistemas reales usan otra cosa. Cómo se definen los reordenamientos que permite cada procesador, y cómo hablar de ellos con precisión (los **modelos de memoria**), está en [Computación paralela y GPU](https://aaramirez.github.io/computacion-paralela/temario.html).

## Ayuda del hardware: *test-and-set*, intercambio y *compare-and-swap*

La salida es que el hardware ofrezca una operación de **leer y escribir una dirección de memoria como un solo paso indivisible**: una **operación atómica** (*atomic operation*). Mientras se ejecuta, ningún otro núcleo puede meterse entre la lectura y la escritura. Las tres clásicas son:

- **Test-and-set**: escribe 1 en una variable y devuelve el valor que tenía antes.
- **Intercambio** (*swap*, `xchg` en los procesadores x86 de Intel y AMD): intercambia el contenido de un registro con el de una dirección de memoria.
- **Compare-and-swap** (*CAS*, comparar e intercambiar): «si la memoria vale lo que espero, ponle este valor nuevo; si no, no hagas nada, y dime si lo logré». Es la base de casi toda la programación sin cerrojos. En x86 es `lock cmpxchg`; en ARM, una pareja `ldxr`/`stxr` o la instrucción `cas`.

En RISC-V, el computador del curso las tiene dentro de la extensión «A» (*atomic*, atómica): `lr.w` y `sc.w` forman una pareja de lectura reservada y escritura condicionada, y las **AMO** (*Atomic Memory Operations*, operaciones atómicas de memoria) hacen el intercambio directamente. La que usa el curso es **`amoswap.w`**: lee la palabra de memoria, la guarda en el registro destino y escribe en memoria el valor de otro registro, todo como una sola operación. Con ella, un cerrojo cabe en tres instrucciones:

```
        li    t0, 1
espera: amoswap.w t1, t0, (a0)   # t1 = cerrojo; cerrojo = 1, sin que nadie se meta en medio
        bnez  t1, espera         # si t1 era 1, el cerrojo ya estaba tomado: reintenta
        ...                      # sección crítica
        amoswap.w x0, x0, (a0)   # cerrojo = 0: lo libera
```

Si el cerrojo valía 0, el intercambio devuelve 0 y deja 1: **lo tomaste**. Si valía 1, devuelve 1 y deja 1 (no cambió nada): lo tiene otro y hay que reintentar. Es exactamente el protocolo de «tomo la llave del baño si está colgada», pero con una sola operación indivisible para mirar y tomar. (La versión de la especificación agrega los bits `aq` y `rl`, de orden de memoria, para que las instrucciones de la sección crítica no se escapen por encima ni por debajo del cerrojo).

*Diagrama: **Un cerrojo con `amoswap.w`.** Cuatro pasos en orden entre dos hilos, cada uno con el valor del cerrojo antes, la instrucción atómica, qué pasa y el valor después. ① A toma el cerrojo (0 → 1). ② B intenta y ve 1: sigue girando. ③ A lo libera (→ 0). ④ B lo toma.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html#06-diagrama-4))

La operación **lee y escribe en un solo paso** gracias a la coherencia de la caché: el núcleo que ejecuta una AMO consigue la línea de caché en exclusiva y no la suelta hasta terminar. Por eso las atómicas cuestan más que una escritura común, y por eso no deben usarse sin necesidad (el protocolo de coherencia está en el [capítulo de Arquitectura sobre la caché](https://aaramirez.github.io/arquitectura-del-computador/12-la-cache.html) y el de [muchos núcleos](https://aaramirez.github.io/arquitectura-del-computador/14-multinucleo-y-energia.html)).

## Cerrojos de espera activa (*spinlocks*) frente a cerrojos que duermen

El cerrojo de arriba es un **cerrojo de espera activa** (*spinlock*): el hilo que no lo consigue **gira** en un ciclo, preguntando y preguntando, y gasta CPU (*Central Processing Unit*, unidad central de procesamiento) mientras espera. Es perfecto cuando la sección crítica es cortísima (unas pocas instrucciones) y no hay manera de que el hilo que tiene el cerrojo se duerma. Es lo que el propio núcleo usa para proteger sus estructuras, como la cola de listos del capítulo anterior, en las que además se apagan las interrupciones mientras se tiene el cerrojo.

En un programa de usuario, girar es un desperdicio: si el hilo que tiene el cerrojo fue sacado de la CPU por el planificador, el que gira malgasta todo su cuanto sin que el otro pueda avanzar. Para eso están los **cerrojos que duermen** (*sleeping locks*, *mutex*, de *mutual exclusion*): si no se consigue el cerrojo, el hilo se **bloquea**, sale de la cola de listos y el núcleo lo despierta cuando el cerrojo se libera. Cuesta más, porque dormir y despertar implican llamadas al sistema y cambios de contexto, pero la CPU queda libre para quien pueda usarla.

La regla práctica: **gira si lo que vas a esperar es menos que lo que cuesta dormir** (unos microsegundos), y duerme si es más. Los cerrojos reales son **híbridos**: giran unas pocas veces y, si no consiguen entrar, duermen.

## El *futex* de Linux: rápido cuando no hay disputa

Un mutex ideal tendría estas dos propiedades: **sin disputa**, que cueste una sola instrucción atómica y nada de núcleo; **con disputa**, que duerma de verdad. El **futex** (*fast user-space mutex*, mutex rápido de espacio de usuario), de Linux (2002), lo logra repartiendo el trabajo. El cerrojo es una simple palabra en la memoria del programa. Tomarlo y soltarlo se hace **en espacio de usuario** con una instrucción atómica: si funciona, no se llama al núcleo. Solo si hay disputa, el hilo llama a `futex(FUTEX_WAIT)` con la dirección de la palabra y el valor que cree que tiene: el núcleo comprueba que **sigue valiendo eso**, para no dormirse tras un despertar perdido, y lo duerme. Al soltar, si había alguien esperando, el hilo llama a `futex(FUTEX_WAKE)`.

*Diagrama: **Un futex con disputa.** Cuatro participantes: el hilo A, la palabra del cerrojo, el núcleo y el hilo B. ① A toma el cerrojo con una instrucción atómica, sin llamada al sistema. ② B intenta tomarlo y falla. ③ B llama a `futex_esperar`. ④ El núcleo comprueba que el valor sigue en 1 y duerme a B. ⑤ A pone 0. ⑥ A llama a `futex_despertar`. ⑦ El núcleo despierta a B. ⑧ B reintenta y lo toma. A la derecha: sin disputa, cero llamadas al sistema; con disputa, dos.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html#06-diagrama-5))

Es una de las ideas más reutilizadas del sistema operativo: `pthread_mutex_t` (de la interfaz POSIX (*Portable Operating System Interface*), la estándar de Unix), los `Mutex` de C++, Rust y Go y, en el fondo, el `threading.Lock` de Python en Linux (a través de los semáforos POSIX de la biblioteca C) se construyen sobre el futex o algo equivalente (en Windows, `WaitOnAddress` y `WakeByAddressSingle`; en macOS, `os_unfair_lock` y las llamadas `ulock`).

### El sistema de juguete gana sus cerrojos

El sistema de juguete recibe sus **cerrojos** en dos capas. La de espera activa es el ciclo `amoswap.w` de arriba, y el núcleo la usa para proteger su cola de listos y su tabla de procesos. Para los programas de usuario, el núcleo agrega dos llamadas al sistema con la forma del futex: **`futex_esperar`**, la número 11 (`a0` = dirección de la palabra, `a1` = valor esperado: si la palabra todavía lo tiene, el proceso se bloquea en la cola de esa dirección) y **`futex_despertar`**, la número 12 (`a0` = dirección, `a1` = cuántos despertar). Con ellas, la biblioteca del juguete escribe su mutex en pocas líneas: `amoswap.w` primero, y solo si falla, `ecall` con `a7` = 11.

*Diagrama: **Las capas de un cerrojo.** De arriba abajo: tu programa, la biblioteca del lenguaje, el núcleo con el futex, el cerrojo de espera activa y el hardware con la instrucción atómica. Cada capa usa la de abajo; solo la del núcleo se despierta cuando dos hilos se disputan el cerrojo.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html#06-diagrama-6))

## Cuánto cuesta un cerrojo y cuándo usar operaciones atómicas (los modelos de memoria a fondo están en Computación paralela y GPU)

Un cerrojo sin disputa es barato, del orden de decenas de nanosegundos: una o dos operaciones atómicas. Con disputa, el costo se dispara por tres motivos:

- **La línea de caché viaja.** Cada núcleo que toma el cerrojo necesita la línea en exclusiva, y esa línea pasa de caché en caché cada vez, a cientos de ciclos por salto.
- **Dormir y despertar son llamadas al sistema.** Un `futex_esperar` más el cambio de contexto cuesta microsegundos, miles de veces más que la propia atómica.
- **Se serializa.** Mientras uno está dentro, los demás esperan: con un 10 % del trabajo dentro de la sección crítica, ni con mil núcleos se acelera más de diez veces (es la ley de Amdahl).

Cuando lo protegido es **un solo dato simple**, como el contador del capítulo, el cerrojo es excesivo: la operación atómica `fetch_add` hace el `contador++` entero en una sola instrucción indivisible (`lock xadd` en x86, `amoadd.w` en RISC-V), sin dormir nunca. Si hay mucha disputa, es mejor que cada hilo cuente en un contador **propio** y se sumen al final; si hay que proteger varios datos que cambian juntos, hace falta un cerrojo. Los cerrojos también traen sus propios problemas: olvidar liberarlos, tomarlos en un orden distinto (la causa de los **interbloqueos** o *deadlocks*, dos hilos que se esperan para siempre: [capítulo 8](https://aaramirez.github.io/sistemas-operativos/08-interbloqueos.html)) y mantenerlos mientras se hace E/S (entrada y salida) lenta.

> **Un caso real.** Cuando Linux aprendió a usar varios procesadores, en la versión 2.0 (1996), el núcleo estaba escrito para uno solo. La solución rápida fue un único cerrojo gigante, el *Big Kernel Lock*: solo un procesador podía estar dentro del núcleo a la vez. Funcionó, pero era el caso extremo de un cerrojo mal ubicado: uno enorme, en el que todos hacían cola. Fue necesario reemplazarlo poco a poco por cerrojos pequeños, cada uno para su estructura, y la última pieza se retiró en la versión 2.6.39, en 2011: quince años de trabajo para quitar un solo cerrojo.

## La idea clave

Una **condición de carrera** ocurre cuando varios hilos tocan un dato compartido y el resultado depende de cómo se intercalan: `contador++` son tres instrucciones y el planificador puede cortarlas, así que 2.000 incrementos pueden terminar en 2. El **problema de la sección crítica** pide **exclusión mutua**, **progreso** y **espera acotada**. Los algoritmos solo con software, como **Peterson**, funcionan en teoría y fallan en procesadores con reordenamiento de memoria. La solución real es una **instrucción atómica** del hardware (`amoswap.w`, *test-and-set* o *compare-and-swap*), sobre la que se construyen los **spinlocks**, que giran, y los mutex, que duermen, mediante el **futex**, que solo entra al núcleo cuando hay disputa. La exclusión mutua necesita una instrucción atómica del hardware; todo cerrojo se construye sobre ella.

## Pruébate

### Pruébate

- **¿Por qué `contador++` puede perder incrementos aunque sea una sola línea de código?**
  Respuesta: Porque se traduce en tres instrucciones (leer, sumar, escribir) y el planificador puede cortar al hilo entre ellas: si el otro hilo escribe en medio, el primero escribirá encima un valor calculado con un dato viejo.
- **Dos hilos hacen 1.000 incrementos cada uno sin cerrojo. ¿Cuál es el resultado correcto y cuál es el mínimo posible?**
  Respuesta: El correcto es 2.000. El mínimo teórico es 2: un hilo lee 0 al principio, el otro hace 999 incrementos, el primero escribe 1, el segundo lee ese 1, el primero termina sus otros 999 y el segundo escribe 2.
- **¿Qué tres requisitos debe cumplir una solución al problema de la sección crítica?**
  Respuesta: Exclusión mutua (a lo sumo un hilo dentro), progreso (si nadie está dentro y alguien quiere entrar, la decisión no se pospone para siempre) y espera acotada (un límite de cuántas veces otros pueden entrar antes que uno que espera).
- **¿Por qué falla Peterson en un procesador moderno aunque sea correcto en teoría?**
  Respuesta: Porque supone que las escrituras a `flag` y a `turn` son visibles para el otro hilo en el orden en que se hacen; con búferes de escritura y reordenamientos, un hilo puede leer la bandera del otro antes de que la escritura de este llegue, ver `false` y entrar a la vez.
- **¿Qué ventaja tiene el futex sobre un mutex que siempre llama al núcleo?**
  Respuesta: Sin disputa, tomar y soltar el cerrojo es solo una instrucción atómica en espacio de usuario, sin llamada al sistema. El núcleo interviene únicamente cuando hay que dormir o despertar a alguien.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una barrera de memoria (*memory fence*) y qué diferencia hay entre una de adquisición y una de liberación?
   Pista: busca «acquire release semantics memory ordering C++ std::memory_order».
2. ¿Qué es el problema ABA (así llamado por los valores A, B, A que ve la memoria) en una operación compare-and-swap?
   Pista: busca «ABA problem compare-and-swap lock-free stack».
3. ¿Cómo funcionan los cerrojos *ticket* y los de cola MCS (por sus autores, Mellor-Crummey y Scott), y qué problema de los spinlocks resuelven?
   Pista: busca «ticket lock MCS lock fairness cache line».
4. ¿Qué es la memoria transaccional por hardware, como TSX (*Transactional Synchronization Extensions*) de Intel, y por qué se desactivó en varios procesadores?
   Pista: busca «Intel TSX transactional memory lock elision».
5. ¿Qué hace `PTHREAD_MUTEX_ADAPTIVE_NP`? ¿Cómo decide glibc cuántas vueltas girar antes de dormir?
   Pista: busca «glibc adaptive mutex spin count».

## Para saber más

### Para saber más

- [Operating Systems: Three Easy Pieces, «Locks»](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-locks.pdf) · de la carrera al spinlock y al futex, con el mismo enfoque de este capítulo, en inglés
- [Ulrich Drepper, «Futexes Are Tricky»](https://www.akkadia.org/drepper/futex.pdf) · el artículo clásico del futex, con sus errores típicos, en inglés
- [futex(2), página del manual de Linux](https://man7.org/linux/man-pages/man2/futex.2.html) · la llamada al sistema, sus operaciones y su contrato, en inglés
- [Especificaciones ratificadas de RISC-V](https://riscv.org/specifications/ratified/) · el volumen I, extensión «A», define lr/sc y las operaciones atómicas AMO, en inglés

---

# Semáforos, monitores y los problemas clásicos

*Un cerrojo deja pasar a un hilo a la vez, pero a veces hay que esperar algo más que la llave: que haya un elemento en el búfer, que se libere una casilla, que lleguen los demás. Este capítulo presenta las dos herramientas clásicas para esperar una condición sin gastar procesador, el semáforo de Dijkstra y el monitor con sus variables de condición, y las prueba en tres problemas que todo curso de sistemas operativos resuelve: el productor-consumidor, los lectores y escritores y la cena de los filósofos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-operativos/07-semaforos-y-monitores.html.

El material de Computación está en proceso de curado: puede tener errores.

## Semáforos de Dijkstra: `P` y `V`, binarios y contadores

El capítulo anterior construyó el cerrojo: un hilo entra y los demás esperan afuera. Pero hay problemas en los que la espera no es por la llave sino por **algo que otro hilo tiene que hacer**: el consumidor espera a que el productor ponga un elemento, y el productor espera a que el consumidor libere una casilla. Eso no se resuelve con exclusión mutua; hace falta **señalar**.

> **Imagínalo así.** Piensa en el estacionamiento de un centro comercial con 100 cupos. En la entrada hay un cartel con el número de cupos libres. Cada carro que entra baja el número; cada carro que sale lo sube. Cuando el cartel marca 0, la barrera no se abre y los carros hacen fila sin gastar gasolina: se apagan. En cuanto sale uno, la barrera deja pasar al primero de la fila. El cartel es un semáforo, y los 100 cupos son un recurso que se cuenta.

En 1965, Edsger Dijkstra propuso exactamente eso: un **semáforo** (*semaphore*) es un contador entero, no negativo en su versión clásica, con una cola de hilos dormidos y solo dos operaciones, las dos **atómicas**:

- **`P`** (del neerlandés *proberen*, probar; hoy `wait`, `down` o `acquire`): si el valor es mayor que cero, lo baja en uno y sigue; si es cero, el hilo se **bloquea** en la cola del semáforo.
- **`V`** (de *verhogen*, incrementar; hoy `signal`, `up`, `post` o `release`): si hay hilos dormidos, despierta a uno; si no, sube el valor en uno.

Nunca se lee el valor ni se le asigna directamente: solo se usan `P` y `V`. Un semáforo que vale 0 o 1 se llama **binario** (*binary semaphore*) y funciona como un cerrojo: `P` para entrar, `V` para salir. Uno que cuenta recursos libres se llama **contador** (*counting semaphore*): empieza con el número de casillas, conexiones o permisos disponibles.

*Diagrama: **Un semáforo.** Tres casos. `P` con valor 2: el valor baja a 1 y el hilo sigue. `P` con valor 0: el hilo se bloquea y entra en la cola de espera. `V` con un hilo esperando: lo pasa de la cola a la de listos. Abajo, la diferencia entre el binario, que se usa como cerrojo, y el contador, que cuenta recursos.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/07-semaforos-y-monitores.html#07-diagrama-1))

El semáforo sirve para dos cosas muy distintas, y conviene distinguirlas: **exclusión mutua** (un binario iniciado en 1, con `P` al entrar y `V` al salir) y **orden** o **señalización** (un semáforo iniciado en 0: un hilo hace `P` para esperar un suceso, y otro hace `V` cuando ocurre). Las implementaciones están por todas partes: `sem_wait` y `sem_post` en POSIX (*Portable Operating System Interface*, la interfaz estándar de Unix), `Semaphore.acquire` y `release` en Java, `threading.Semaphore` en Python y `SemaphoreSlim` en .NET.

## Productor-consumidor con un búfer acotado

El problema más común de coordinación: uno o varios hilos **producen** elementos (peticiones de red, líneas de un registro, cuadros de un video) y otros los **consumen**. Entre los dos hay un **búfer acotado** (*bounded buffer*), una cola de capacidad fija, aquí de **5 casillas**. Hay tres reglas, y se resuelven con tres semáforos:

- El productor no puede poner un elemento si el búfer está lleno: espera una casilla libre. Es el semáforo `vacíos`, que empieza en 5.
- El consumidor no puede sacar si está vacío: espera un elemento. Es `llenos`, que empieza en 0.
- Los dos tocan los índices del búfer, así que esa parte debe ser exclusiva: un binario `mutex`, iniciado en 1.

```
semáforo vacíos = 5, llenos = 0, mutex = 1

productor:                       consumidor:
  repetir:                         repetir:
    elemento = producir()            P(llenos)       // espera un elemento
    P(vacíos)    // espera casilla   P(mutex)
    P(mutex)                         elemento = sacar()
    poner(elemento)                  V(mutex)
    V(mutex)                         V(vacíos)       // hay una casilla más
    V(llenos)    // hay uno más      consumir(elemento)
```

Fíjate en el orden. El productor hace `P(vacíos)` **antes** de `P(mutex)`: si intercambias las dos, un productor con el búfer lleno agarra el `mutex` y se duerme esperando una casilla, y el consumidor, que necesita el `mutex` para liberar una, no puede entrar: ninguno avanza. Es un **interbloqueo** (*deadlock*: varios hilos que se esperan unos a otros para siempre) causado por un error de orden de dos líneas, y es el tema del [capítulo 8](https://aaramirez.github.io/sistemas-operativos/08-interbloqueos.html). Las dos esperas (`vacíos` y `llenos`) van **afuera** del `mutex`.

*Diagrama: **El búfer de 5 casillas con sus tres semáforos.** Un anillo de cinco casillas, con tres llenas: el índice de salida marca la más vieja y el de entrada, la próxima libre. Debajo, los tres semáforos con sus valores (`vacíos` = 2, `llenos` = 3, `mutex` = 1) y el código de cada lado.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/07-semaforos-y-monitores.html#07-diagrama-2))

> **Laboratorio interactivo: Productor-consumidor: cambia el tamaño del búfer y la velocidad de cada lado, y mira quién se bloquea**
>
> Con el búfer de 5 casillas, un productor de 10 elementos por segundo y un consumidor de 6, mira cómo el búfer se llena y el productor espera. Invierte las velocidades y mira quién espera ahora. Agranda el búfer a 10: ¿cambia la velocidad con que se consume? Quita los semáforos y mira cuántos elementos se pierden o se leen vacíos.
>
> Simulación de 10 segundos. El productor tarda 1/velocidad en preparar cada elemento y el consumidor 1/velocidad en usarlo. La gráfica muestra cuántas casillas están llenas en cada instante; la franja naranja marca cuándo el productor espera (búfer lleno) y la rosa, cuándo espera el consumidor (búfer vacío). El cuadro de arriba muestra el estado en el instante que eliges.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/07-semaforos-y-monitores.html#07-lab-1

Dos cosas se aprenden del laboratorio. Primero, el búfer no acelera al lado lento: con el productor a 10 y el consumidor a 6 por segundo, el sistema avanza a 6, y un búfer de 10 casillas solo tarda más en llenarse (a un ritmo de 4 de sobra por segundo, se llena en unos 2,3 s con 10 casillas y en poco más de 1 s con 5). Segundo, el búfer sirve para **absorber ráfagas**: si el productor produce de a ratos y el consumidor a ritmo constante, el búfer alisa la diferencia. Por eso hay búferes en todas partes: el de una tubería de Unix (64 KiB en Linux), los de red y los de los controladores de audio.

### Práctica (en la terminal): Mira un productor-consumidor con semáforos en Python

Vas a guardar un programa con un productor rápido y un consumidor lento, separados por un búfer de 5 casillas, y a mirar cómo se llena el búfer y cómo el productor espera. Guárdalo como `bufer.py`. Solo escribe líneas en la pantalla.

```
import collections
import threading
import time

TAM = 5
vacios = threading.Semaphore(TAM)
llenos = threading.Semaphore(0)
mutex = threading.Lock()
buf = collections.deque()

def productor():
    for i in range(1, 16):
        time.sleep(0.05)
        vacios.acquire()
        with mutex:
            buf.append(i)
            n = len(buf)
        print(f"produce {i:2d}   búfer = {n}")
        llenos.release()

def consumidor():
    for _ in range(15):
        llenos.acquire()
        with mutex:
            x = buf.popleft()
            n = len(buf)
        vacios.release()
        print(f"   consume {x:2d} búfer = {n}")
        time.sleep(0.2)

hp = threading.Thread(target=productor)
hc = threading.Thread(target=consumidor)
hp.start()
hc.start()
hp.join()
hc.join()
```

```
# Windows (PowerShell)
python bufer.py

# macOS y Linux
python3 bufer.py
```

1. Cuenta cuántas veces aparece `búfer = 5`.
2. Cambia `time.sleep(0.2)` del consumidor por `time.sleep(0.01)` y vuelve a correrlo.

**Qué observar:** que el búfer sube hasta 5 y ahí se queda mientras el productor, más rápido, espera una casilla (en una corrida, desde el elemento 7 el productor imprime `búfer = 5` una vez tras otra), y que nunca pasa de 5 ni baja de 0. Con el consumidor rápido, el búfer casi siempre está en 0 o 1 y es el consumidor el que espera.

## Lectores y escritores: a quién se le da preferencia

Otro problema clásico, descrito en 1971 por Courtois, Heymans y Parnas: un dato compartido (una tabla, una configuración) lo leen muchos hilos y lo cambian pocos. Leer a la vez no estorba, así que **varios lectores pueden estar dentro juntos**; pero un **escritor** necesita estar solo, ni con lectores ni con otro escritor. Un cerrojo común serviría, pero haría esperar a lectores que no se estorban.

La solución clásica usa un semáforo `escritura` (para el acceso exclusivo), un contador de lectores y un `mutex` para proteger ese contador. El primer lector que entra cierra la puerta a los escritores y el último que sale la abre:

```
semáforo mutex = 1, escritura = 1
entero lectores = 0

lector:                          escritor:
  P(mutex)                         P(escritura)
  lectores = lectores + 1          escribir()
  si lectores == 1: P(escritura)   V(escritura)
  V(mutex)
  leer()
  P(mutex)
  lectores = lectores - 1
  si lectores == 0: V(escritura)
  V(mutex)
```

Esta versión da **preferencia a los lectores**: mientras haya un lector dentro, entran todos los que lleguen. Si los lectores no paran de llegar, un escritor sufre **inanición** (*starvation*: espera sin fin mientras otros pasan; ver el [capítulo 6](https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html)). La alternativa, la **preferencia a los escritores**, hace lo contrario: en cuanto un escritor espera, no entra ningún lector nuevo; ahora quienes pueden sufrir inanición son los lectores. Una tercera, la **justa**, atiende en orden de llegada con una cola. Ninguna es la correcta: es una decisión de política. Los sistemas reales lo ofrecen como un cerrojo de lectura y escritura (`pthread_rwlock_t`, `ReadWriteLock` de Java), y el núcleo de Linux tiene variantes todavía más agresivas, como las secuencias de versión (*seqlock*) y RCU (*read-copy-update*, leer-copiar-actualizar), en las que los lectores no toman ningún cerrojo.

## La cena de los filósofos

En 1965 Dijkstra propuso otro problema, y Tony Hoare le dio la forma que se cuenta hoy. **Cinco filósofos** están sentados a una mesa redonda, con un plato de espagueti frente a cada uno y **un tenedor** entre cada par de platos: cinco en total. Cada filósofo alterna entre pensar y comer, y para comer necesita **los dos** tenedores que tiene a sus lados. Hay que escribir un protocolo para que ninguno se muera de hambre.

La solución ingenua es la obvia: cada filósofo toma primero el tenedor de su izquierda y luego el de su derecha. Y es peligrosa: si los cinco se sientan y toman a la vez el de la izquierda, **los cinco** quedan con un tenedor en la mano esperando el de la derecha, que tiene su vecino. Nadie suelta nada y nadie come nunca. Es un interbloqueo en estado puro, con **espera circular** (*circular wait*: cada uno espera lo que tiene el siguiente, y el último, lo que tiene el primero; ver el [capítulo 8](https://aaramirez.github.io/sistemas-operativos/08-interbloqueos.html)).

*Diagrama: **La cena de los filósofos.** A la izquierda, la estrategia ingenua con los cinco filósofos sosteniendo su tenedor izquierdo: espera circular, nadie come. A la derecha, la solución del camarero: solo cuatro filósofos se sientan, el quinto espera de pie; sobra un tenedor y al menos uno de los sentados puede comer.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/07-semaforos-y-monitores.html#07-diagrama-3))

Hay tres arreglos clásicos, y cada uno rompe la espera circular de una manera:

1. **Orden global**: numerar los tenedores y exigir que cada filósofo tome siempre primero el de número menor. El último filósofo (que tiene los tenedores 4 y 0) toma primero el 0, así que ya no se puede formar el ciclo. Es la solución más usada en la práctica y vuelve en el capítulo 8.
2. **Camarero**: un semáforo contador inicializado en 4 deja sentarse como máximo a cuatro filósofos. Con cuatro filósofos y cinco tenedores, siempre sobra uno y alguien puede comer.
3. **Un zurdo**: todos toman primero el izquierdo, salvo uno (por ejemplo, el filósofo 0), que toma primero el derecho. Es una variante del orden global.

> **Laboratorio interactivo: La cena de los filósofos: prueba estrategias (orden global, camarero, uno zurdo) y mira cuáles se trancan**
>
> Elige la estrategia ingenua con turnos sincronizados y pulsa «Cinco pasos»: el interbloqueo aparece en el paso cinco. Cámbiala a «al azar» y mira que tarda: en 16 de 99 semillas aparece antes del paso 200, y con la semilla 2 en el paso 138. Prueba las otras tres estrategias con distintas semillas y mira que nunca se traban.
>
> Cinco filósofos, cinco tenedores. El tenedor i queda entre el filósofo i-1 y el filósofo i; el filósofo i tiene a su izquierda el tenedor i y a su derecha el tenedor i+1. Para comer necesita los dos. Todos empiezan hambrientos. Cada paso es una acción de un filósofo: tomar un tenedor, comer o soltarlos.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/07-semaforos-y-monitores.html#07-lab-2

El laboratorio enseña lo que hace tan traicionero un interbloqueo: con la estrategia ingenua, la mayoría de las corridas al azar **funcionan**, y el error aparece solo cuando los cinco coinciden. En un servidor real, eso es el error que pasa las pruebas y aparece un viernes con mucha carga.

## Monitores y variables de condición: semántica de Hoare y de Mesa

Los semáforos son poderosos y fáciles de usar mal: un `P` olvidado, un `V` de más, un orden equivocado, y nadie lo detecta hasta que se cuelga. En 1973 y 1974, Per Brinch Hansen y Tony Hoare propusieron una herramienta más estructurada: el **monitor** (*monitor*), un objeto cuyos métodos se ejecutan **de a uno por vez**, con un cerrojo implícito que el lenguaje o la biblioteca toman al entrar y sueltan al salir. Es lo que hace la palabra `synchronized` de Java, o un `lock` con su bloque `with` en Python: no puedes olvidar liberar.

Pero un monitor solo da exclusión mutua. Para **esperar una condición** («hay un elemento», «ya llegaron todos») se agregan las **variables de condición** (*condition variables*), con tres operaciones:

- **`wait(cond)`**: libera el cerrojo del monitor **y** duerme al hilo, en un solo paso atómico. Cuando lo despierten, vuelve a tomar el cerrojo antes de seguir.
- **`signal(cond)`** (o `notify`): despierta a un hilo que espera esa condición, si hay alguno.
- **`broadcast(cond)`** (o `notifyAll`): los despierta a todos.

A diferencia de un semáforo, una variable de condición **no tiene memoria**: si haces `signal` y nadie esperaba, el aviso se pierde. Por eso se usa siempre junto con una variable real que guarda el estado, como el contador de elementos del búfer. Y falta decidir qué pasa cuando alguien hace `signal`: ¿quién corre ahora, el que señala o el despertado?

- En la **semántica de Hoare** (1974), el que señala le **cede de inmediato** el monitor al despertado. Así, cuando este corre, la condición que esperaba es cierta con seguridad. Es más elegante y más cara de implementar, porque cada `signal` obliga a dos cambios de hilo.
- En la **semántica de Mesa** (del lenguaje Mesa, de Xerox PARC (*Palo Alto Research Center*), 1980), el que señala **sigue corriendo**; el despertado solo pasa a la cola de listos, y recibirá el monitor cuando pueda. Es lo que usan Java, pthreads, C++, Python y casi todos los sistemas reales, porque es más barata.

*Diagrama: **Una variable de condición con semántica de Mesa.** Tres participantes: el consumidor, el monitor y el productor. ① El consumidor entra y toma el cerrojo. ② Comprueba en un `while` que el búfer está vacío y llama a `wait`, que suelta el cerrojo y lo duerme. ③ El productor entra. ④ Pone un elemento y hace `signal`: el consumidor pasa a listo, pero no corre. ⑤ El productor sale y suelta el cerrojo. ⑥ El consumidor despierta y vuelve a tomar el cerrojo. ⑦ Comprueba otra vez el `while`: ahora sí hay un elemento.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/07-semaforos-y-monitores.html#07-diagrama-4))

## Por qué se espera en un `while` y no en un `if`

Con la semántica de Mesa, entre el `signal` y el momento en que el despertado recupera el monitor **pasa tiempo**, y en ese lapso otro hilo puede entrar y cambiar las cosas. Imagina dos consumidores esperando y un productor que pone un solo elemento y hace `signal`. El primer consumidor despierta, pero antes de que reciba el monitor, un tercer consumidor que acababa de llegar entra, ve el elemento y se lo lleva. Cuando el primero retoma el monitor, el búfer ya está vacío otra vez. Si había escrito `if (vacío) wait();`, seguiría adelante y sacaría de un búfer vacío: un error silencioso.

Por eso la regla de oro de las variables de condición es:

```
while (condición_no_cumplida) {
    wait(cond);
}
```

Con el `while`, el hilo **vuelve a comprobar** la condición cada vez que despierta, y si no se cumple, se duerme de nuevo. Esto además protege de los **despertares espurios** (*spurious wakeups*), que las bibliotecas reales como pthreads permiten por razones de implementación: un `wait` puede volver sin que nadie haya hecho `signal`. Con un `while`, todo eso es inofensivo.

*Diagrama: **Hoare frente a Mesa.** A la izquierda, Hoare: el productor hace `signal`, cede el monitor, el consumidor corre ya con la condición garantizada y basta un `if`. A la derecha, Mesa: el productor sigue, otro hilo se adelanta y se lleva el elemento, y el consumidor despierta con la condición ya falsa, así que debe esperar otra vez: por eso se usa `while`.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/07-semaforos-y-monitores.html#07-diagrama-5))

## Barreras y otras primitivas; el sistema de juguete gana sus semáforos

Hay otras herramientas del mismo estilo. Una **barrera** (*barrier*) hace que un grupo de hilos espere hasta que **todos** lleguen a un punto, y entonces los suelta juntos; sirve para programas por fases, como un cálculo que no puede pasar a la etapa 2 hasta que todos terminaron la 1. Existen como `pthread_barrier_t`, `CyclicBarrier` de Java y `threading.Barrier` de Python, y se construyen con un contador, un cerrojo y una variable de condición: el último en llegar hace `broadcast`. Otras primitivas: el **cerrojo recursivo** (que el mismo hilo puede tomar varias veces), el **latch** de cuenta regresiva (se abre cuando llega a cero) y las **colas bloqueantes**, que ya traen un búfer acotado con su productor-consumidor resuelto (`queue.Queue` en Python, `BlockingQueue` en Java).

### El sistema de juguete gana sus semáforos

El sistema de juguete agrega los **semáforos** del núcleo con dos llamadas al sistema: **`sem_esperar`**, la número 13 (`P`), y **`sem_senalar`**, la 14 (`V`). Un semáforo es una palabra de memoria del núcleo con su cola de procesos dormidos, con la misma definición de arriba: `sem_esperar` baja el valor si es mayor que 0 y, si vale 0, bloquea al proceso en esa cola; `sem_senalar` despierta al primero de la cola y, si no hay nadie, sube el valor. Sobre ellas se construyen el búfer de 5 casillas y la mesa de filósofos del laboratorio, y el interior de cada llamada ya tiene su protección: el cerrojo `amoswap.w` del capítulo anterior.

*Diagrama: **Bloquear y despertar con `sem_esperar` y `sem_senalar`.** Tres participantes: el proceso A, el núcleo con el valor y la cola del semáforo, y el proceso B. ① A llama a `sem_esperar` y el semáforo vale 0. ② El núcleo bloquea a A en la cola. ③ B llama a `sem_senalar`. ④ El núcleo ve un dormido en la cola y lo despierta, sin subir el valor. ⑤ A pasa a listos y vuelve de su llamada. Si el valor fuera mayor que 0, `sem_esperar` solo lo baja y A sigue.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/07-semaforos-y-monitores.html#07-diagrama-6))

> **Un caso real.** En 1965 Dijkstra describió los semáforos para el sistema operativo THE (por *Technische Hogeschool Eindhoven*, su universidad), uno de los primeros diseñados por capas y con procesos cooperando por señales. El problema de los filósofos lo propuso para un examen: cinco computadoras disputando cinco unidades de cinta. Hoy el mismo patrón aparece donde menos se espera: dos servicios que bloquean la tabla A y la tabla B de una base de datos en distinto orden. El cuento de los filósofos sirve para recordar que **dos recursos tomados en distinto orden por dos actores** son una receta para el interbloqueo.

## La idea clave

Coordinar es **esperar una condición sin consumir procesador**. El **semáforo** de Dijkstra, un contador con una cola y las operaciones atómicas `P` y `V`, sirve para la exclusión mutua (binario) y para contar recursos o señalar sucesos (contador). Con tres semáforos, `vacíos`, `llenos` y `mutex`, se resuelve el **productor-consumidor** con un búfer de 5 casillas; **lectores y escritores** exige elegir a quién dar preferencia; y **los cinco filósofos** muestran que tomar recursos en el mismo orden evita el interbloqueo. El **monitor** estructura lo mismo con un cerrojo implícito y **variables de condición** (`wait`, `signal`, `broadcast`) y, como casi todos los sistemas usan la semántica de **Mesa**, toda espera va dentro de un `while`, no de un `if`. Semáforos y variables de condición son las dos formas clásicas de coordinar.

## Pruébate

### Pruébate

- **¿Qué hacen `P` y `V` sobre un semáforo, y por qué deben ser atómicas?**
  Respuesta: `P` baja el contador y bloquea al hilo si estaba en cero; `V` lo sube y despierta a uno de los dormidos. Deben ser atómicas porque, si dos hilos hacen `P` a la vez sobre un valor 1, ambos podrían creer que lo consiguieron, lo mismo que la carrera del `contador++`.
- **En el productor-consumidor de 5 casillas, ¿por qué el productor hace `P(vacíos)` antes de `P(mutex)` y no al revés?**
  Respuesta: Porque con el orden invertido, un productor con el búfer lleno toma el `mutex` y se duerme esperando una casilla, y el consumidor no puede entrar a sacar un elemento porque necesita ese mismo `mutex`: interbloqueo.
- **¿Qué diferencia hay entre dar preferencia a los lectores y dársela a los escritores?**
  Respuesta: Con preferencia a los lectores, entran todos los que lleguen mientras haya uno dentro, y los escritores pueden sufrir inanición. Con preferencia a los escritores, en cuanto uno espera no entra ningún lector nuevo, y los lectores pueden sufrir inanición.
- **¿Cómo rompe cada solución de los filósofos la espera circular?**
  Respuesta: El orden global y el zurdo hacen que un filósofo tome los tenedores en distinto orden que los demás, así no se cierra el ciclo; el camarero deja sentarse solo a cuatro, así que siempre sobra un tenedor.
- **¿Por qué una variable de condición se espera en un `while` y no en un `if`?**
  Respuesta: Porque con la semántica de Mesa, entre el `signal` y el momento en que el despertado recupera el monitor otro hilo puede cambiar la condición, y porque pueden ocurrir despertares espurios. Con `while`, el hilo vuelve a comprobar la condición al despertar.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo implementa el núcleo de Linux la espera de un semáforo o un mutex con una cola de espera (`wait_queue`)?
   Pista: busca «Linux wait queue wake_up_interruptible kernel».
2. ¿Cómo sabe RCU (*read-copy-update*) cuándo puede liberar la copia vieja de un dato?
   Pista: busca «RCU grace period Linux kernel Paul McKenney».
3. ¿Qué problemas tiene la semántica de «despertar a todos» (*thundering herd*) y cómo la evitan los sistemas modernos?
   Pista: busca «thundering herd problem accept epoll exclusive».
4. ¿Qué es un canal de Go y qué relación tiene con los procesos secuenciales comunicantes (CSP, *communicating sequential processes*) de Hoare?
   Pista: busca «Go channels Hoare communicating sequential processes».
5. ¿Cómo implementa Linux la herencia de prioridad (capítulo 8) en un `pthread_mutex` con `PTHREAD_PRIO_INHERIT`?
   Pista: busca «FUTEX_LOCK_PI rt_mutex priority inheritance».

## Para saber más

### Para saber más

- [Operating Systems: Three Easy Pieces, «Semaphores»](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-sema.pdf) · semáforos, productor-consumidor, lectores y escritores y los filósofos, en inglés
- [Operating Systems: Three Easy Pieces, «Condition Variables»](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-cv.pdf) · por qué se espera en un while y qué es la semántica de Mesa, en inglés
- [Documentación de Python: threading, objetos Semaphore, Condition y Barrier](https://docs.python.org/3/library/threading.html) · las primitivas de este capítulo, listas para usar
- [Edsger Dijkstra, «Cooperating Sequential Processes»](https://www.cs.utexas.edu/~EWD/transcriptions/EWD01xx/EWD123.html) · el artículo de 1965 donde aparecen los semáforos, en inglés

---

# Interbloqueos

*Cuatro carros llegan a la vez a un cruce sin semáforo. Cada uno ocupa una esquina y espera a que se libere la siguiente, que tiene el carro de su derecha. Nadie avanza, nadie retrocede, y no hay árbitro. Eso es un interbloqueo, y en un sistema operativo lo causan dos cerrojos tomados en distinto orden. Este capítulo da las cuatro condiciones que lo hacen posible, las tres formas de tratarlo (prevenir, evitar, detectar) y el algoritmo del banquero, y termina con sus primos: el livelock, la inanición y la inversión de prioridad.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-operativos/08-interbloqueos.html.

El material de Computación está en proceso de curado: puede tener errores.

## Un interbloqueo en la vida real: el cruce de cuatro esquinas

El capítulo anterior presentó a los cinco filósofos, todos con un tenedor en la mano esperando el otro. Ese es un **interbloqueo** (*deadlock*): un conjunto de procesos en el que **cada uno espera algo que solo otro del conjunto puede dar**, y como todos esperan, nadie lo da. Se ve más claro con carros.

> **Imagínalo así.** Cuatro calles se cruzan en una esquina sin semáforo, y cuatro carros llegan al mismo tiempo, uno por calle. Cada uno avanza hasta la mitad del cruce y queda ocupando un cuadrante. Para seguir necesita el cuadrante de adelante, que ya tiene otro carro, el de su derecha. Ninguno puede avanzar, y ninguno puede retroceder, porque los carros de atrás ya llenaron la calle. El cruce está tomado por quienes lo están esperando.

*Diagrama: **El cruce de cuatro esquinas.** Cuatro carros, uno por calle, ocupan los cuatro cuadrantes del cruce. El carro 1 está en el noroeste y quiere el noreste; el 2, en el noreste y quiere el sureste; el 3, en el sureste y quiere el suroeste; el 4, en el suroeste y quiere el noroeste. Cada uno tiene lo que el siguiente necesita y espera lo que el anterior tiene: una espera circular.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/08-interbloqueos.html#08-diagrama-1))

En un sistema operativo los carros son hilos o procesos (se ejecutan en la CPU, *Central Processing Unit*), y los cuadrantes son **recursos**: un cerrojo, un archivo, una conexión, una impresora, una fila de una base de datos. El interbloqueo es una de las fallas más desagradables, porque el programa no se cae ni da un error: **se queda quieto**. La CPU está en reposo, el servidor sigue aceptando conexiones, y nada avanza. A diferencia de la condición de carrera, que da un resultado incorrecto, el interbloqueo da ningún resultado.

## Las cuatro condiciones de Coffman

En 1971, Edward Coffman, Michael Elphick y Arie Shoshani publicaron las condiciones que tienen que cumplirse **a la vez** para que haya un interbloqueo. Son cuatro:

1. **Exclusión mutua** (*mutual exclusion*): al menos un recurso no se puede compartir; lo usa un proceso a la vez. En el cruce, un cuadrante lo ocupa un solo carro.
2. **Retener y esperar** (*hold and wait*): un proceso tiene al menos un recurso mientras pide otros. El carro conserva su cuadrante y pide el siguiente.
3. **Sin expropiación** (*no preemption*): un recurso no se le puede quitar a quien lo tiene; solo lo suelta voluntariamente. Nadie puede sacar a un carro del cuadrante.
4. **Espera circular** (*circular wait*): existe una cadena de procesos P₀, P₁, …, Pₙ en la que cada uno espera un recurso del siguiente, y el último, uno del primero. Los cuatro carros forman un ciclo.

Si falta **una sola**, el interbloqueo es imposible. Esa es toda la estrategia del capítulo: prevenir es garantizar de antemano que una condición no se cumpla; evitar es mirar cada petición y negar las que acercan al abismo; detectar es dejar que ocurra y reaccionar.

*Diagrama: **Las cuatro condiciones y cómo romper cada una.** Una tabla con cuatro filas: exclusión mutua, retener y esperar, sin expropiación y espera circular. Cada una tiene su manifestación en el cruce y una manera de romperla: hacer el recurso compartible, pedir todo junto o soltar antes de pedir, permitir quitar el recurso, y numerar los recursos y pedirlos siempre en orden creciente.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/08-interbloqueos.html#08-diagrama-2))

## El grafo de asignación de recursos y los ciclos

Para razonar sobre interbloqueos se dibuja el **grafo de asignación de recursos** (*resource-allocation graph*), de Richard Holt (1972): los procesos son círculos, los recursos son cuadrados, y hay dos clases de flechas. Una flecha de un **recurso a un proceso** significa «este recurso está asignado a ese proceso»; una de un **proceso a un recurso**, «este proceso lo está pidiendo». Si un recurso tiene varias unidades (varios tenedores iguales), se dibuja con un punto por unidad.

La lectura es una regla sencilla:

- **Si el grafo no tiene ciclos, no hay interbloqueo.** Siempre hay alguien que puede terminar y liberar lo que tiene.
- **Si tiene un ciclo y cada recurso tiene una sola unidad, hay interbloqueo**, sin excepción: cada proceso del ciclo espera al siguiente.
- **Si tiene un ciclo pero algún recurso tiene varias unidades**, puede haberlo o no: depende de si alguna unidad la tiene un proceso que no está en el ciclo y la va a soltar.

*Diagrama: **Dos grafos de asignación.** A la izquierda, sin ciclo: R1 está asignado a P1 y P2 lo pide y espera, pero P1 terminará y lo liberará. A la derecha, con ciclo: P1 tiene R1 y pide R2, P2 tiene R2 y pide R1. Con una unidad por recurso, ese ciclo es un interbloqueo.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/08-interbloqueos.html#08-diagrama-3))

> **Laboratorio interactivo: Grafo de asignación interactivo: pide y libera recursos, y el simulador marca el ciclo cuando aparece**
>
> Empieza con el guion «dos cerrojos en orden opuesto» y pulsa «Siguiente paso» cuatro veces: al cuarto aparece el ciclo. Reinicia y prueba «los dos con el mismo orden»: nunca se cierra. Después arma tus propios casos con «Pide» y «Libera», y rompe el ciclo con «Termina el proceso».
>
> Un círculo es un proceso y un cuadrado, un recurso con una sola unidad. Una flecha continua de un recurso a un proceso significa «está asignado a»; una punteada de un proceso a un recurso, «lo está pidiendo». Un proceso que espera está bloqueado y no puede pedir ni liberar nada más. Con una unidad por recurso, un ciclo equivale a un interbloqueo.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/08-interbloqueos.html#08-lab-1

El ciclo del laboratorio es el más pequeño posible, el que dos hilos forman con dos cerrojos: el hilo 1 hace `lock(A); lock(B)` y el hilo 2, `lock(B); lock(A)`. Si el planificador deja que cada uno tome el primero antes de que el otro tome el segundo, queda trabado para siempre. Y como en los filósofos, casi siempre funciona: el interbloqueo solo aparece cuando los dos hilos coinciden en una ventana de microsegundos.

### Práctica (en la terminal): Provoca un interbloqueo de dos cerrojos y mira cómo se arregla con el orden

Vas a guardar un programa de Python con dos hilos y dos cerrojos, primero tomados en orden opuesto y luego en el mismo orden. Para no colgar tu terminal, el segundo cerrojo se pide con un límite de un segundo. Guárdalo como `interbloqueo.py`.

```
import threading
import time

a = threading.Lock()
b = threading.Lock()

def tarea(nombre, primero, segundo, n1, n2):
    with primero:
        print(f"{nombre}: tengo {n1} y voy por {n2}")
        time.sleep(0.2)
        if segundo.acquire(timeout=1):
            print(f"{nombre}: tengo los dos, trabajo y suelto")
            segundo.release()
        else:
            print(f"{nombre}: esperé 1 s por {n2} y nadie lo soltó: interbloqueo")

def ronda(titulo, orden1, orden2):
    print(titulo)
    t1 = threading.Thread(target=tarea, args=("hilo 1", *orden1))
    t2 = threading.Thread(target=tarea, args=("hilo 2", *orden2))
    t1.start()
    t2.start()
    t1.join()
    t2.join()
    print()

ronda("Orden opuesto (A y luego B, B y luego A):", (a, b, "A", "B"), (b, a, "B", "A"))
ronda("Mismo orden (A y luego B, los dos):", (a, b, "A", "B"), (a, b, "A", "B"))
```

```
# Windows (PowerShell)
python interbloqueo.py

# macOS y Linux
python3 interbloqueo.py
```

1. Comprueba que los dos hilos avisan del interbloqueo y cuánto tarda la primera ronda (alrededor de 1 s).
2. Quita el `timeout=1` (déjalo como `segundo.acquire()`), crea los dos hilos con `daemon=True` (por ejemplo, `threading.Thread(target=tarea, args=("hilo 1", *orden1), daemon=True)`) y vuelve a correr solo la primera ronda. Los hilos quedan bloqueados para siempre y Ctrl+C no siempre logra salir: si no sale, pulsa Ctrl+Break en Windows o Ctrl+\ en macOS y Linux, o cierra la terminal.

**Qué observar:** que con orden opuesto los dos hilos se quedan esperando (aquí lo vemos solo porque el límite de un segundo los rescata) y que con el mismo orden el segundo hilo simplemente espera su turno y termina bien. Sin el límite, el programa se cuelga sin error y sin gastar CPU.

## Prevenir: romper una condición, con el orden global de cerrojos como la más usada

**Prevenir** (*prevention*) es diseñar el sistema para que alguna de las cuatro condiciones sea imposible. Cada una tiene su precio:

- **Romper la exclusión mutua**: hacer los recursos compartibles. Sirve para los de solo lectura, pero no para una impresora ni para un dato que se modifica. Las estructuras de datos sin cerrojos (*lock-free*) siguen esta idea y son muy difíciles de escribir.
- **Romper retener y esperar**: que un proceso pida **todos** sus recursos juntos, antes de empezar, o que suelte los que tiene antes de pedir más. El costo es el desperdicio: quien reserva todo desde el principio los tiene sin usar mucho tiempo, y puede sufrir **inanición** (*starvation*): esperar sin fin mientras el resto del sistema avanza (se explica al final del capítulo), porque nunca están todos libres a la vez.
- **Romper la ausencia de expropiación**: permitir que un recurso se le quite a quien lo tiene. Es natural en la CPU y la memoria, cuyo estado se puede guardar y restaurar, pero no en una impresora a mitad de página ni en un cerrojo a mitad de una operación.
- **Romper la espera circular**: **numerar** todos los recursos y exigir que cada proceso los pida **siempre en orden creciente**. Si el hilo 1 y el hilo 2 deben tomar primero A y luego B, no pueden formar un ciclo: un ciclo exigiría que alguien tome B antes que A.

Esta última es, con muchísima ventaja, la más usada, porque no cuesta nada en tiempo de ejecución, solo disciplina. El kernel de Linux la documenta como una jerarquía de cerrojos (el cerrojo del directorio antes que el del archivo, por ejemplo) y una herramienta, **lockdep**, vigila en tiempo de ejecución que nadie la rompa: registra el orden en que se toman las clases de cerrojos y avisa si alguna vez ve el ciclo A→B y B→A, aunque nunca llegue a colgarse. En el programa de usuario, la regla práctica es la misma: si necesitas dos cerrojos, ordénalos (por dirección de memoria, por identificador de cuenta, por nombre) y toma siempre el menor primero. Eso es lo que hace el orden global de los filósofos del capítulo anterior, y lo que arregla la transferencia bancaria clásica: para pasar dinero de la cuenta X a la Y, bloquea primero la de identificador menor, sin importar de cuál a cuál sea la transferencia.

## Evitar: estados seguros y el algoritmo del banquero

Prevenir con reglas fijas desperdicia recursos. **Evitar** (*avoidance*) es más fino: se permite que las condiciones se cumplan, pero antes de conceder cada recurso el sistema comprueba si la concesión lo deja en un estado desde el cual **siempre** habrá una salida. Para eso necesita saber de antemano **el máximo** que cada proceso puede llegar a pedir.

Un estado es **seguro** (*safe state*) si existe al menos un orden de los procesos, una **secuencia segura**, en el que cada uno puede conseguir todo lo que le falta con lo que haya disponible más lo que devuelvan los anteriores, terminar y liberar. Un estado **inseguro** no es todavía un interbloqueo, pero ya no hay garantía: si los procesos piden lo máximo en el peor orden, el interbloqueo es posible. Evitar es mantenerse siempre en estados seguros.

El **algoritmo del banquero** (*banker's algorithm*), de Dijkstra, lleva ese nombre por una analogía bancaria: un banquero tiene un capital y clientes con líneas de crédito. Solo presta si, después de prestar, puede seguir atendiendo a todos los clientes hasta que paguen. Sus datos, con **cinco procesos** P0 a P4 y tres tipos de recurso A, B y C, con **10, 5 y 7 unidades** en total:

| Proceso | Asignado (A B C) | Máximo (A B C) | Necesidad (A B C) |
|---|---|---|---|
| P0 | 0 1 0 | 7 5 3 | 7 4 3 |
| P1 | 2 0 0 | 3 2 2 | 1 2 2 |
| P2 | 3 0 2 | 9 0 2 | 6 0 0 |
| P3 | 2 1 1 | 2 2 2 | 0 1 1 |
| P4 | 0 0 2 | 4 3 3 | 4 3 1 |

La **necesidad** (*need*) es el máximo menos lo asignado. De los 10, 5 y 7 totales, lo asignado suma 7, 2 y 5, así que quedan **disponibles** (3, 3, 2). El **algoritmo de seguridad** busca una secuencia segura: parte de un vector de trabajo igual al disponible; busca un proceso cuya necesidad quepa en él; supone que ese proceso termina y devuelve sus recursos; y repite. Aquí encuentra **P1, P3, P4, P0, P2**: P1 necesita (1, 2, 2) y cabe en (3, 3, 2); al terminar devuelve (2, 0, 0) y el trabajo pasa a (5, 3, 2); sigue P3, luego P4, P0 y P2, y el vector termina en el total (10, 5, 7). El estado es seguro (P1, P3, P4, P2, P0 también vale).

*Diagrama: **El banquero con los cinco procesos.** Arriba, el vector de trabajo a lo largo del orden seguro P1, P3, P4, P0, P2: (3, 3, 2) → (5, 3, 2) → (7, 4, 3) → (7, 4, 5) → (7, 5, 5) → (10, 5, 7). Abajo, el caso de P4 pidiendo (3, 3, 0): el disponible quedaría en (0, 0, 2) y ningún proceso podría terminar. Al final, las tres peticiones del laboratorio.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/08-interbloqueos.html#08-diagrama-4))

Cuando un proceso pide recursos, el banquero hace tres comprobaciones, en este orden: (1) ¿la petición es menor o igual que la necesidad declarada del proceso? Si no, error. (2) ¿Es menor o igual que lo disponible? Si no, el proceso espera. (3) **Se simula la concesión** y se corre el algoritmo de seguridad sobre el estado resultante; si es seguro, se concede de verdad; si no, se niega y el proceso espera, aunque haya recursos.

*Diagrama: **Cómo decide el banquero.** Un diagrama de flujo vertical. La petición pasa tres filtros: ¿excede la necesidad? (error, se rechaza), ¿excede lo disponible? (el proceso espera) y, tras conceder en prueba, ¿pueden terminar todos? Si sí, se concede de verdad; si no, se deshace la prueba y el proceso espera.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/08-interbloqueos.html#08-diagrama-5))

Con los datos de arriba: **P1 pide (1, 0, 2)**. Hay recursos (3, 3, 2) y su necesidad es (1, 2, 2), así que pasa los dos primeros filtros. Concedida, el disponible queda en (2, 3, 0) y el estado sigue siendo seguro: **se concede**. **P4 pide (3, 3, 0)**: hay recursos y su necesidad lo permite, pero concedida el disponible bajaría a (0, 0, 2) y ningún proceso podría terminar (P3, el que menos necesita, quiere (0, 1, 1)). El estado sería inseguro: **se niega**, aunque haya recursos de sobra para atenderlo hoy. **P0 pide (0, 2, 0)**: queda (3, 1, 2), seguro (con la secuencia P3, P1, P2, P0, P4): **se concede**.

> **Laboratorio interactivo: El algoritmo del banquero paso a paso: decide si conceder una petición y mira si el estado sigue siendo seguro**
>
> Con el estado inicial pulsa «P1 pide (1, 0, 2)», «P4 pide (3, 3, 0)» y «P0 pide (0, 2, 0)» y compara lo que dice cada comprobación. Concede la de P1 con el botón y vuelve a evaluar otras peticiones sobre el nuevo estado. Después inventa una: pide más de la necesidad, o más de lo disponible, y mira qué filtro la detiene.
>
> Tres tipos de recurso, A, B y C, con 10, 5 y 7 unidades en total. La necesidad es lo que cada proceso aún puede pedir: máximo menos asignado. Un estado es seguro si existe un orden en que todos pueden terminar con lo que hay. El banquero concede una petición solo si, después de concederla, el estado sigue siendo seguro.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/08-interbloqueos.html#08-lab-2

El banquero es elegante, pero casi nadie lo usa en sistemas reales por tres razones: exige conocer de antemano el máximo de cada proceso, que casi nunca se sabe; supone un número fijo de procesos y de recursos; y es costoso, del orden de n²·m operaciones por cada petición (n procesos, m tipos de recurso). Sigue siendo la mejor forma de entender qué significa «seguro».

## Detectar y recuperar: matar, revertir o ignorar (el algoritmo del avestruz)

La tercera estrategia es no impedir nada, dejar que el interbloqueo ocurra y **detectarlo** (*detection*). Si cada recurso tiene una sola unidad, basta construir el **grafo de espera** (*wait-for graph*), que es el de asignación sin los recursos (una flecha de P a Q si P espera algo que tiene Q) y buscar ciclos. Si hay varias unidades, se usa una variante del algoritmo del banquero que no necesita los máximos: parte de lo disponible y de las peticiones **actuales**, y los procesos que no pueden terminar con eso quedan marcados como interbloqueados. El sistema lo corre cada cierto tiempo, o cuando la CPU baja sospechosamente.

Detectarlo es la mitad: hay que **recuperarse**. Hay tres opciones:

- **Matar procesos**: todos los del ciclo (drástico, pero seguro) o uno por uno hasta que el ciclo desaparezca, eligiendo la víctima por su costo (cuánto lleva calculado, cuántos recursos tiene).
- **Revertir** (*rollback*): volver a un punto anterior guardado y reintentar. Es lo que hacen las **bases de datos**: detectan el ciclo de esperas entre transacciones, eligen una **víctima**, deshacen su trabajo y le avisan, con un error como «*Deadlock found when trying to get lock; try restarting transaction*» (MySQL InnoDB) o «*deadlock detected*» (PostgreSQL). La aplicación debe reintentar.
- **Expropiar** recursos a un proceso para dárselos a otro, si el recurso lo permite.

Y existe una cuarta opción, deliberadamente irónica: el **algoritmo del avestruz** (*ostrich algorithm*): meter la cabeza en la tierra e ignorar el problema. Es lo que hacen Unix, Linux y Windows con los interbloqueos de **procesos de usuario**: si dos programas se cuelgan entre sí, el sistema no hace nada; el usuario mata uno. El razonamiento es de costos: los interbloqueos son raros, detectarlos o evitarlos cuesta en cada operación, y es más barato que el humano reinicie de vez en cuando. En cambio, el **núcleo** sí es cuidadoso consigo mismo: usa jerarquías de cerrojos y herramientas como lockdep, porque un interbloqueo dentro del núcleo cuelga toda la máquina.

> **En la práctica.** **Cómo mirar un interbloqueo de verdad.** Cuando un programa se cuelga sin gastar CPU, lo primero es pedirle a cada hilo dónde está parado. En Java, `jstack <pid>` (o `jcmd <pid> Thread.print`) vuelca las pilas de todos los hilos y, si encuentra un ciclo de cerrojos, lo dice con todas sus letras: «*Found one Java-level deadlock*». En Python, `py-spy dump --pid <pid>` y el módulo `faulthandler` muestran qué línea espera cada hilo. En C y C++, `gdb -p <pid>` con `thread apply all bt` muestra dónde espera cada hilo. En los tres casos se busca lo mismo: dos hilos, cada uno esperando un cerrojo que tiene el otro.

## *Livelock*, inanición e inversión de prioridad (el caso de la Mars Pathfinder, la herencia y el techo de prioridad están en Sistemas embebidos)

El interbloqueo tiene primos que se le parecen por fuera, pero necesitan otra cura:

- **Livelock** (*bloqueo vivo*): los procesos **no están quietos, están ocupados**, pero no avanzan, porque cada uno reacciona a lo que hace el otro. Es el par de personas que se cruzan en un pasillo y se mueven al mismo lado una y otra vez. En software, es el hilo que toma un cerrojo, ve que no puede tomar el segundo, suelta el primero y reintenta, en sincronía con otro que hace lo mismo. A diferencia del interbloqueo, gasta CPU. La cura es romper la simetría con **retrocesos aleatorios** (*random backoff*): esperar un tiempo distinto cada vez, como hace Ethernet cuando dos tarjetas transmiten a la vez.
- **Inanición**: un proceso espera sin fin, **aunque el sistema avanza** para los demás. Pasa con un lector que nunca entra porque los escritores tienen preferencia, o con un proceso de baja prioridad. A diferencia del interbloqueo, no hay ciclo: es una política injusta. Se cura con el **envejecimiento** (*aging*: subir poco a poco la prioridad de quien lleva mucho esperando), colas justas o espera acotada.
- **Inversión de prioridad** (*priority inversion*): una tarea de **alta** prioridad espera un cerrojo que tiene una de **baja**, y una tercera de prioridad **media**, que no necesita el cerrojo, se adelanta a la baja y la deja sin CPU. Resultado: la alta espera, indirectamente, a la media. No hay ciclo ni se cuelga para siempre, pero la urgente llega tarde.

*Diagrama: **Inversión de prioridad.** Dos líneas de tiempo con tres tareas: alta, media y baja. Arriba, sin herencia: la baja toma el cerrojo, la alta lo pide y se bloquea, la media despierta y corre largo rato porque tiene más prioridad que la baja, y la alta espera a las dos. Abajo, con herencia de prioridad: la baja hereda la prioridad de la alta, termina enseguida su sección crítica y la alta corre antes de que la media tenga turno.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/08-interbloqueos.html#08-diagrama-6))

La solución es la **herencia de prioridad** (*priority inheritance*): mientras la baja tiene un cerrojo que pide una más alta, se le sube temporalmente la prioridad a la de la alta, para que la media no se le adelante, y recupera la suya al soltarlo. El caso más famoso fue el de la sonda *Mars Pathfinder* en 1997, que se reiniciaba sola por una inversión de prioridad y se arregló desde la Tierra activando la herencia; los detalles, junto con el techo de prioridad, están en [Sistemas embebidos e IoT](https://aaramirez.github.io/sistemas-embebidos/temario.html).

> **Un caso real.** Un caso típico en una aplicación de inventario: la venta toma primero la fila de la venta y luego la del producto, y el reabastecimiento toma primero la del producto y luego la de la entrada. Casi nunca coinciden, pero de vez en cuando dos transacciones se cruzan, y la base de datos aborta una con un error de interbloqueo que el usuario ve como un «error al vender». El arreglo no toca la base de datos: basta con que las dos operaciones tomen las filas siempre en el mismo orden. Es el orden global de cerrojos aplicado a filas.

## La idea clave

Un **interbloqueo** exige cuatro condiciones a la vez: **exclusión mutua**, **retener y esperar**, **sin expropiación** y **espera circular**. Se ve en el **grafo de asignación**: un ciclo con una unidad por recurso es un interbloqueo. Se puede **prevenir** rompiendo una condición, y la más barata es el **orden global de cerrojos**; se puede **evitar** con el **algoritmo del banquero**, que concede solo si el estado resultante es **seguro**, pero necesita conocer los máximos; y se puede **detectar** y recuperar matando, revirtiendo (como las bases de datos) o, en la mayoría de los sistemas, **ignorar** el problema, el algoritmo del avestruz. Hay primos distintos: el *livelock*, que gasta CPU sin avanzar; la inanición, que es una política injusta; y la inversión de prioridad, que se arregla con herencia. Basta con romper una condición, y el orden global de cerrojos es la más barata.

## Pruébate

### Pruébate

- **¿Cuáles son las cuatro condiciones de Coffman y cuántas hay que romper para evitar el interbloqueo?**
  Respuesta: Exclusión mutua, retener y esperar, sin expropiación y espera circular. Basta con romper una, porque deben cumplirse las cuatro a la vez.
- **En un grafo de asignación donde cada recurso tiene una sola unidad, ¿qué significa que haya un ciclo?**
  Respuesta: Hay un interbloqueo: cada proceso del ciclo espera un recurso que tiene el siguiente, y ninguno puede avanzar para liberarlo. Si el grafo no tiene ciclo, no hay interbloqueo.
- **¿Por qué es seguro el estado inicial del banquero con 10, 5 y 7 unidades y qué orden lo demuestra?**
  Respuesta: Porque con lo disponible, (3, 3, 2), P1 puede terminar y devolver (2, 0, 0); luego pueden P3, P4, P0 y P2, en ese orden. Existe un orden en que todos terminan.
- **P4 pide (3, 3, 0) y hay recursos para dárselo. ¿Por qué el banquero lo niega?**
  Respuesta: Porque concedida, el disponible quedaría en (0, 0, 2) y ningún proceso podría terminar con eso: el estado sería inseguro, y el banquero solo concede si el estado resultante es seguro.
- **¿Por qué el orden global de cerrojos evita el interbloqueo, y por qué es la técnica más usada?**
  Respuesta: Porque si todos los hilos toman los cerrojos en el mismo orden, nadie puede esperar un cerrojo menor mientras tiene uno mayor, así que no se forma un ciclo (se rompe la espera circular). Es la más usada porque no cuesta tiempo de ejecución, solo disciplina de código.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo detecta Linux las tareas colgadas con el detector `hung_task`, y qué imprime cuando encuentra una?
   Pista: busca «Linux hung_task_timeout_secs khungtaskd».
2. ¿Qué es el protocolo de dos fases (*two-phase locking*) de las bases de datos y cómo se relaciona con los interbloqueos?
   Pista: busca «two-phase locking deadlock detection wait-for graph transactions».
3. ¿Qué es el techo de prioridad (*priority ceiling*) y en qué se diferencia de la herencia de prioridad?
   Pista: busca «priority ceiling protocol Sha Rajkumar Lehoczky».
4. ¿Cómo evita Go los interbloqueos de canales y qué es su detector «all goroutines are asleep»?
   Pista: busca «Go fatal error all goroutines are asleep deadlock».
5. ¿Qué es un cerrojo sin espera (*wait-free*) y en qué se diferencia de uno sin cerrojos (*lock-free*)?
   Pista: busca «wait-free lock-free obstruction-free progress guarantees».

## Para saber más

### Para saber más

- [Operating Systems: Three Easy Pieces, «Common Concurrency Problems»](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-bugs.pdf) · interbloqueos reales en programas reales y cómo se previenen, en inglés
- [Wikipedia, «Deadlock (computer science)»](https://en.wikipedia.org/wiki/Deadlock_%28computer_science%29) · las cuatro condiciones de Coffman y las estrategias de tratamiento, con las referencias originales, en inglés
- [Documentación del núcleo Linux: Runtime locking correctness validator](https://docs.kernel.org/locking/lockdep-design.html) · cómo lockdep vigila el orden de los cerrojos, en inglés
- [Edsger Dijkstra, «Een algorithme ter voorkoming van de dodelijke omarming»](https://www.cs.utexas.edu/~EWD/ewd01xx/EWD108.PDF) · el manuscrito original del algoritmo del banquero, en neerlandés

---

# Memoria virtual y paginación

*Cada proceso cree que tiene una memoria enorme, continua y solo suya, que empieza en la dirección 0. La memoria real es una sola, pequeña y compartida por todos. Este capítulo desarma ese truco: cómo el hardware traduce cada dirección que el programa escribe en la dirección verdadera, por qué la traducción se hace por páginas de 4 KiB, cómo se organizan las tablas para que no ocupen más que los datos y qué papel juega la TLB, la caché que hace que todo esto no cueste una fortuna.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-operativos/09-memoria-virtual.html.

El material de Computación está en proceso de curado: puede tener errores.

## El problema: varios procesos, una sola memoria física

Hasta el capítulo 8 el sistema de juguete repartía el procesador y ordenaba el acceso a los datos compartidos. Falta la otra mitad de la ilusión: la memoria. En el [capítulo 3](https://aaramirez.github.io/sistemas-operativos/03-procesos.html) vimos que cada proceso tiene un espacio de direcciones con texto, datos, montículo y pila. Ahora hay que preguntarse dónde viven esos espacios en una memoria física que es una sola. Cada proceso tiene un número, su **PID** (*process identifier*, identificador de proceso): `init` es el 1, `consola` el 2 y `lista` el 3.

> **Imagínalo así.** Imagina un edificio de oficinas con una sola planta física de 16 salas. Cada empresa del edificio tiene su propia numeración interna: «la sala 0» de una empresa es la recepción, y «la sala 0» de otra también. Nadie se confunde porque en la portería hay un directorio que traduce «empresa B, sala 2» a «sala 11 del edificio». A cada empresa le parece que tiene su propio edificio, y ninguna puede entrar a las salas de otra porque no tiene forma de nombrarlas. La memoria virtual es ese directorio.

Sin esa traducción, los problemas aparecen enseguida:

- **Colisiones.** Si cada programa se compilara para vivir en direcciones fijas de la memoria real, dos programas que quisieran las mismas direcciones no podrían correr a la vez. En el sistema de juguete, `consola` y `lista` esperan cargar su texto en 0x0000.
- **Protección.** Un error en un proceso (un puntero perdido) podría escribir en el código de otro o del núcleo. Aquí el hardware de [Arquitectura del computador](https://aaramirez.github.io/arquitectura-del-computador/13-interrupciones-y-privilegios.html) pone la MMU (*Memory Management Unit*, unidad de gestión de memoria) y los modos de privilegio, pero el sistema operativo decide qué se traduce a qué.
- **Tamaño.** Un programa podría necesitar más memoria que la instalada, o estar a medio cargar. La traducción permite que algunas direcciones no tengan, por ahora, ningún lugar físico (capítulo 10).

Dos vocabularios que conviene fijar. Una **dirección virtual** (*virtual address*) es la que usa el programa y la que el procesador genera al ejecutar `lw` o `sw`. Una **dirección física** (*physical address*) es la que llega de verdad a los chips de memoria. El **espacio de direcciones** (*address space*) de un proceso es el conjunto de direcciones virtuales que puede usar.

En el sistema de juguete, las cifras son pequeñas a propósito: **64 KiB de memoria física, en 16 marcos de 4 KiB**, y direcciones virtuales de **16 bits**. Cada proceso ve el mismo mapa: texto desde 0x0000, datos desde 0x1000, montículo desde 0x2000 hacia arriba y pila desde 0xFFFF hacia abajo. La figura muestra a dos procesos con ese mapa idéntico sobre marcos distintos.

*Diagrama: **Dos espacios virtuales privados sobre una sola memoria física.** A la izquierda, las 16 páginas de `consola` (PID 2), con tres mapeadas: texto (0x0), datos (0x1) y pila (0xF). A la derecha, las de `lista` (PID 3), con cuatro: texto, datos, montículo (0x2) y pila. En el centro, los 16 marcos: los dos primeros son del núcleo, tres son de `init`, tres de `consola`, cuatro de `lista` y cuatro están libres. Cada flecha sale de una página y llega al marco que la guarda. Las páginas grises no tienen marco: tocarlas produce un fallo. Se dibujan todas las páginas válidas ya cargadas; con la paginación bajo demanda (capítulo 10), al arrancar solo estarían en memoria dos de ellas y las demás se traerían al tocarlas.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/09-memoria-virtual.html#09-diagrama-1))

## Registros base y límite, segmentación y fragmentación externa

La solución más simple, de los años sesenta, es darle a cada proceso un bloque contiguo de memoria física y dos registros: **base** (*base*), donde empieza el bloque, y **límite** (*limit*), cuánto mide. Cada dirección virtual se suma a la base y, antes, se compara con el límite; si lo pasa, el hardware lanza una excepción. Es barato (una suma y una comparación) y protege: el proceso no puede nombrar nada fuera de su bloque.

Tiene dos defectos. El bloque tiene que ser tan grande como el proceso necesita en el peor caso, aunque entre la pila y el montículo haya un enorme hueco sin usar. Y a medida que los procesos nacen y mueren, la memoria queda llena de huecos de tamaños distintos: es la **fragmentación externa** (*external fragmentation*). Puede haber 4 casillas libres en total y no poder ubicar un proceso de 3, porque las libres están en huecos de 2, 1 y 1. Se puede **compactar** (mover los procesos para juntar los huecos), pero cuesta copiar toda la memoria.

La **segmentación** (*segmentation*) mejora lo primero: en lugar de un solo par base-límite por proceso, hay uno por **segmento** (texto, datos, pila), de modo que cada uno mide lo que necesita y la pila puede crecer sin arrastrar al resto. El procesador x86 de 16 bits y de 32 bits la usó a fondo; en x86-64 casi desapareció. El problema de fondo sigue: los segmentos tienen tamaños distintos y siguen fragmentando.

*Diagrama: **Tres maneras de repartir doce casillas iguales de memoria.** Con base y límite, cada proceso ocupa un bloque contiguo; las 4 casillas libres están en huecos de 2, 1 y 1, y un proceso de 3 no entra. Con segmentación, cada segmento es un bloque contiguo más chico, pero los huecos siguen apareciendo entre ellos. Con paginación, la memoria son marcos de tamaño fijo y las páginas de un proceso pueden estar en cualquier marco: un proceso de 3 páginas entra en tres marcos libres aunque no estén juntos.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/09-memoria-virtual.html#09-diagrama-2))

## Paginación: páginas, marcos y la traducción de direcciones

La idea que ganó es cortar todo en pedazos del mismo tamaño. La **paginación** (*paging*) divide el espacio virtual en **páginas** (*pages*) y la memoria física en **marcos** (*frames*) del mismo tamaño; hoy casi siempre de 4 KiB, que son 12 bits de dirección. Cualquier página cabe en cualquier marco, así que ya no hay fragmentación externa: un marco libre sirve para lo que sea.

Una dirección virtual se parte en dos. Los bits de arriba son el **número de página** (*virtual page number*, VPN) y los 12 de abajo, el **desplazamiento** (*offset*), la posición dentro de la página. La traducción solo cambia el número de página por el **número de marco** (*frame number*); el desplazamiento pasa intacto. En el sistema de juguete, de 16 bits, son 4 de página y 12 de desplazamiento: la dirección 0x2ABC es la página 0x2, desplazamiento 0xABC.

Para saber a qué marco va cada página, el sistema operativo mantiene por proceso una **tabla de páginas** (*page table*), un arreglo con una **entrada** (*page table entry*, PTE) por página. La de `lista` (PID 3) tiene 16 entradas, y solo cuatro son válidas:

| Página | Para qué sirve | Marco | Permisos |
|---|---|---|---|
| 0x0 | texto y la lista (0x0100) | 5 | lectura y ejecución |
| 0x1 | datos | 9 | lectura y escritura |
| 0x2 | montículo | 11 | lectura y escritura |
| 0xF | pila | 14 | lectura y escritura |

Con esa tabla, `lw t0, 0(a0)` con `a0` = 0x2ABC se traduce así: página 0x2, entrada con marco 0xB (11); la dirección física es 0xB000 + 0xABC = **0xBABC**. La figura sigue el recorrido; el programa nunca supo que su dato estaba en 0xBABC.

*Diagrama: **Traducir 0x2ABC en el proceso `lista`.** Cuatro participantes: el programa, la MMU, la tabla de páginas del PID 3 y la memoria. La MMU separa el número de página (0x2) del desplazamiento (0xABC), lee la entrada 2 de la tabla (marco 0xB, permisos de lectura y escritura), verifica que el acceso esté permitido, arma 0xB000 + 0xABC = 0xBABC y lee la memoria. La barra de la derecha cuenta lo que cuesta: una lectura de la tabla y una del dato.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/09-memoria-virtual.html#09-diagrama-3))

> **Laboratorio interactivo: Traductor de direcciones: escribe una dirección virtual y mira cómo se parte, qué entrada de la tabla usa y adónde cae**
>
> En el sistema de juguete, elige el proceso y el tipo de acceso, y escribe direcciones: prueba 0x2ABC, 0x0104, 0x3000 o 0xFFFC. Fíjate cuándo hay un fallo de página (la página no es válida) y cuándo un fallo de protección (existe, pero no se puede escribir en ella). Cambia a x86-64 y escribe 0x7F3A12345678: mira cómo se parte en cuatro índices de 9 bits y un desplazamiento, y cambia el tamaño de página para ver cómo se acorta el camino.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/09-memoria-virtual.html#09-lab-1

Hay dos costos de la paginación. El primero es la **fragmentación interna** (*internal fragmentation*): si un proceso necesita 5.000 bytes, se le dan dos páginas de 4.096 y se pierden 3.192 en la segunda; en promedio, media página por región. Páginas más grandes pierden más y páginas más chicas necesitan tablas más grandes, y por eso 4 KiB fue, por décadas, el punto medio. El segundo es que **cada acceso a memoria exige otro acceso a la tabla**. El resto del capítulo trata de cómo se reduce ese costo y el espacio de las tablas.

## Tablas de páginas de varios niveles en x86-64 y ARM

La tabla de 16 entradas del juguete cabe en 16 bytes. La de un proceso real, no. Con direcciones de 48 bits y páginas de 4 KiB hay 2³⁶ páginas posibles; con 8 bytes por entrada, una tabla plana pesaría **2³⁶ × 8 B = 512 GiB**, por proceso, y casi toda estaría vacía: un proceso típico usa unas decenas de megabytes dispersos en un espacio de 256 TiB.

La solución es una tabla **jerárquica**, un árbol. Una **tabla de varios niveles** (*multilevel page table*) parte el número de página en trozos: el primero elige una entrada de la tabla de nivel superior; esa entrada apunta a otra tabla, y el siguiente trozo elige una entrada de ella, y así hasta la última, que contiene el marco. Las ramas que no se usan simplemente no existen, y una entrada vacía en un nivel alto descarta de un golpe una región entera.

En x86-64, cada tabla es de 512 entradas de 8 bytes (4 KiB, una página justa) y hay cuatro niveles: 48 bits = 9 + 9 + 9 + 9 + 12. Se llaman **PML4** (*Page Map Level 4*), **PDPT** (*Page Directory Pointer Table*), **PD** (*Page Directory*) y **PT** (*Page Table*), y el registro **CR3** (*control register 3*, registro de control 3) guarda dónde está la de primer nivel. La dirección 0x7F3A12345678 se parte en los índices **254, 232, 145 y 325** y el desplazamiento 0x678. Una entrada de PML4 cubre 512 GiB de espacio virtual; una de PD, 2 MiB.

*Diagrama: **La traducción de 0x7F3A12345678 en x86-64.** Arriba, la dirección partida en sus cinco campos: cuatro índices de 9 bits (254, 232, 145, 325) y el desplazamiento de 12 bits (0x678). Abajo, el camino: CR3 apunta a la tabla PML4; su entrada 254 apunta a una PDPT; su entrada 232, a una PD; su entrada 145, a una PT; y la entrada 325 de la PT trae el número de marco, al que se suma 0x678. Son cuatro lecturas de tabla más la del dato.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/09-memoria-virtual.html#09-diagrama-4))

Las otras arquitecturas llegaron a lo mismo con variantes:

- **x86-64 con cinco niveles** (57 bits de dirección, 128 PiB), definido por Intel en 2017 (Linux lo soporta desde la versión 4.14) y que el núcleo activa solo para quien lo necesita.
- **ARM de 64 bits (AArch64)** usa cuatro niveles con 48 bits y páginas de 4 KiB, y tiene **dos registros base**: uno para la mitad baja del espacio (procesos de usuario) y otro para la alta (núcleo), de modo que cambiar de proceso solo cambia el primero. macOS en Apple Silicon usa páginas de **16 KiB**.
- **RISC-V** define varios esquemas: Sv32 (dos niveles, el del [capítulo 13 de Arquitectura](https://aaramirez.github.io/arquitectura-del-computador/13-interrupciones-y-privilegios.html)), Sv39 (tres niveles, 39 bits) y Sv48 (cuatro niveles).

El precio de un árbol es que, sin ayuda, **cada acceso del programa cuesta cuatro lecturas de tabla más la propia**. Si no hubiera un truco, la memoria virtual haría al computador cinco veces más lento.

## La TLB: una caché de traducciones (el hardware de la caché está en Arquitectura del computador)

El truco es el mismo de la [jerarquía de memoria](https://aaramirez.github.io/arquitectura-del-computador/11-jerarquia-de-memoria.html): recordar lo que se usó hace poco. La **TLB** (*Translation Lookaside Buffer*, búfer de traducción anticipada) es una caché dentro de la MMU, de unas decenas a unos pocos miles de entradas, que guarda pares «página → marco» (con sus permisos) ya traducidos. Si la página está, la traducción cuesta apenas un ciclo; si no, hay un **fallo de TLB** (*TLB miss*) y el hardware, en x86 y ARM, o el software, en algunas arquitecturas como MIPS (*Microprocessor without Interlocked Pipeline Stages*), recorre la tabla y guarda el resultado, desalojando una entrada vieja.

> **Imagínalo así.** Es la libreta de la recepcionista del edificio. Consultar el directorio grande es lento, así que anota las traducciones que usó hace poco: «empresa B, sala 2 es la sala 11». La mayoría de las visitas preguntan por las mismas salas, y casi siempre basta la libreta.

*Diagrama: **Un acceso a memoria con TLB, en sus dos caminos.** Arriba, el acierto: el procesador pide la página, la TLB la tiene y responde con el marco en cerca de un ciclo; luego se accede al dato. Abajo, el fallo, con otra página de `lista`, la 0x1 (marco 9): la TLB no la tiene, el recorredor de tablas lee la memoria (cuatro lecturas en x86-64, una en el juguete), guarda la traducción desalojando la más vieja y el acceso se repite y acierta.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/09-memoria-virtual.html#09-diagrama-5))

Funciona porque los programas tienen **localidad**: usan las mismas pocas páginas una y otra vez. El **tiempo efectivo de acceso** (*effective access time*) lo dice. Con una memoria de 100 ns, una TLB que cuesta 1 ns y cuatro lecturas de tabla en un fallo, y un 99 % de aciertos:

> 0,99 × (1 + 100) + 0,01 × (1 + 4 × 100 + 100) = **105 ns**, apenas un 5 % más que sin memoria virtual.

Con solo 50 % de aciertos serían 301 ns, tres veces más. La TLB tiene que acertar casi siempre, y por eso no es indiferente cómo recorre el programa sus datos: un arreglo recorrido en orden pisa cada página una vez y acierta casi siempre; el mismo arreglo recorrido saltando una fila entera por acceso toca una página distinta cada vez.

> **Laboratorio interactivo: La TLB en vivo: recorre una matriz por filas y por columnas y mira la tasa de aciertos**
>
> Elige el tamaño de la matriz y el número de entradas de la TLB. Compara las dos barras: por filas la tasa es siempre de 99,90 %, por columnas depende de si las páginas de la matriz caben en la TLB. Con la matriz de 1.024 × 1.024 (cada fila ocupa justo una página) y 16 entradas, el recorrido por columnas no acierta nunca. Baja la matriz hasta que sus páginas quepan y mira cómo el problema desaparece.
>
> Supuestos: páginas de 4 KiB, matriz guardada por filas desde una dirección alineada, TLB totalmente asociativa con reemplazo LRU, un acierto cuesta 1 ciclo y un fallo 30 ciclos (recorrido de la tabla con sus lecturas en caché).
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/09-memoria-virtual.html#09-lab-2

Hay un detalle que importa para el cambio de contexto del [capítulo 3](https://aaramirez.github.io/sistemas-operativos/03-procesos.html). La TLB guarda traducciones del proceso actual: si el núcleo cambia de proceso y cambia la tabla de páginas, las entradas viejas ya no sirven. La solución ingenua es **vaciar** la TLB en cada cambio, y es cara, porque el proceso nuevo arranca con la TLB fría. Los procesadores modernos etiquetan cada entrada con el identificador del proceso (**ASID**, *address space identifier*, en ARM y RISC-V; **PCID**, *process-context identifier*, en x86) y así no hace falta vaciarla. Cuando el núcleo cambia una traducción que otros núcleos pueden tener en su TLB, tiene que avisarles con una interrupción entre procesadores (un *TLB shootdown*, que es parte de lo que cuesta tener muchos núcleos; el hardware está en el [capítulo 14 de Arquitectura](https://aaramirez.github.io/arquitectura-del-computador/14-multinucleo-y-energia.html)).

## Bits de protección, páginas compartidas y bibliotecas dinámicas

Cada entrada de la tabla es más que un número de marco: lleva **bits de control**. Los nombres que usa este capítulo son los de RISC-V, el computador del curso; en x86 se llaman distinto: **P** (*present*, presente) hace de V, **R/W** junta lectura y escritura, **U/S** (*user/supervisor*) hace de U y **NX** (*no execute*) es lo contrario de X. Los habituales: **V** (válida), **R**, **W** y **X** (se puede leer, escribir y ejecutar), **U** (accesible desde modo usuario), **A** (accedida) y **D** (sucia, *dirty*, modificada). La MMU revisa V, R, W, X y U en cada acceso y lanza una excepción si el acceso no está permitido; el núcleo usa A y D para decidir qué página sacar cuando falta memoria (capítulo 10).

Esos bits son la base de varias defensas. El texto del programa va como lectura y ejecución, sin escritura, para que un error no sobrescriba el código. Las páginas de datos y la pila van como lectura y escritura, **sin ejecución** (el bit **NX**, *no execute*, de los procesadores modernos), para que un desbordamiento de búfer no pueda convertir datos en código. Las páginas del núcleo llevan U = 0 y el modo usuario no puede ni leerlas. Y el núcleo suele **aleatorizar** dónde coloca el montículo, la pila y las bibliotecas en cada ejecución (ASLR, *address space layout randomization*) para que un atacante no sepa dónde caer.

Como la tabla permite que dos páginas de dos procesos apunten al mismo marco, se puede **compartir** memoria sin copiarla. Es lo que pasa con las **bibliotecas dinámicas** (*shared libraries*; `.so` en Linux, `.dylib` en macOS, `.dll` en Windows): la biblioteca de C se carga una vez en la memoria física y se mapea, de solo lectura y ejecución, en el espacio de cada proceso que la usa. Cien procesos, una sola copia del código. Las partes que cada proceso modifica (sus variables globales) sí son marcos propios. Y los procesos pueden pedir explícitamente memoria compartida entre ellos, como vimos al hablar de comunicación entre procesos.

*Diagrama: **Páginas compartidas y bits de protección.** Los procesos A y B tienen cada uno su tabla. En las dos, la página 0x00400 (el texto de la biblioteca) apunta al mismo marco 0x41, con permisos de lectura y ejecución: una sola copia en memoria. Sus datos (0x00600) apuntan a marcos distintos, 0x52 y 0x63, con lectura y escritura. La página 0xFFFF8, del núcleo, tiene el bit U apagado: el modo usuario no puede tocarla. Abajo, los siete bits de una entrada.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/09-memoria-virtual.html#09-diagrama-6))

### Práctica (en la terminal): Mira el mapa de memoria de un proceso

Vas a ver las regiones del espacio de direcciones de un proceso en tu equipo. Son comandos de solo lectura. En Linux, cada `cat` es un proceso nuevo, y por eso puedes comparar dos corridas. En Windows y macOS los comandos miran el programa donde escribes (siempre el mismo proceso), así que sus direcciones no cambian entre corridas. En Windows, el programa gráfico VMMap de Sysinternals (de Microsoft, gratuito) da una vista con más detalle.

```
# Windows (PowerShell)
(Get-Process -Id $PID).Modules | Select-Object ModuleName, @{n='Base';e={'0x{0:X}' -f [int64]$_.BaseAddress}}, ModuleMemorySize

# macOS
vmmap $$ | head -40

# Linux
cat /proc/self/maps
cat /proc/self/maps
```

1. Busca el texto del propio programa (`pwsh.exe`, `zsh` o `cat`) y las bibliotecas compartidas (`ntdll.dll`, `libc` o `libsystem`). En Linux, busca además `[heap]` y `[stack]`; en macOS, las regiones `Stack` y `MALLOC`.
2. En Linux, compara las direcciones de las bibliotecas entre las dos corridas. En Windows y macOS, repite el comando: verás las mismas direcciones.

**Qué observar:** en Linux, los permisos de cada región (`r-xp` es lectura y ejecución, `rw-p` es lectura y escritura) y que ninguna lleva a la vez escritura y ejecución; las direcciones de las bibliotecas, la pila y el montículo cambian entre una corrida y otra por la aleatorización (ASLR), y la primera columna es el rango virtual (la memoria física no aparece, porque es asunto del núcleo). En Windows y macOS, la aleatorización de las bibliotecas cambia solo con cada arranque del equipo, y por eso aquí no se nota entre corridas; la lista de módulos de Windows no trae permisos, y para verlos hace falta VMMap o `vmmap` en macOS.

## Páginas grandes y tablas invertidas

Con 4 KiB, un programa que usa 1 GiB necesita 262.144 traducciones, y ninguna TLB las contiene. La respuesta es dejar que algunas regiones usen **páginas grandes** (*huge pages*): 2 MiB, o 1 GiB en x86-64. Una página de 2 MiB no usa el último nivel (la tabla PT): la entrada de PD apunta directo al marco, el desplazamiento es de 21 bits y el recorrido es de tres lecturas en lugar de cuatro. Y una sola entrada de TLB cubre 512 veces más memoria. (Cambia el tamaño de página en el laboratorio de arriba para ver la división de la dirección.)

El costo es la fragmentación interna y la dificultad de encontrar 2 MiB contiguos en la memoria física. Linux ofrece las **páginas grandes transparentes** (*transparent huge pages*), que el núcleo arma solo cuando puede, y las reservadas explícitamente (*hugetlbfs*); las usan las máquinas virtuales y las bases de datos.

La otra salida al tamaño de las tablas es darle la vuelta: en lugar de una tabla por proceso con una entrada por página virtual, una **tabla de páginas invertida** (*inverted page table*) tiene **una sola** para todo el sistema, con una entrada por **marco físico**, que dice qué proceso y qué página lo ocupan. Su tamaño depende de la memoria instalada y no del espacio de direcciones. El problema es buscar: dada una página virtual hay que encontrar su marco, y se resuelve con una **tabla de dispersión** (*hash*). Se usó en PowerPC y en Itanium; hoy casi no se ve, porque compartir memoria entre procesos es más incómodo (un marco tiene una sola entrada).

> **En la práctica.** **Las páginas grandes y el rendimiento de una base de datos.** Un motor de base de datos que reserva decenas de gigabytes de memoria compartida se ahoga en fallos de TLB si usa páginas de 4 KiB. Por eso muchos pueden pedir páginas grandes explícitas. Pero las transparentes pueden dar latencias impredecibles cuando el núcleo compacta memoria en segundo plano para armarlas, y por eso algunos productos, como Redis, recomiendan desactivarlas. La TLB es un recurso tan escaso que el tamaño de la página es una decisión de rendimiento del servidor.

## El sistema de juguete gana su tabla de páginas

El sistema de juguete ya tiene procesos, hilos, planificador y cerrojos; ahora cada proceso gana su **tabla de páginas de un nivel con 16 entradas**. Cada entrada ocupa un byte: los 4 bits de arriba son el marco y los de abajo son los bits V (bit 0), R (bit 1), W (bit 2) y X (bit 3). La entrada de la página 2 de `lista` es 0xB7: marco 0xB, válida, lectura y escritura. La de la página 0 es 0x5B (marco 5, válida, lectura y ejecución). La tabla de 16 bytes cabe en un marco, y el bloque de control del proceso (PCB, *process control block*) del [capítulo 3](https://aaramirez.github.io/sistemas-operativos/03-procesos.html) gana un campo con su dirección, que el cambio de contexto carga en el registro de la MMU (`satp`, *supervisor address translation and protection*, en el computador del curso).

La memoria física se reparte así: los **marcos 0 y 1 son del núcleo** y los otros 14 se entregan a los procesos con un mapa de bits de marcos libres. Al cargar `lista` como PID 3, el núcleo pide marcos para el texto (con la lista de 0x0100 dentro de la página 0), los datos y la pila, y arma su tabla; el montículo sale después, con la nueva llamada al sistema **15, `sbrk`**, que le pide al núcleo una página más: este la pone en la entrada 2 con marco 11. Con la memoria virtual, el cargador ya no pone a cada proceso en marcos contiguos (en el capítulo 1 la consola estaba en el marco 2 y `lista` en el 3): los marcos los elige el núcleo, y por eso los de `lista` son 5, 9, 11 y 14. Su tabla tiene cuatro páginas válidas, pero con la paginación bajo demanda del [capítulo 10](https://aaramirez.github.io/sistemas-operativos/10-paginacion-bajo-demanda.html) solo se cargan en marcos las que el programa toca. Una dirección sin entrada válida produce un fallo de página, y lo que el núcleo hace entonces es el tema del siguiente capítulo.

**Tabla con todas las páginas cargadas** (con paginación bajo demanda, capítulo 10, al principio solo 2 están en memoria):

| Proceso | Páginas válidas (marcos) |
|---|---|
| `init` (PID 1) | 0 → 6, 1 → 7, 0xF → 8 |
| `consola` (PID 2) | 0 → 2, 1 → 3, 0xF → 4 |
| `lista` (PID 3) | 0 → 5, 1 → 9, 2 → 11, 0xF → 14 |

Marcos libres: 10, 12, 13 y 15.

> **Un caso real.** En enero de 2018 se divulgó **Meltdown**, una falla de diseño de muchos procesadores que permitía a un programa sin privilegios leer memoria del núcleo, a pesar del bit U. El procesador ejecutaba por adelantado la lectura prohibida y dejaba rastros medibles en la caché antes de lanzar la excepción de protección. La defensa en Linux fue el **aislamiento de tablas de páginas del núcleo** (KPTI, *kernel page-table isolation*): mientras corre código de usuario, la tabla del proceso ya no contiene el núcleo, salvo un pequeño trozo para entrar. Cada llamada al sistema pasó a cambiar de tabla, y por eso las etiquetas PCID, que evitan vaciar la TLB en ese cambio, pasaron de detalle a necesidad. El episodio muestra hasta dónde la seguridad del sistema operativo depende de cómo está armada la tabla de páginas.

## La idea clave

La memoria virtual le da a cada proceso un espacio de direcciones **privado y contiguo**, y el hardware lo traduce **página por página**: el número de página se cambia por el de un marco mediante la **tabla de páginas** y el desplazamiento pasa intacto. Cortar en pedazos del mismo tamaño elimina la fragmentación externa; las **tablas de varios niveles** hacen que solo exista lo que se usa, y la **TLB** esconde el costo de recorrerlas porque los programas tienen localidad. Los **bits de la entrada** (V, R, W, X, U) convierten la tabla en el mecanismo de protección: el núcleo decide qué se mapea y con qué permisos, y la MMU lo hace cumplir en cada acceso.

## Pruébate

### Pruébate

- **En el sistema de juguete, `lista` lee la dirección 0x2ABC. ¿A qué dirección física va y por qué?**
  Respuesta: A 0xBABC. Es la página 0x2, desplazamiento 0xABC; la entrada 2 de su tabla dice marco 0xB, y 0xB × 4 KiB = 0xB000 más 0xABC da 0xBABC.
- **¿Qué pasa si `lista` escribe en la dirección 0x0104?**
  Respuesta: Hay un fallo de protección. La página 0 existe (marco 5), pero tiene permisos de lectura y ejecución, sin escritura; la MMU lanza una excepción y el núcleo termina el proceso.
- **¿Qué pasa si `lista` lee la dirección 0x3000?**
  Respuesta: Hay un fallo de página: la entrada 3 de su tabla no es válida. El núcleo decide qué hacer (capítulo 10): crear la página, cargarla de disco o terminar el proceso.
- **Con direcciones de 48 bits, páginas de 4 KiB y entradas de 8 bytes, ¿cuánto pesaría una tabla plana y por qué no se usa?**
  Respuesta: Pesaría 2³⁶ × 8 B = 512 GiB por proceso, casi toda vacía. Por eso se usa un árbol de cuatro niveles, donde solo existen las tablas de las regiones que el proceso usa.
- **Con 99 % de aciertos de TLB, una memoria de 100 ns y cuatro lecturas de tabla en cada fallo, ¿cuál es el tiempo efectivo de acceso?**
  Respuesta: 0,99 × 101 + 0,01 × 501 = 105 ns, un 5 % más que sin traducción.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cuánto cuesta un *TLB shootdown* y qué técnicas lo reducen, como la invalidación por lotes o el uso de PCID para no invalidar todo?
   Pista: busca «TLB shootdown batching PCID cost Linux».
2. ¿Cómo hace Linux para aleatorizar el espacio de direcciones y cuántos bits de aleatoriedad da en x86-64?
   Pista: busca «Linux ASLR entropy mmap_rnd_bits».
3. ¿Cómo pone el hardware los bits «accessed» y «dirty» al recorrer la tabla, y qué pasa en los procesadores que lo dejan al software?
   Pista: busca «x86 page table accessed dirty bit set by hardware».
4. ¿Cómo gestionan la memoria virtual las máquinas virtuales con paginación anidada (EPT, *Extended Page Tables*, en Intel; NPT, *Nested Page Tables*, en AMD)?
   Pista: busca «nested paging EPT two-dimensional page walk».
5. ¿Qué cambia en el diseño del núcleo cuando las páginas son de 16 KiB, como en Apple Silicon?
   Pista: busca «Apple Silicon 16K page size Linux Asahi».

## Para saber más

### Para saber más

- [Operating Systems: Three Easy Pieces, «Paging: Introduction»](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-paging.pdf) · la paginación y la tabla de páginas con ejemplos pequeños, en inglés
- [Operating Systems: Three Easy Pieces, «Paging: Faster Translations (TLBs)»](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-tlbs.pdf) · la TLB, sus aciertos y qué pasa en un cambio de contexto, en inglés
- [Operating Systems: Three Easy Pieces, «Paging: Smaller Tables»](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-smalltables.pdf) · tablas de varios niveles e invertidas, en inglés
- [Documentación del núcleo Linux: el mapa de memoria virtual de x86-64](https://docs.kernel.org/arch/x86/x86_64/mm.html) · cómo reparte Linux los 48 y los 57 bits de dirección, en inglés
- [Manual de Linux: /proc/pid/maps](https://man7.org/linux/man-pages/man5/proc_pid_maps.5.html) · qué significa cada columna del mapa de memoria, en inglés
- [VMMap de Sysinternals](https://learn.microsoft.com/en-us/sysinternals/downloads/vmmap) · el mapa de memoria de un proceso en Windows

---

# Fallos de página y reemplazo

*La tabla de páginas del capítulo anterior tenía un bit V y, hasta ahora, V = 0 era un error. Este capítulo le da otro significado: «la página existe, pero todavía no está en memoria». Con eso el sistema operativo puede ejecutar programas más grandes que la memoria, arrancarlos sin leerlos enteros, copiar un proceso sin copiar sus datos y leer un archivo como si fuera un arreglo. El precio es decidir qué página sacar cuando la memoria se llena, y ahí un algoritmo mediocre es la diferencia entre un equipo ágil y uno que se arrastra.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-operativos/10-paginacion-bajo-demanda.html.

El material de Computación está en proceso de curado: puede tener errores.

## Paginación bajo demanda: la página llega cuando se toca

Un programa de 100 MiB rara vez usa los 100 MiB en el primer segundo: usa el código de arranque, unas pocas estructuras, y deja el resto (las funciones de errores, los menús que nadie abre) sin tocar. Leerlo entero antes de empezar sería un desperdicio de tiempo y de memoria.

> **Imagínalo así.** Piensa en una biblioteca con un escritorio pequeño. Pides un libro al archivo cuando lo necesitas, no cuando entras a la biblioteca: ir al archivo tarda mucho, así que conviene pedirlo solo si de verdad se va a leer. Y como el escritorio se llena, de vez en cuando hay que devolver un libro para hacer espacio. La **paginación bajo demanda** es esa política: una página llega a la memoria **cuando se toca**, y no antes.

La **paginación bajo demanda** (*demand paging*) deja que las páginas de un proceso estén en la memoria física o en el disco. En la entrada de la tabla, el bit V (de [el capítulo 9](https://aaramirez.github.io/sistemas-operativos/09-memoria-virtual.html)) dice cuál es el caso: V = 1, la página está en un marco; V = 0, no está, y el resto de la entrada puede guardar dónde buscarla (en el archivo ejecutable, en el **área de intercambio** (*swap area*, la zona del disco donde se guardan las páginas que salieron de la memoria) o en ninguna parte, si hay que crearla vacía). El ejecutable se carga **sin leer sus páginas**: el núcleo solo arma la tabla con todas las entradas en V = 0 y deja que los primeros accesos las traigan.

En el sistema de juguete, el cargador de `lista` ya no copia nada. Crea la tabla con las 16 entradas inválidas y empieza a ejecutar en 0x0000. El programa de la lista hace 38 accesos a memoria (33 instrucciones y 5 lecturas de la lista) y todos caen en la página 0: **un solo fallo**, el de la primera instrucción, y de ahí en adelante todo acierta. La pila (página 0xF) se carga al tocarla por primera vez, cuando `lista` llama a `write`: con eso `lista` ocupa solo 2 marcos, el de la página 0 y el de la pila, aunque su tabla tenga cuatro páginas válidas (capítulo 9).

El mecanismo vale la pena por una razón de números. Un acceso a la memoria cuesta unos 100 ns; leer del disco giratorio cuesta unos 8 ms, **80.000 veces más**. Si la probabilidad de fallo es *p*, el tiempo efectivo de acceso es 100 × (1 − *p*) + 8.000.000 × *p* nanosegundos. Con *p* = 1/1.000 sale 8.100 ns, **81 veces más lento** que sin fallos. Para que la lentitud no pase del 10 %, hay que fallar menos de una vez cada 800.000 accesos. Todo el capítulo es sobre cómo lograrlo.

## Un fallo de página paso a paso

Un **fallo de página** (*page fault*) es una excepción que lanza la **MMU** (*Memory Management Unit*, unidad de gestión de memoria) cuando una traducción no puede completarse. No es siempre un error: es la manera en que el hardware le dice al núcleo «necesito ayuda con esta dirección». En RISC-V (la arquitectura abierta de procesadores del curso), las causas son 12 (falla al buscar una instrucción), 13 (al leer un dato) y 15 (al escribir), y el hardware deja en `sepc` la instrucción que falló y en `stval` la dirección que la causó; es la misma trampa del [capítulo 13 de Arquitectura](https://aaramirez.github.io/arquitectura-del-computador/13-interrupciones-y-privilegios.html).

El manejador del núcleo distingue tres casos:

1. **Dirección ilegal.** No pertenece a ninguna región del proceso (un puntero perdido) o el permiso no alcanza. El núcleo termina el proceso con la señal `SIGSEGV` (*segmentation fault*, aunque ya no haya segmentos).
2. **Fallo menor** (*minor fault*). La página es legal y el contenido ya está en memoria (en otro marco, o en la **caché de páginas**, *page cache*, la parte de la memoria donde el núcleo guarda los bloques de archivos ya leídos); solo falta arreglar la tabla. Cuesta microsegundos.
3. **Fallo mayor** (*major fault*). La página es legal pero hay que traerla del disco. Cuesta milisegundos, y el proceso se bloquea.

El recorrido del fallo mayor tiene ocho pasos. La instrucción que falla **no termina**; después de resolver el problema, se **repite** desde el principio, y esa es una exigencia de diseño del hardware: la instrucción tiene que poder reiniciarse sin efectos a medias.

*Diagrama: **Un fallo de página mayor, de la instrucción que falla a la que se repite.** El programa ejecuta `lw` sobre 0x3ABC; la MMU encuentra la entrada 3 con V = 0 y lanza la excepción (causa 13, `stval` = 0x3ABC). El núcleo comprueba que la dirección es legal (es el montículo) y busca un marco libre, o elige una víctima. Pide la lectura al disco y bloquea al proceso; el planificador corre otro. Unos 8 ms después, el disco interrumpe. El núcleo completa la entrada (marco, V = 1), pasa el proceso a listo y regresa con `sret`: el `lw` se repite y ahora funciona. La barra de la derecha muestra que casi todo el tiempo es esperar al disco.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/10-paginacion-bajo-demanda.html#10-diagrama-1))

## Reemplazo: FIFO, el algoritmo óptimo de Bélády y LRU

Cuando falla una página y **no hay marcos libres**, hay que escoger una **víctima** (*victim*): una página que sale de memoria para dejar su marco. Si la víctima fue modificada (su bit D, *dirty*, vale 1), primero hay que escribirla al disco; si no, basta con descartarla, porque hay una copia idéntica. La elección es el **algoritmo de reemplazo** (*page replacement algorithm*).

Para comparar, se usa una **cadena de referencias** (*reference string*), la lista de páginas que el programa toca, en orden. La del curso tiene 20 referencias: 7 0 1 2 0 3 0 4 2 3 0 3 2 1 2 0 1 7 0 1. Se mide cuántos fallos produce cada algoritmo con 3 y con 4 marcos.

- **FIFO** (*first in, first out*): sale la página que lleva más tiempo en memoria. Es simple (una cola) y no mira para nada cómo se usa cada página: puede sacar justo la que está en pleno uso. Con 3 marcos, **15 fallos**.
- **Óptimo** (*optimal*, OPT o MIN), de László Bélády (1966): sale la página que **tardará más en volver a usarse**. Es el mejor posible, y es imposible de implementar, porque exige conocer el futuro. Sirve como regla para medir a los demás. Con 3 marcos, **9 fallos**.
- **LRU** (*least recently used*, la menos usada recientemente): sale la que lleva más tiempo sin tocarse. Se apoya en que el pasado reciente predice el futuro cercano, y esa es la localidad. Con 3 marcos, **12 fallos**.

*Diagrama: **FIFO con 3 marcos sobre la cadena del curso.** Cada columna es una referencia; debajo, el contenido de los tres marcos. Las celdas naranja son los fallos y muestran la página recién cargada. Hay 15 fallos en 20 referencias, y los cinco aciertos son las referencias 5, 12, 13, 16 y 17. Cada fallo, cuando la memoria está llena, saca la página más antigua, sin importar si se usó hace un instante.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/10-paginacion-bajo-demanda.html#10-diagrama-2))

Con 4 marcos las cifras son: FIFO **10**, óptimo **8**, LRU **8**. LRU rastrea al óptimo de cerca en esta cadena, y por eso es el modelo de lo que se busca. El problema es que implementarlo exactamente exige anotar el momento de **cada** acceso a memoria (o mover la página al frente de una lista en cada acceso), y eso no se puede pedir al hardware en cada `lw`. Lo veremos en la sección del reloj.

*Diagrama: **Fallos de página de cuatro algoritmos en 20 referencias.** Con 3 marcos: FIFO 15, óptimo 9, LRU 12 y reloj 14. Con 4 marcos: FIFO 10, óptimo 8, LRU 8 y reloj 9. El óptimo es un piso teórico; LRU y el reloj se acercan, y FIFO queda más lejos.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/10-paginacion-bajo-demanda.html#10-diagrama-3))

> **Laboratorio interactivo: Simulador de reemplazo: escribe una secuencia de referencias, elige el algoritmo y el número de marcos, y cuenta los fallos**
>
> Con la cadena del capítulo y 3 marcos, prueba FIFO, óptimo, LRU y reloj: deben dar 15, 9, 12 y 14 fallos. Sube a 4 marcos y mira 10, 8, 8 y 9. Después escribe tu propia cadena, o usa «Ciclo de 4 páginas»: es la cadena en la que LRU y FIFO fallan siempre cuando los marcos no alcanzan, porque el programa pide justo la página que acaba de sacar.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/10-paginacion-bajo-demanda.html#10-lab-1

## La anomalía de Bélády: más marcos, más fallos

Parece obvio que más memoria produce menos fallos. Con FIFO no siempre es cierto. En 1969, Bélády, Nelson y Shedler mostraron una cadena en la que **añadir un marco aumenta los fallos**. Con la cadena 1 2 3 4 1 2 5 1 2 3 4 5 y FIFO: con 3 marcos hay **9 fallos** y con 4 marcos hay **10**. Es la **anomalía de Bélády** (*Bélády's anomaly*).

Pasa porque FIFO no mira el uso. Con 4 marcos, FIFO mantiene en memoria un conjunto de páginas que **no contiene** al que habría tenido con 3: las páginas que salen son otras, y justo las que el programa pide a continuación. Con LRU la anomalía no puede ocurrir. LRU es un **algoritmo de pila** (*stack algorithm*): el conjunto de páginas que guarda con *k* marcos siempre está **incluido** en el que guarda con *k* + 1. Más marcos solo agregan páginas, nunca cambian cuáles hay. Con LRU esa cadena da **10** fallos con 3 marcos y **8** con 4.

*Diagrama: **Fallos según el número de marcos, con la cadena 1 2 3 4 1 2 5 1 2 3 4 5.** FIFO: 12, 12, 9, 10, 5, 5, 5; sube de 9 a 10 al pasar de 3 a 4 marcos. LRU: 12, 12, 10, 8, 5, 5, 5; nunca sube. El óptimo, en trazo punteado: 12, 9, 7, 6, 5, 5, 5. A partir de 5 marcos caben las cinco páginas distintas y solo fallan las cinco primeras cargas.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/10-paginacion-bajo-demanda.html#10-diagrama-4))

> **Laboratorio interactivo: Busca la anomalía de Bélády: con FIFO, sube de 3 a 4 marcos y mira subir los fallos**
>
> Con la cadena de Bélády, usa «Subir de 3 a 4 marcos» y compara las barras de FIFO y LRU. Haz clic en las columnas para mirar otros números de marcos. Después usa «Buscar anomalías» sobre tu propia cadena: prueba con la del capítulo y verás que no tiene ninguna. La anomalía es rara en programas reales, pero demuestra que un algoritmo que no mira el uso puede portarse de una manera que contradice la intuición.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/10-paginacion-bajo-demanda.html#10-lab-2

## El algoritmo del reloj y sus variantes en sistemas reales

LRU es lo que se quiere y no se puede pagar. El hardware ofrece una pista barata: el bit **A** (*accessed* o *referenced*, el de referencia) de cada entrada, que la MMU pone en 1 cada vez que se usa la página. El núcleo lo lee y lo apaga cuando quiere. Con ese solo bit se aproxima LRU.

El **algoritmo del reloj** (*clock*, o de la segunda oportunidad, *second chance*) coloca los marcos en un círculo con una **manecilla**. Cuando hace falta una víctima, mira el marco al que apunta la manecilla: si su bit A vale 0, es la víctima; si vale 1, lo **baja a 0** («segunda oportunidad») y avanza. Una página que se vuelve a usar antes de que la manecilla dé la vuelta se salva, y una que nadie toca cae. Con la cadena del curso da **14 fallos** con 3 marcos y **9** con 4: casi lo de LRU, con un bit y una manecilla.

*Diagrama: **El reloj cuando llega la página 4.** A la izquierda, los tres marcos con las páginas 2, 0 y 3, todos con bit 1, y la manecilla en el marco 0. La manecilla barre: baja el bit del marco 0, del 1 y del 2, y regresa al marco 0, que ya tiene bit 0: es la víctima. A la derecha, el resultado: la página 4 ocupa el marco 0 con bit 1, los marcos 1 y 2 quedaron con bit 0 y la manecilla pasó al marco 1.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/10-paginacion-bajo-demanda.html#10-diagrama-5))

Hay variantes. El reloj **mejorado** (*enhanced second chance*) mira dos bits juntos, A y D, y prefiere víctimas que no se usaron y **no están sucias**, porque sacarlas no cuesta una escritura a disco. Los sistemas reales hacen lo mismo con más cuidado:

- **Linux** mantiene listas de páginas **activas** e **inactivas** y mueve las páginas entre ellas según el bit A (una familia de ideas parecida al reloj), y un hilo del núcleo, `kswapd`, recupera memoria antes de que se acabe. Desde la versión 6.1 existe una variante con varias generaciones, llamada MGLRU (*multi-generational LRU*, LRU de varias generaciones).
- **Windows** da a cada proceso un **conjunto de trabajo** con un mínimo y un máximo, y recorta los de los procesos que más memoria tienen cuando escasea; las páginas recortadas pasan a listas de «espera» o «modificadas» y siguen recuperables sin ir al disco mientras no se reutilicen.
- **macOS** primero **comprime** páginas poco usadas dentro de la propia memoria y solo después las manda al disco.

> **En la práctica.** **Comprimir antes de escribir al disco.** Linux ofrece `zswap` y `zram`, y macOS comprime memoria por omisión: antes de mandar una página al disco, la comprimen y la dejan en un trozo reservado de la memoria. Descomprimir cuesta microsegundos y leer del disco, milisegundos, así que un equipo con poca memoria se siente mucho mejor. Por eso un portátil con muchas pestañas abiertas se arrastra solo cuando la compresión ya no alcanza y empieza a escribir y leer de verdad del disco.

## El conjunto de trabajo, la hiperpaginación (*thrashing*) y el área de intercambio

Cada programa, en cada etapa, usa un puñado de páginas. En 1968, Peter Denning llamó **conjunto de trabajo** (*working set*) al grupo de páginas que un proceso usó en sus últimas referencias. Mientras todos los conjuntos de trabajo quepan en memoria, los fallos son pocos. Si **no caben**, cada proceso expulsa páginas que otro necesita enseguida: todos fallan sin parar y la CPU (*Central Processing Unit*, unidad central de procesamiento) pasa casi todo el tiempo esperando al disco. Es la **hiperpaginación** (*thrashing*), y es peor de lo que parece, porque al ver la CPU desocupada un planificador ingenuo **admite más procesos**, que empeoran la situación.

Con el modelo del laboratorio (14 marcos para procesos, conjuntos de 3 marcos, cada proceso usa la CPU el 40 % del tiempo si no espera): la utilización sube con cada proceso, de 37,0 % a 60,4 %, 75,0 % y **84,3 % con 4 procesos**, porque 4 × 3 = 12 marcos caben. Con un quinto proceso, los conjuntos suman 15 y no caben en 14: la utilización **cae a 36,3 %**, con seis a 5,8 %, y sigue hasta menos de 2 %. La solución no es más procesos sino **menos**: suspender uno y mandar todas sus páginas al disco. Un sistema real vigila la frecuencia de fallos de cada proceso (el esquema de «frecuencia de fallos de página», *PFF*) y, si no hay salida, el núcleo mata un proceso para liberar memoria; en Linux, el «asesino por falta de memoria» (*OOM killer*, de *out of memory*).

*Diagrama: **La CPU ocupada según los procesos en memoria.** Barras para 1 a 12 procesos: 37,0 %, 60,4 %, 75,0 %, 84,3 %, 36,3 %, 5,8 %, 3,1 %, 2,3 %, 1,9 %, 1,7 %, 1,6 % y 1,6 %. Las cuatro primeras (azul) caben en los 14 marcos; de la quinta en adelante (naranja) los conjuntos de trabajo no caben y el sistema entra en hiperpaginación.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/10-paginacion-bajo-demanda.html#10-diagrama-6))

> **Laboratorio interactivo: Hiperpaginación: agrega procesos hasta que la CPU se queda esperando al disco**
>
> Sube de a un proceso con el conjunto de trabajo en 3 y 14 marcos: la utilización sube hasta 4 procesos y se desploma con el quinto. Agranda la memoria a 24 marcos y mira cómo el pico se mueve a 8 procesos. Baja el tiempo de disco de 8 ms a 1 ms (como una unidad de estado sólido, SSD, *solid-state drive*) y mira que el desplome se suaviza, pero no desaparece.
>
> Modelo: cada proceso usa la CPU el 40 % del tiempo si no espera al disco; una referencia dura 100 ns; la probabilidad de fallo es 0,000001 más 0,01 × (1 − f)², con f la fracción del conjunto de trabajo que cabe. La utilización es 1 − (1 − b)ⁿ, con b la fracción de CPU que logra cada proceso.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/10-paginacion-bajo-demanda.html#10-lab-3

¿Dónde van las páginas que salen? Al área de intercambio: una partición o un archivo del disco reservado para eso (`swap` en Linux, `pagefile.sys` en Windows, archivos `swapfile` en macOS). Solo guarda páginas que no tienen otro respaldo. Las del texto de un programa no se escriben allí: si hace falta el marco, se **descartan**, porque se pueden volver a leer del ejecutable. Las de datos modificados sí necesitan intercambio.

## *Copy-on-write*: por qué `fork` es barato

Del [capítulo 3](https://aaramirez.github.io/sistemas-operativos/03-procesos.html) quedó una pregunta: `fork` crea un hijo con una copia exacta de la memoria del padre, y un proceso de varios gigabytes se «copia» en microsegundos. No se copia nada. Con **copiar al escribir** (*copy-on-write*, COW), el núcleo copia solo la **tabla de páginas**: las dos tablas apuntan a los mismos marcos, y todas las páginas que se podían escribir se marcan como **solo lectura** con una marca COW, más un contador de cuántas tablas usan cada marco.

Mientras los dos solo lean, comparten todo. Cuando uno **escribe**, la MMU ve que la página es de solo lectura y lanza un fallo de protección. El núcleo reconoce la marca COW, **copia ese único marco** a uno libre, apunta la tabla del que escribió a la copia con permiso de escritura, baja el contador y regresa. Solo se copia lo que de verdad cambia. Y el caso más común, `fork` seguido de `exec`, **no copia nada**: el hijo tira su memoria enseguida.

*Diagrama: **`fork` con copy-on-write.** El padre llama a `fork`; el núcleo copia solo la tabla, marca las páginas de escritura como de solo lectura con COW, y el marco 9 queda con contador 2. El hijo escribe en la página 1 (0x1000): la MMU lanza un fallo de protección, el núcleo copia el marco 9 al marco 10 (libre), apunta la tabla del hijo al marco 10 con escritura y baja el contador del 9 a 1. El hijo repite la escritura y funciona; el padre sigue con el marco 9.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/10-paginacion-bajo-demanda.html#10-diagrama-7))

> **Un caso real.** Algunos almacenes de datos en memoria guardan una copia en disco haciendo `fork`: el hijo, que ve la memoria **congelada** en el instante del `fork` gracias a COW, escribe el archivo, mientras el padre sigue atendiendo peticiones. La instantánea es barata al inicio. Pero cada página que el padre modifica mientras el hijo trabaja se **copia**, y con muchas escrituras la memoria puede acercarse al doble. Los administradores lo tienen que prever, y es una razón más para entender qué hay detrás de `fork`.

## Archivos mapeados en memoria con `mmap`

La misma maquinaria sirve para leer archivos. La llamada **`mmap`** (*memory map*) le pide al núcleo que una región del espacio de direcciones **sea** un archivo: las páginas se arman con V = 0 y, al tocarlas, un fallo mayor trae el bloque correspondiente. El programa lo lee con un `lw` cualquiera, como un arreglo; no hay `read` ni copias entre búferes. Cuando el mapa es compartido y se escribe, las páginas sucias vuelven al archivo. En Windows hace lo mismo `CreateFileMapping` con `MapViewOfFile`.

El núcleo lo usa para cargar ejecutables y bibliotecas dinámicas: cada biblioteca es un `mmap` del archivo, y por eso el mismo texto se comparte entre procesos, como vimos en el capítulo 9. También hay mapas **anónimos**, sin archivo, que dan páginas a cero: es lo que usan los asignadores de memoria como `malloc` para los bloques grandes (en glibc, la biblioteca de C de Linux, a partir de 128 KiB por omisión).

El sistema de juguete gana en este capítulo tres cosas. La **paginación bajo demanda** (el cargador deja las 16 entradas inválidas y el manejador de fallos las completa), el **reemplazo con el reloj** sobre los 14 marcos de procesos, con una entrada de tabla que crece de 1 a 2 bytes para alojar los bits **A**, **D** y **COW**, y la llamada al sistema **16, `mmap`**, que por ahora solo crea regiones anónimas; los archivos llegan en el [capítulo 11](https://aaramirez.github.io/sistemas-operativos/11-sistemas-de-archivos.html), junto con `open`. El área de intercambio es una zona del disco separada de la que usa el sistema de archivos.

### Práctica (en la terminal): Cuenta los fallos de página de un comando

Vas a medir cuántos fallos de página produce un comando corto, y comparar dos corridas seguidas. Son comandos de solo lectura. En Windows no hay `time -v`: el campo `PageFaults` de WMI (*Windows Management Instrumentation*) cuenta los fallos del proceso, y el Administrador de tareas tiene la columna «Errores de página» en la pestaña Detalles.

```
# Windows (PowerShell)
(Get-CimInstance Win32_Process -Filter "ProcessId=$PID").PageFaults
$x = 1..2000000 | ForEach-Object { $_ }
(Get-CimInstance Win32_Process -Filter "ProcessId=$PID").PageFaults

# macOS
/usr/bin/time -l python3 -c "print(sum(range(10**6)))"
/usr/bin/time -l python3 -c "print(sum(range(10**6)))"

# Linux
# (si «time» no existe: instala el paquete «time»)
/usr/bin/time -v python3 -c "print(sum(range(10**6)))"
/usr/bin/time -v python3 -c "print(sum(range(10**6)))"
```

1. En Linux, mira las líneas «Major (requiring I/O) page faults» y «Minor (reclaiming a frame) page faults». En macOS, «page faults» y «page reclaims» son los mayores y los menores.
2. Compara la primera corrida con la segunda. En Windows, compara las dos cifras: la diferencia son los fallos que causó llenar la lista de dos millones de números.

**Qué observar:** que los fallos menores son miles y los mayores casi cero, sobre todo en la segunda corrida: el ejecutable y el intérprete ya están en la caché de archivos, así que solo hay que armar tablas. La primera vez, o con un programa que no se usó hace tiempo, los mayores son más. En Windows, cada página nueva que toca el programa cuenta un fallo, y llenar una lista de dos millones de enteros toca decenas de miles de páginas.

## La idea clave

La memoria física es una **caché de la memoria virtual**: las páginas viven en el disco y se traen a un marco **cuando se tocan**, con un **fallo de página** que el hardware lanza y el núcleo resuelve, y la instrucción que falló se **repite**. Cuando la memoria se llena, el **algoritmo de reemplazo** elige la víctima: el óptimo de Bélády es el piso imposible, FIFO ignora el uso y hasta puede empeorar con más marcos (la anomalía de Bélády), y **LRU aproximado con el reloj**, un bit de referencia y una manecilla, es lo que usan los sistemas reales. Si los conjuntos de trabajo no caben, llega la **hiperpaginación**. Y la misma maquinaria da **copy-on-write** (un `fork` barato) y `mmap` (archivos como arreglos).

## Pruébate

### Pruébate

- **Con 100 ns por acceso a memoria y 8 ms por fallo, ¿cuál es el tiempo efectivo si falla 1 de cada 1.000 accesos?**
  Respuesta: 100 × 0,999 + 8.000.000 × 0,001 = 8.099,9 ns, unos 8,1 µs: 81 veces más lento que sin fallos.
- **Con la cadena del curso y 3 marcos, ¿cuántos fallos dan FIFO, óptimo, LRU y reloj?**
  Respuesta: 15, 9, 12 y 14. Con 4 marcos: 10, 8, 8 y 9.
- **¿Por qué el óptimo no se puede implementar, y para qué sirve entonces?**
  Respuesta: Porque necesita conocer qué páginas se usarán en el futuro. Sirve de regla de comparación: ningún algoritmo puede dar menos fallos, así que mide qué tan cerca está cada uno.
- **Con FIFO y la cadena 1 2 3 4 1 2 5 1 2 3 4 5, ¿qué pasa al pasar de 3 a 4 marcos, y por qué LRU no lo sufre?**
  Respuesta: Los fallos suben de 9 a 10 (anomalía de Bélády). LRU es un algoritmo de pila: las páginas que guarda con k marcos siempre están entre las que guarda con k + 1.
- **En el reloj, ¿qué hace la manecilla cuando todos los bits valen 1?**
  Respuesta: Los baja uno por uno a 0 hasta dar la vuelta completa y volver al primero, que ahora vale 0 y es la víctima; carga allí la página nueva con bit 1 y avanza.
- **¿Por qué `fork` es barato en un proceso de varios gigabytes?**
  Respuesta: Porque con copy-on-write solo se copia la tabla de páginas: los marcos se comparten como solo lectura y cada marco se copia únicamente cuando alguien escribe en él.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la prelectura (*readahead*) y cómo reduce los fallos mayores en accesos secuenciales?
   Pista: busca «Linux readahead page cache sequential».
2. ¿Cómo decide el núcleo de Linux qué proceso matar con el *OOM killer*?
   Pista: busca «Linux oom_score oom_score_adj».
3. ¿Qué son los algoritmos 2Q, ARC (*Adaptive Replacement Cache*) y LRU-K (LRU con las últimas *K* referencias), y en qué se parecen al reloj?
   Pista: busca «ARC adaptive replacement cache IBM».
4. ¿Qué cambia en el reemplazo de páginas cuando el disco es de estado sólido y no uno giratorio?
   Pista: busca «swap on SSD wear write amplification».
5. ¿Para qué sirve `madvise` y cómo puede un programa darle pistas al núcleo sobre cómo usará su memoria (acceso secuencial, páginas que ya no necesita)?
   Pista: busca «madvise MADV_SEQUENTIAL MADV_DONTNEED».

## Para saber más

### Para saber más

- [Operating Systems: Three Easy Pieces, «Beyond Physical Memory: Mechanisms»](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-beyondphys.pdf) · fallos de página y área de intercambio, en inglés
- [Operating Systems: Three Easy Pieces, «Beyond Physical Memory: Policies»](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-beyondphys-policy.pdf) · óptimo, FIFO, LRU, aproximaciones con el reloj e hiperpaginación, en inglés
- [Wikipedia: «Bélády's anomaly»](https://en.wikipedia.org/wiki/B%C3%A9l%C3%A1dy%27s_anomaly) · la anomalía, con la cadena clásica y las referencias al artículo original de 1969, en inglés
- [Denning, «The working set model for program behavior» (1968)](https://denninginstitute.com/pjd/PUBS/WSModel_1968.pdf) · el origen del conjunto de trabajo, en inglés
- [Manual de Linux: mmap(2)](https://man7.org/linux/man-pages/man2/mmap.2.html) · la llamada al sistema que une archivos y memoria, en inglés

---

# Sistemas de archivos

*La memoria se borra al apagar; el disco no. Un sistema de archivos es la estructura de datos que convierte un dispositivo de bloques numerados en archivos con nombre, carpetas y permisos, y que tiene que sobrevivir a un corte de luz en cualquier instante. Este capítulo sigue un archivo desde su nombre hasta sus bloques, compara las maneras de repartirlos, mira el inodo de Unix por dentro y explica por qué «guardar» es más difícil de lo que parece.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-operativos/11-sistemas-de-archivos.html.

El material de Computación está en proceso de curado: puede tener errores.

## La abstracción: archivos, directorios, rutas y descriptores

Un disco, sea giratorio o de estado sólido, solo sabe leer y escribir **bloques**: trozos numerados de tamaño fijo, 4 KiB en el sistema de juguete. Nadie quiere recordar «mi informe está en los bloques 20 a 45». Los programadores quieren nombres, carpetas y la posibilidad de agregar al final de un archivo sin pensar en bloques. El **sistema de archivos** (*file system*) pone esa capa.

> **Imagínalo así.** Piensa en el archivo de una oficina: una pared de gavetas numeradas (los bloques del disco) y, en la recepción, un fichero con carpetas. Pides «el contrato de Ana, en la carpeta Clientes, dentro de Ventas», y la recepcionista recorre el fichero (Ventas, luego Clientes, luego Ana) hasta la ficha del contrato, que dice en qué gavetas está. El sistema de archivos es ese fichero, con una ficha por documento que dice dónde están sus gavetas.

Cuatro ideas forman la abstracción:

- Un **archivo** (*file*) es una secuencia de bytes con nombre y con **metadatos** (*metadata*): tamaño, dueño, permisos, fechas. El sistema no sabe si adentro hay texto, una foto o un programa: eso lo decide quien lo abre.
- Un **directorio** (*directory*) es un archivo especial cuyo contenido es una lista de pares «nombre → archivo». Como un directorio puede contener otros, forman un árbol.
- Una **ruta** (*path*) es un recorrido del árbol: `/home/ana/nota.txt` empieza en la raíz `/` y baja por `home` y `ana`. En Windows empieza en un volumen (`C:\Users\ana\nota.txt`).
- Un **descriptor de archivo** (*file descriptor*) es el número chico que `open` devuelve y que luego se usa en `read`, `write` y `close`. Resuelve la ruta una sola vez.

Entre el descriptor y el disco hay dos tablas del núcleo. Cada proceso tiene su **tabla de descriptores**, donde el descriptor 0 es la entrada estándar, el 1 la salida y el 2 los errores; y cada entrada apunta a la **tabla de archivos abiertos** del sistema, que guarda la **posición actual** (*offset*) y el modo de apertura, y a su vez apunta al **inodo** (*inode*), la ficha del archivo con sus metadatos y sus bloques. Por eso un `read` de 100 bytes seguido de otro lee los siguientes 100: el desplazamiento avanza solo. Y por eso, tras un `fork`, padre e hijo comparten esa posición: comparten la entrada de la tabla de archivos abiertos.

El sistema de juguete ya tiene `write` (1) y `read` (2) desde el [capítulo 2](https://aaramirez.github.io/sistemas-operativos/02-llamadas-al-sistema.html). En este capítulo llegan **`open` (17)** y **`close` (18)**: `open` recibe la ruta en `a0` y devuelve un descriptor en `a0`, o un valor negativo si el archivo no existe.

*Diagrama: **Abrir y leer `/home/ana/nota.txt` en el sistema de juguete.** El programa llama a `open` (17). El núcleo recorre la ruta: inodo de la raíz (2), directorio de `home` (inodo 3), directorio de `ana` (inodo 4) y encuentra el inodo 5; crea una entrada en la tabla de archivos abiertos con desplazamiento 0 y devuelve el descriptor 3. Con `read(3, buf, 100)`, el núcleo calcula que el byte 0 está en el bloque lógico 0, que es el bloque físico 8; la caché no lo tiene, lo pide al disco, copia 100 bytes al programa y avanza el desplazamiento a 100.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/11-sistemas-de-archivos.html#11-diagrama-1))

## Asignación contigua, enlazada (FAT) e indexada (inodos)

La decisión central de un sistema de archivos es **cómo recordar qué bloques tiene cada archivo**. Hay tres respuestas clásicas, y cada una cambia cuánto cuesta leer, crecer y no desperdiciar espacio.

> **Imagínalo así.** Reservas mesas en un restaurante para un grupo. Puedes pedir **mesas juntas** (rápido de atender, pero solo si hay un tramo libre); puedes recibir una mesa aquí y otra allá, con una nota en cada una que dice «sigue en la mesa 9» (aprovechas todo, pero para llegar a la cuarta tienes que pasar por las tres anteriores); o puedes llevar una **ficha con la lista completa de mesas** y ir directo a cualquiera.

**Asignación contigua** (*contiguous allocation*). El archivo ocupa bloques consecutivos, y el directorio solo guarda el primero y la longitud. Leerlo es rápido (un disco giratorio no mueve la cabeza) y el acceso directo al bloque *k* es una suma. El problema es el mismo de la memoria con base y límite: **fragmentación externa**. Al crear y borrar archivos quedan huecos que no sirven para el siguiente archivo grande, y crecer exige mover todo. Hoy sobrevive en discos ópticos y en sistemas de solo lectura.

**Asignación enlazada** (*linked allocation*). Cada bloque guarda dentro de sí el número del siguiente. No hay fragmentación externa, pero llegar al bloque *k* obliga a leer los *k* anteriores, y un bloque dañado rompe la cadena. **FAT** (*File Allocation Table*, tabla de asignación de archivos), de Microsoft en 1977, mejoró eso sacando todos los enlaces del archivo a **una tabla**, al principio del disco, que se guarda en memoria: seguir la cadena es mirar un arreglo, no leer el disco. FAT sigue en tarjetas de memoria, cámaras y memorias USB (en su variante FAT32 (*FAT* de 32 bits), que no admite archivos de 4 GiB o más).

**Asignación indexada** (*indexed allocation*). Cada archivo tiene una lista de sus bloques en una estructura propia, el inodo. Leer el bloque *k* es mirar la posición *k* de la lista, sin recorrer nada, y los bloques pueden estar en cualquier parte. El costo es el espacio de la lista y qué hacer con archivos tan grandes que la lista no cabe en el inodo, y eso lo resuelven los punteros indirectos, en la siguiente sección. Es la que usan ext4 (el de Linux), NTFS (*New Technology File System*, el de Windows), APFS (*Apple File System*, el de macOS) y casi todos.

*Diagrama: **Tres formas de guardar un archivo de 4 bloques.** Contigua: el directorio guarda inicio 5 y longitud 4; los bloques son 5, 6, 7 y 8. Enlazada: el directorio guarda el primer bloque (3) y cada bloque dice cuál sigue: 3, 9, 2 y 12. Indexada: el inodo guarda la lista [3, 9, 2, 12]. Debajo de cada panel, el costo de leer el bloque *k*, de crecer y de dejar huecos.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/11-sistemas-de-archivos.html#11-diagrama-2))

> **Laboratorio interactivo: Un disco de 64 bloques: crea, crece y borra archivos con asignación contigua, enlazada e indexada, y mira la fragmentación**
>
> Pulsa «Escenario del capítulo»: crea A, B, C, D y E, borra B y D, y pide un archivo F de 16 bloques. Mira qué pasa en cada disco: en el contiguo hay 28 bloques libres, pero el mayor hueco es de 14, y F no cabe. Luego prueba tus propias operaciones: haz crecer un archivo contiguo que tiene otro pegado detrás y cuenta cuántos bloques tuvo que mover; selecciona un archivo de la enlazada y mira cuántas lecturas cuesta llegar a su último bloque.
>
> Disco de 64 bloques de 4 KiB: el 0 es el superbloque, el 1 el mapa de bits y el 2 y el 3 los inodos (en naranja); quedan 60 bloques de datos (4 a 63). La asignación elige siempre el primer hueco libre. En la indexada, los 4 primeros bloques van en el inodo y desde el quinto hace falta un bloque indirecto (borde grueso).
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/11-sistemas-de-archivos.html#11-lab-1

## El inodo de Unix: bloques directos e indirectos, enlaces duros y simbólicos

El **inodo** (*inode*, de *index node*, nodo de índice) es, como se vio, la ficha de un archivo en Unix: guarda todo menos el nombre. Tiene el tipo (archivo, directorio, enlace simbólico), el dueño y los permisos, el tamaño, las fechas, el **contador de enlaces** y la lista de bloques. El nombre no está en el inodo sino en el **directorio**, que es una lista de pares nombre → número de inodo. Cada inodo tiene un número, y el sistema de archivos lo encuentra por su posición en una tabla de inodos al principio del disco.

Como la mayoría de los archivos son chicos y unos pocos son enormes, la lista de bloques tiene forma de árbol:

- Los primeros punteros son **directos**: apuntan a un bloque de datos. En el inodo clásico de ext2 y ext4 hay **12**, que dan **48 KiB** con bloques de 4 KiB.
- Un puntero **indirecto** apunta a un bloque que, a su vez, es una lista de punteros. Con punteros de 4 bytes caben 1.024 por bloque de 4 KiB: **4 MiB** más.
- Un **doble indirecto** apunta a un bloque de 1.024 indirectos: **4 GiB**. Y un **triple indirecto** llega a **4 TiB**.

El del sistema de juguete es una versión corta: **4 punteros directos (16 KiB) y 1 indirecto** (1.024 punteros, 4 MiB). Un archivo de 100 KiB, como `informe.pdf`, usa 25 bloques: 4 directos más 21 por el indirecto. Para leer el byte 70.000 hace falta el bloque lógico 17 (70.000 ÷ 4.096), que es el puntero 13 del bloque indirecto: una lectura más que para un archivo chico. La ventaja del árbol es que casi todos los archivos se resuelven con el inodo y los grandes pagan una lectura extra por cada piso.

*Diagrama: **El inodo del juguete y el inodo real.** A la izquierda, el del juguete: tipo, tamaño y enlaces, 4 punteros directos (16 KiB) y 1 indirecto que apunta a un bloque con 1.024 punteros (4 MiB). A la derecha, el de ext2 y el ext4 clásico: 12 directos (48 KiB), 1 indirecto (4 MiB), 1 doble indirecto (4 GiB) y 1 triple indirecto (4 TiB). Cada piso multiplica por 1.024 el alcance.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/11-sistemas-de-archivos.html#11-diagrama-3))

> **Laboratorio interactivo: Recorre un inodo: abre una ruta y sigue los bloques hasta el byte que buscas**
>
> Elige un archivo del sistema de juguete y una posición, y mira el recorrido paso a paso: los tres directorios de la ruta, el inodo, y si el byte cae en un puntero directo o hace falta el indirecto. Con el informe y la posición 70.000 mira el puntero 13 del indirecto. Cambia al inodo real y busca el byte 200 MiB: cae en el doble indirecto, con tres lecturas de bloque además del inodo.
>
> Sistema de juguete: raíz = inodo 2 (su directorio en el bloque 4), /home = inodo 3 (bloque 5), /home/ana = inodo 4 (bloque 6); los inodos 2 a 7 están en el bloque 2. nota.txt (inodo 5) usa los bloques 8, 9 y 10; foto.jpg (inodo 7) tiene directos 12 a 15, indirecto 16 y dato 17; informe.pdf (inodo 6) tiene directos 20 a 23, indirecto 24 y punteros a 25 a 45. Se cuentan lecturas de bloque sin ninguna caché.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/11-sistemas-de-archivos.html#11-lab-3

Como el nombre vive en el directorio y no en el inodo, un mismo inodo puede tener **varios nombres**. Un **enlace duro** (*hard link*) es una segunda entrada de directorio que apunta al mismo inodo: el inodo guarda un contador de enlaces, y el archivo se borra de verdad cuando llega a 0 y nadie lo tiene abierto. Solo vale dentro del mismo sistema de archivos. Un **enlace simbólico** (*symbolic link*) es otro archivo, con su propio inodo, cuyo contenido es una **ruta de texto**; al abrirlo el núcleo lee la ruta y la resuelve otra vez desde cero. Puede cruzar sistemas de archivos y puede quedar **roto** si el destino desaparece.

*Diagrama: **Enlaces duros y simbólicos.** El directorio `/home/ana` tiene tres entradas: `nota.txt` y `copia` apuntan las dos al inodo 5, que tiene contador de enlaces 2 y una sola copia de los datos; `atajo` apunta al inodo 9, de tipo enlace simbólico, cuyo contenido es la ruta `/home/ana/nota.txt`. Borrar `nota.txt` baja el contador del inodo 5 a 1 y los datos siguen; si se borrara el archivo del todo, `atajo` quedaría roto.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/11-sistemas-de-archivos.html#11-diagrama-4))

### Práctica (en la terminal): Mira el inodo y los enlaces de un archivo

Vas a crear y borrar archivos de prueba en una carpeta temporal, hacerle un enlace duro y comparar sus identificadores. Los archivos pesan unos bytes y la carpeta se borra al final; no tocan nada más de tu equipo. En Windows, el enlace simbólico exige permisos de administrador, y por eso aquí solo se usa el duro.

```
# Windows (PowerShell)
$d = Join-Path $env:TEMP 'prueba-inodos'
New-Item -ItemType Directory -Force $d | Out-Null
Set-Location $d
'hola' | Set-Content a.txt
New-Item -ItemType HardLink -Name b.txt -Target a.txt | Out-Null
fsutil file queryfileid a.txt
fsutil file queryfileid b.txt
fsutil hardlink list a.txt
Set-Location $env:TEMP
Remove-Item -Recurse -Force $d

# macOS y Linux
d=$(mktemp -d)
cd "$d"
echo hola > a.txt
ln a.txt b.txt
ln -s a.txt c.txt
ls -li
stat a.txt
cd /
rm -r "$d"
```

1. En Linux y macOS, mira la primera columna de `ls -li`: es el número de inodo. La segunda columna después de los permisos es el contador de enlaces.
2. Compara a.txt, b.txt y c.txt. En Windows, compara los dos identificadores de `fsutil file queryfileid`.

**Qué observar:** que `a.txt` y `b.txt` tienen **el mismo número de inodo** y un contador de enlaces de 2 (en Windows, el mismo identificador de archivo y una lista con dos rutas), mientras `c.txt`, el simbólico, tiene otro inodo, un tamaño de pocos bytes (el largo de la ruta que guarda) y una flecha `c.txt -> a.txt` en `ls`. Un cambio hecho por un nombre se ve por el otro.

## Espacio libre: mapas de bits y extensiones

Para crear un archivo hay que saber qué bloques están libres. La estructura más usada es el **mapa de bits** (*bitmap*): un bit por bloque, 0 si está libre y 1 si está ocupado. En el sistema de juguete, 64 bloques son **8 bytes**, y todo el mapa cabe en el bloque 1. Encontrar un hueco es buscar ceros, y encontrar varios bloques juntos es buscar una racha. En ext4 un bloque de mapa de 4 KiB lleva 32.768 bits y cubre **128 MiB** de datos, y el disco se parte en esos «grupos de bloques» para que el mapa, los inodos y los datos de un archivo queden cerca.

Una alternativa es una **lista de huecos**, y las **extensiones** (*extents*) llevan esa idea a los archivos mismos: en lugar de una lista de bloques, el inodo guarda pares «bloque de inicio + longitud». Un archivo de 1 GiB guardado de corrido es **una** extensión en lugar de 262.144 punteros. ext4, NTFS, APFS y Btrfs (*B-tree file system*, un sistema de archivos moderno de Linux que se ve al final del capítulo) la usan, y es la razón por la que hoy los archivos grandes ya no necesitan los pisos del árbol indirecto: en ext4, el inodo guarda hasta cuatro extensiones directamente.

## Consistencia ante un apagón: `fsck`, *journaling* y *copy-on-write*

Agregar un bloque al final de un archivo parece una operación, pero son **tres escrituras**: el bloque de datos, el mapa de bits (que lo marca ocupado) y el inodo (que lo apunta y sube el tamaño). El disco garantiza que cada bloque se escriba entero o no se escriba, pero no que las tres escrituras ocurran juntas. Si se va la luz entre ellas, el disco queda **inconsistente**.

> **Imagínalo así.** Es como mudarte anotando en una libreta. Si te interrumpen cuando ya sacaste el sofá del apartamento viejo pero todavía no lo anotaste en la lista del nuevo, nadie sabe dónde está. La solución de los sistemas de archivos es apuntar primero en la libreta «voy a hacer esto» y cerrarla con una firma; si algo falla, al volver se mira la libreta y se termina o se descarta lo que quedó a medias.

El resultado depende de cuál escritura alcanzó a hacerse: si solo se marcó el mapa, hay una **fuga** de espacio; si solo se escribió el inodo, apunta a un bloque que el mapa da por libre y que contiene basura, y podría dárselo a otro archivo. Ningún orden de las tres escrituras evita todos los casos: siempre hay un momento malo.

> **Laboratorio interactivo: Apagón en medio de una escritura, con y sin *journaling*: qué encuentra el sistema al volver**
>
> Elige un orden para las tres escrituras (datos, mapa, inodo) y mueve el momento del corte. Sin diario, mira qué corte deja el disco inconsistente y cuáles no; cambia el orden y cuenta los cortes malos: nunca son cero. Pasa a «Con diario» y repite: los nueve momentos posibles dejan un disco consistente.
>
> La operación es «agregar un bloque al final de un archivo»: hay que escribir tres cosas, el bloque de datos, el mapa de bits (que lo marca ocupado) y el inodo (que lo apunta y sube el tamaño). El disco solo garantiza que cada escritura de bloque sea completa o no ocurra; el orden y el corte los eliges tú. El modo «Con diario» modela un diario completo (en ext4, `data=journal`): registra también el bloque de datos. Con un diario solo de metadatos, el disco quedaría consistente, pero el dato podría ser basura.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/11-sistemas-de-archivos.html#11-lab-2

Hay tres respuestas, cada vez mejores y más caras:

1. **Revisar todo al volver (`fsck`, *file system check*, revisión del sistema de archivos).** Recorre todo el disco al arrancar tras un apagado sucio, compara inodos, directorios y mapas, y repara las contradicciones. Funciona, pero en un disco grande tarda minutos u horas.
2. **Registro por adelantado o *journaling*.** Antes de tocar nada, el sistema escribe en una zona reservada, el **diario** (*journal*), qué va a hacer: marca de inicio, los bloques nuevos y, al final, una **marca de confirmación**. Después copia los bloques a su sitio. Si se va la luz **antes** de la confirmación, al arrancar se descarta el diario y todo queda como estaba; si se va **después**, se repite desde el diario. La operación es **todo o nada**, y recuperar toma segundos. Lo usan ext3 y ext4 (por omisión solo para los metadatos) y NTFS. Aquí se modela el diario completo, que registra también los datos (en ext4, el modo `data=journal`); con un diario solo de metadatos, el disco queda consistente pero el bloque de datos puede quedar con basura.
3. ***Copy-on-write* en el disco.** Nunca se sobrescribe un bloque: los cambios se escriben en bloques nuevos, y al final **un solo puntero** (la raíz del árbol) se cambia a la versión nueva, de forma atómica. Por eso no necesitan diario ni `fsck` tras un corte (APFS aplica *copy-on-write* a sus metadatos), aunque sí tienen herramientas de revisión (`zfs scrub`, `btrfs check`, `fsck_apfs`). Además hay gratis **instantáneas** (*snapshots*) de versiones viejas. Es el diseño de ZFS (*Zettabyte File System*), Btrfs y APFS.

*Diagrama: **Escribir un bloque con diario completo.** Primero, el sistema de archivos escribe en el diario la marca de inicio y los tres bloques (datos, mapa, inodo): cuatro bloques del diario. Después escribe la marca de confirmación, el quinto: desde ahí la operación es duradera. Recién entonces copia los tres bloques a su sitio y libera el diario. Un corte antes de la confirmación se descarta; uno después se repite. El costo es escribir cada bloque dos veces. Con un diario solo de metadatos, el bloque de datos no pasaría por el diario y podría quedar corrupto.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/11-sistemas-de-archivos.html#11-diagrama-5))

## Un recorrido por ext4, NTFS, APFS, ZFS y Btrfs

- **ext4** (2008): el sistema de archivos de Linux por excelencia. Heredó los inodos de ext2 y el diario de ext3, y agregó extensiones, grupos de bloques y archivos de hasta 16 TiB.
- **NTFS** (1993, con Windows NT (*New Technology*), el nombre de esa generación de Windows): el de Windows. Todo, incluso los metadatos, es un archivo dentro de una tabla maestra (la MFT, *Master File Table*), tiene diario de metadatos, permisos por usuario y compresión.
- **APFS** (2017): el de macOS e iOS. Con *copy-on-write* en sus metadatos, instantáneas, clones instantáneos de archivos y cifrado integrado.
- **ZFS** (Sun, 2005): fusiona el sistema de archivos y la gestión de discos, con *copy-on-write* y **sumas de verificación** (*checksums*) de cada bloque: detecta (y, con redundancia, repara) la corrupción silenciosa.
- **Btrfs** (Linux, incorporado en 2009): *copy-on-write* con instantáneas, sumas de verificación y varios discos, dentro del núcleo de Linux.

La lección de estos cinco es que ya nadie elige entre indexada y enlazada: todos usan inodos o registros equivalentes, con extensiones, y compiten en **cómo sobreviven a un corte** y en las funciones que dan **instantáneas, sumas de verificación y compresión**.

### Práctica (en la terminal): Mira los sistemas de archivos montados

Vas a listar qué volúmenes tiene tu equipo y qué sistema de archivos usa cada uno. Son comandos de solo lectura.

```
# Windows (PowerShell)
Get-Volume | Select-Object DriveLetter, FileSystemType, Size

# macOS
mount

# Linux
df -aT
```

1. Cuenta cuántos volúmenes aparecen y qué tipo tiene cada uno.
2. En Linux y macOS, fíjate también en los que no tienen un disco detrás (`proc`, `sysfs`, `tmpfs`, `devfs`). En Linux, `df -aT` los incluye (sin `-a`, `df` oculta `proc` y `sysfs`); `findmnt` también los lista.

**Qué observar:** que el volumen principal usa NTFS (Windows), APFS (macOS) o ext4 u otro (Linux), y que hay entradas que **no están en ningún disco**: con `df -aT`, `/proc` y `/sys` aparecen en Linux como archivos falsos que el núcleo inventa al leerlos. En Windows, un volumen de recuperación de unos cientos de megabytes también aparece sin letra. Todos se abren con las mismas llamadas, y eso es el sistema de archivos virtual.

## La caché de páginas, `fsync` y por qué escribir no es guardar

Leer de disco cuesta milisegundos (o decenas de microsegundos en una unidad de estado sólido, SSD, *solid-state drive*); la memoria cuesta decenas de nanosegundos. Por eso el núcleo guarda en memoria, en la **caché de páginas** (*page cache*), todo bloque que lee y casi todo lo que escribe. Un archivo que acabas de leer se vuelve a leer sin tocar el disco. Es la misma maquinaria de páginas del [capítulo 10](https://aaramirez.github.io/sistemas-operativos/10-paginacion-bajo-demanda.html): cada página de la caché es un marco, y cuando hace falta memoria se descartan las más viejas.

El efecto con `write` es sorprendente. Cuando un programa llama a `write`, el núcleo **copia los datos a una página de la caché**, la marca sucia y **regresa de inmediato**. El disco todavía no sabe nada. Un hilo del núcleo escribe las páginas sucias **más tarde**: pasados unos segundos (en Linux, por omisión, unos 5 a 30 s según el caso). Si se va la luz en el medio, los datos se pierden, aunque `write` haya dicho que todo salió bien.

*Diagrama: **Escribir no es guardar.** El programa llama a `write` con 100 bytes: el núcleo los copia a una página de la caché, la marca sucia y regresa de inmediato. Hay un tramo en el que un corte de luz pierde todo. Pasados unos segundos, el hilo de escritura del núcleo envía la página al disco y el disco confirma. Si el programa hubiera llamado a `fsync`, esperaría hasta esa confirmación antes de seguir.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/11-sistemas-de-archivos.html#11-diagrama-6))

Para pedir que algo sea duradero, existe **`fsync(fd)`**: no regresa hasta que los datos del archivo y su inodo están en el disco, y el núcleo le pide también al propio disco que vacíe su caché de escritura. Es lento, y por eso un programa no lo llama en cada `write`. Las bases de datos lo llaman al confirmar cada transacción, con su propio diario, y por esa razón un SSD con buen rendimiento de `fsync` importa tanto para ellas. Guardar un archivo de manera segura exige, además, cuidado: lo habitual es escribir un archivo nuevo, hacerle `fsync`, renombrarlo sobre el viejo (el renombrado es atómico) y hacer `fsync` del directorio.

> **Un caso real.** En 2018, el equipo de PostgreSQL descubrió algo inquietante: si un `fsync` fallaba por un error del disco, Linux podía marcar las páginas sucias como limpias, y un segundo `fsync` devolvía **éxito** sin que los datos estuvieran en el disco. La base de datos creía que sus transacciones eran duraderas y no lo eran. El episodio llevó a cambiar cómo la base de datos reacciona ante un `fsync` fallido y cómo Linux informa del error. Muestra lo fina que es la frontera entre «el sistema operativo dijo que sí» y «el dato está a salvo».

## El sistema de archivos virtual (VFS) y el sistema de juguete gana su disco

Un mismo equipo tiene discos con ext4, memorias USB con FAT, carpetas de red con NFS (*Network File System*) y hasta «archivos» que no existen (los de `/proc`). Los programas usan siempre las mismas llamadas. El truco es una capa del núcleo, el **sistema de archivos virtual** (*virtual file system*, VFS), que define una **interfaz común** (inodos, directorios, archivos abiertos) y delega en cada sistema de archivos concreto las operaciones de verdad. **Montar** (*mount*) un volumen es enchufar uno en un directorio del árbol: en Unix hay un solo árbol con todos los volúmenes colgados; en Windows, cada volumen tiene su letra.

*Diagrama: **El VFS, capa por capa.** De arriba abajo: los programas (`open`, `read`, `write`), las llamadas al sistema (17 `open`, 2 `read`, 1 `write`, 18 `close`), el VFS con la interfaz común, los sistemas de archivos concretos (ext4, FAT, NTFS, NFS y `procfs`, que no usa disco), la caché de bloques y de páginas, y el controlador del dispositivo, que es el tema del [capítulo 12](https://aaramirez.github.io/sistemas-operativos/12-entrada-y-salida.html).* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/11-sistemas-de-archivos.html#11-diagrama-7))

El sistema de juguete gana su **disco**: **64 bloques de 4 KiB** (256 KiB en total). El bloque 0 es el **superbloque** (*superblock*; tamaño, cuántos inodos y bloques hay), el 1 es el **mapa de bits** (64 bits, 8 bytes), el 2 y el 3 son la **tabla de inodos** y del 4 al 63 están los **60 bloques de datos**. Un inodo ocupa 256 bytes, así que caben 16 por bloque y hay 32 en total; la raíz es el inodo 2, como en ext. Una entrada de directorio ocupa 32 bytes (28 de nombre y 4 del número de inodo), de modo que un bloque guarda 128. Si se activa el diario, aparta 5 bloques (del 4 al 8: la marca de inicio, los tres bloques de la operación y la marca de confirmación) y quedan 55 de datos.

Con esto, `lista` ya es un archivo, `/bin/lista`, y el `exec` del capítulo 3 lo lee del disco. Y gracias a la paginación bajo demanda, no hace falta leerlo entero: la primera instrucción produce un fallo de página mayor que trae el bloque 0 del archivo, por un `mmap` de archivo. El programa de la lista, de una sola página, cuesta **una lectura de datos del disco** en toda su vida, además de las de la ruta y el inodo, que la caché evita después.

## La idea clave

Un sistema de archivos es una **estructura de datos en disco** que debe sobrevivir a un corte de luz en cualquier instante. El **inodo** guarda todo del archivo menos el nombre (que vive en el directorio) y la lista de sus bloques en forma de árbol: **directos** para los chicos, **indirectos** para los grandes. La asignación **indexada** ganó a la contigua (fragmentación externa) y a la enlazada (acceso lento). Como una operación son varias escrituras, un apagón puede dejar el disco contradictorio, y la defensa es el **diario** (todo o nada) o el **copy-on-write** (un solo puntero que cambia de golpe). Y por la **caché de páginas**, que `write` regrese no significa que el dato esté a salvo: solo `fsync` lo garantiza.

## Pruébate

### Pruébate

- **¿Cuántos bloques ocupa `informe.pdf` (100 KiB) en el inodo de juguete, y cuáles por el indirecto?**
  Respuesta: 25 bloques de 4 KiB: 4 por los punteros directos y 21 por el bloque indirecto, que además ocupa 1 bloque propio para sus punteros.
- **¿Qué lee el sistema para llegar al byte 70.000 de ese archivo?**
  Respuesta: Es el bloque lógico 17 (70.000 ÷ 4.096), que no está entre los 4 directos: lee el bloque indirecto y toma su puntero 13. Antes tuvo que recorrer la ruta, con tres directorios y sus inodos.
- **¿Cuánto abarcan los punteros de un inodo ext2 con bloques de 4 KiB y punteros de 4 B?**
  Respuesta: 12 directos: 48 KiB; 1 indirecto: 4 MiB; 1 doble: 4 GiB; 1 triple: 4 TiB.
- **¿Por qué un enlace duro comparte inodo y uno simbólico no, y qué pasa al borrar el original?**
  Respuesta: El duro es otra entrada de directorio al mismo inodo y suma al contador de enlaces; borrar un nombre solo baja el contador. El simbólico es otro archivo con su propio inodo que guarda una ruta de texto, y queda roto si el destino desaparece.
- **Si se va la luz después de escribir solo el mapa de bits, ¿en qué estado queda el disco y cómo lo evita el diario?**
  Respuesta: Queda con un bloque marcado ocupado que ningún inodo usa (una fuga). Con diario, la operación entera se registra primero y se confirma al final: sin confirmación, al volver se descarta y nada queda a medias.
- **¿Por qué `write` puede decir que todo salió bien y aun así perderse el dato?**
  Respuesta: Porque solo copió los datos a la caché de páginas, marcó la página como sucia y regresó. El disco recibe los datos segundos después; para que sea duradero, el programa tiene que llamar a `fsync`.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la amplificación de escritura y cómo afecta al diario y al *copy-on-write* en un SSD?
   Pista: busca «write amplification journaling copy-on-write SSD».
2. ¿Cómo hacen ZFS y Btrfs las instantáneas casi sin costo?
   Pista: busca «ZFS snapshot copy-on-write block pointer tree».
3. ¿Qué es el modo `data=ordered` de ext4 y qué diferencia hay con `data=journal` y `data=writeback`?
   Pista: busca «ext4 data=ordered journal writeback modes».
4. ¿Por qué el renombrado atómico solo vale dentro de un mismo sistema de archivos y qué alternativa ofrece `O_TMPFILE` para crear archivos temporales?
   Pista: busca «rename cross-device O_TMPFILE linkat».
5. ¿Qué es el `TRIM` y por qué un sistema de archivos tiene que avisarle al SSD qué bloques liberó?
   Pista: busca «ssd trim file system discard».

## Para saber más

### Para saber más

- [Operating Systems: Three Easy Pieces, «File System Implementation»](https://pages.cs.wisc.edu/~remzi/OSTEP/file-implementation.pdf) · inodos, mapas de bits, punteros directos e indirectos, en inglés
- [Operating Systems: Three Easy Pieces, «Crash Consistency: FSCK and Journaling»](https://pages.cs.wisc.edu/~remzi/OSTEP/file-journaling.pdf) · el problema de las tres escrituras y las soluciones, en inglés
- [Operating Systems: Three Easy Pieces, «Log-structured File Systems»](https://pages.cs.wisc.edu/~remzi/OSTEP/file-lfs.pdf) · el origen de las ideas de escribir sin sobrescribir, en inglés
- [Documentación del núcleo Linux: estructura de ext4](https://docs.kernel.org/filesystems/ext4/index.html) · el diseño del sistema de archivos de Linux en detalle, en inglés
- [Linux Weekly News: «PostgreSQL's fsync() surprise»](https://lwn.net/Articles/752063/) · el caso real de fsync que se cuenta en el capítulo, en inglés
- [Manual de Linux: fsync(2)](https://man7.org/linux/man-pages/man2/fsync.2.html) · qué garantiza exactamente cada llamada, en inglés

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

---

# Virtualización y contenedores por dentro

*Cuando alquilas un servidor en la nube casi nunca recibes una máquina física: recibes una máquina virtual o un contenedor. Los dos te dan «tu propia máquina», pero por caminos opuestos. Una máquina virtual engaña a un sistema operativo entero haciéndole creer que tiene el hardware para él solo. Un contenedor no engaña a nadie: es un proceso común al que el núcleo le recorta lo que puede ver y lo que puede gastar. Este capítulo abre los dos por dentro.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-operativos/13-virtualizacion-y-contenedores.html.

El material de Computación está en proceso de curado: puede tener errores.

## Virtualizar es engañar a un sistema operativo entero

Un sistema operativo supone que es el dueño del computador: ejecuta instrucciones privilegiadas, maneja la tabla de páginas, atiende las interrupciones y escribe en los registros de los dispositivos. ¿Qué pasa si quieres correr **dos** sistemas operativos en la misma máquina? Los dos creerían ser el dueño y se pisarían. La **virtualización** (*virtualization*) resuelve esto con un programa privilegiado, el **hipervisor** (*hypervisor* o *virtual machine monitor*, VMM), que reparte el hardware y presenta a cada sistema una **máquina virtual** (*virtual machine*, VM): un hardware simulado, completo y privado.

> **Imagínalo así.** Un edificio de departamentos de lujo. Cada inquilino vive como si el edificio fuera suyo: tiene su cocina, su baño, su llave y su propia instalación. Detrás, un administrador reparte el agua y la electricidad, reserva los pisos y evita que un inquilino entre al departamento de otro. Cada inquilino puede incluso reformar su departamento a su gusto (poner su propio sistema operativo). Un contenedor, en cambio, es más parecido a un cuarto en una casa compartida: la cocina y el baño son los mismos para todos, pero cada uno tiene su llave, su cajón y un cartel que dice cuánta luz puede gastar.

La idea es antigua: IBM la usó en los años sesenta con el sistema CP/CMS, en mainframes, para que cada usuario tuviera «su propia máquina». Volvió con fuerza a finales de los noventa y hoy sostiene la nube pública.

*Diagrama: **Una máquina virtual virtualiza el hardware; un contenedor, la vista del núcleo.** A la izquierda, sobre el hardware hay un hipervisor y, encima, dos máquinas virtuales con su propio núcleo invitado cada una. A la derecha, sobre el hardware hay un solo núcleo, el del anfitrión, que sostiene dos contenedores con sus bibliotecas y sus procesos. Por eso un contenedor arranca en milisegundos, y por eso una vulnerabilidad del núcleo afecta a todos.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/13-virtualizacion-y-contenedores.html#13-diagrama-1))

## Los requisitos de Popek y Goldberg y por qué los procesadores de Intel y AMD no los cumplían

En 1974, Gerald Popek y Robert Goldberg publicaron las condiciones formales para que una arquitectura se pueda virtualizar. Un VMM debe cumplir tres propiedades:

1. **Equivalencia** (fidelidad): un programa, dentro de la VM, se comporta igual que en la máquina real, salvo por el tiempo y por los recursos disponibles.
2. **Control de recursos** (seguridad): el VMM tiene siempre el control del hardware; el invitado no puede apropiarse de él.
3. **Eficiencia**: la mayoría de las instrucciones del invitado corren directamente en el procesador, sin intervención del VMM.

Su teorema: se puede construir un VMM con la técnica de **atrapar y emular** (*trap-and-emulate*) si las **instrucciones sensibles** (*sensitive*: las que leen o cambian el estado de la máquina, como el modo o la tabla de páginas) son un subconjunto de las **instrucciones privilegiadas** (las que provocan una trampa cuando se ejecutan en modo usuario). El truco funciona así: el sistema invitado corre en modo usuario real, aunque él crea estar en modo supervisor. Cada vez que intenta una instrucción sensible, el procesador hace una trampa, el hipervisor la **emula** con el estado virtual y devuelve el control. Es el mismo mecanismo de trampas del capítulo 2, usado al revés: ahora el «núcleo» es el hipervisor y el «programa de usuario» es un sistema operativo.

La familia de procesadores **x86** (el nombre viene de la terminación de sus primeros modelos: 8086, 80286, 80386; es la de casi todos los PC y servidores), en su versión original, la de los 386 a los Pentium 4, **no cumplía** la condición. Robin e Irvine contaron en 2000 diecisiete instrucciones sensibles que no eran privilegiadas, es decir, que en modo usuario **no hacían trampa**: se ejecutaban sin avisar y daban un resultado distinto. El ejemplo clásico es `POPF`, que carga las banderas desde la pila: en modo supervisor puede cambiar la bandera de interrupciones, y en modo usuario simplemente **ignora** ese cambio, sin error. El invitado cree haber desactivado las interrupciones y el hipervisor ni se entera. RISC-V, en cambio, se diseñó con la virtualización en mente: su extensión H añade un modo de hipervisor y hace que todas las instrucciones sensibles hagan trampa.

## Traducción binaria, paravirtualización y el soporte del hardware

Con un x86 que no se dejaba atrapar, hubo tres salidas:

- **Traducción binaria** (*binary translation*): VMware la usó desde 1999. El hipervisor lee el código del núcleo invitado antes de ejecutarlo y reescribe al vuelo las instrucciones problemáticas, cambiándolas por llamadas a su propio código. El código de usuario corre sin traducir. Funciona sin tocar el sistema invitado, pero es complicado.
- **Paravirtualización** (*paravirtualization*): Xen, en 2003, propuso modificar el sistema invitado para que **no use** las instrucciones problemáticas y llame, en su lugar, al hipervisor con **hypercalls**, el equivalente de las llamadas al sistema pero hacia el hipervisor. Es rápido, pero obliga a tener un invitado modificado; por eso no sirvió para Windows.
- **Soporte del hardware**: en 2005 y 2006 Intel (VT-x, *Virtualization Technology*) y AMD (AMD-V, *AMD Virtualization*) añadieron un modo nuevo. El procesador tiene ahora dos mundos: el **modo anfitrión** (*root mode*), donde corre el hipervisor, y el **modo invitado**, donde corre el sistema invitado **con todos sus privilegios, en su propio nivel supervisor**. Las instrucciones sensibles ya no necesitan trucos: cuando el invitado intenta algo que el hipervisor debe controlar, el hardware provoca una **salida de la máquina virtual** (*VM exit*), guarda el estado en una estructura en memoria y pasa el control al hipervisor. Cuando este termina, hace una **entrada** (*VM entry*) y el invitado continúa.

*Diagrama: **Una escritura desde una máquina virtual.** La aplicación del invitado llama a `write` y su núcleo la atiende sin que el hipervisor se entere. Cuando el núcleo invitado toca el registro de aviso de su disco virtual, el hardware provoca una salida de la VM. El hipervisor lee la orden, hace un `write` normal en el anfitrión, inyecta una interrupción virtual y reanuda al invitado. Solo esa parte cuesta una salida.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/13-virtualizacion-y-contenedores.html#13-diagrama-2))

Había un problema más: la **memoria**. Un invitado tiene su propia tabla de páginas, que traduce «dirección virtual del invitado» en «dirección física del invitado», y esa «física» tampoco es física: el hipervisor la traduce otra vez a la dirección física real. Al principio el hipervisor mantenía una **tabla de páginas sombra** por invitado, carísima de sincronizar. Las **tablas de páginas anidadas** (*nested page tables*; en Intel se llaman EPT, *extended page tables*, y en AMD, NPT, *nested page tables*) hacen las dos traducciones en hardware: la MMU (*memory management unit*) recorre primero la tabla del invitado y traduce cada paso con la del hipervisor. El recorrido es más largo (por eso la TLB (*translation lookaside buffer*, la caché de traducciones) importa más en máquinas virtuales), pero el invitado cambia su tabla sin salir.

Un detalle que explica por qué casi no se nota: los dispositivos. Emular un disco o una tarjeta de red real, registro por registro, provoca muchísimas salidas. La solución es la **paravirtualización de dispositivos**: el invitado lleva un controlador **virtio** (*virtual I/O*, entrada y salida virtual: un estándar de controladores para máquinas virtuales), que habla con el hipervisor mediante colas compartidas en memoria y avisa una sola vez por lote. Es la misma idea de anillos de las tarjetas NVMe y de `io_uring` del capítulo 12.

> **Laboratorio interactivo: Pila de capas: compara una máquina virtual y un contenedor y mira qué capa ve cada llamada al sistema**
>
> Elige un aislamiento (contenedor, máquina virtual o contenedor dentro de una microVM) y una operación del programa. Mira qué capas atraviesa la petición, cuántos núcleos la atienden y cuántas veces hay que salir hacia el hipervisor. Cambia de `getpid` a `write` y compara: ¿en qué caso el contenedor y la máquina virtual cuestan lo mismo?
>
> Con soporte de hardware (VT-x, AMD-V), una llamada al sistema normal no sale de la máquina virtual: la atiende el núcleo invitado. Solo salen (*VM exit*) las operaciones que tocan un dispositivo o una instrucción que el hipervisor debe controlar. Se cuentan los núcleos que atienden la petición y las salidas hacia el hipervisor; no se mide tiempo.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/13-virtualizacion-y-contenedores.html#13-lab-1

## Hipervisores tipo 1 y tipo 2: KVM, Hyper-V, Xen, VMware

La clasificación clásica separa dos tipos:

- **Tipo 1** (*bare-metal*, «sobre el metal»): el hipervisor es lo primero que arranca y corre directamente sobre el hardware. Ejemplos: **Xen**, **VMware ESXi**, **Hyper-V**. Es lo habitual en centros de datos.
- **Tipo 2** (*hosted*, «alojado»): el hipervisor es un programa más dentro de un sistema operativo común. Ejemplos: **VirtualBox**, **VMware Workstation** y **Parallels**. Es lo habitual en un portátil.

La frontera es borrosa. **KVM** (*Kernel-based Virtual Machine*) es un módulo del núcleo de Linux, incluido desde 2007, que convierte a Linux en un hipervisor: cada máquina virtual es un proceso de Linux (normalmente de QEMU, *Quick Emulator*, el programa que emula el resto de la máquina: disco, red y pantalla) y cada procesador virtual, un hilo de ese proceso, que el planificador de Linux reparte como cualquier otro. Se llama a KVM «tipo 1 y tipo 2 a la vez». **Hyper-V** tiene un detalle curioso: al activarlo, el propio Windows pasa a ser una máquina virtual privilegiada (la partición raíz) que corre **sobre** el hipervisor. Por eso `systeminfo` en un Windows con Hyper-V o WSL 2 (*Windows Subsystem for Linux*) activado dice «Se ha detectado un hipervisor».

Aprovechar a un hipervisor así tiene una consecuencia práctica: casi toda la nube pública, desde las instancias de las grandes plataformas hasta las funciones sin servidor, corre sobre KVM, Xen o Hyper-V.

## Contenedores: un proceso con namespaces, cgroups y un sistema de archivos por capas

Una máquina virtual cuesta: un núcleo completo por máquina, minutos o segundos para arrancar, cientos de MiB de memoria. Muchas veces no hace falta tanto, porque lo que se quiere es **aislar a unos programas de otros**, no correr sistemas distintos. Un **contenedor** (*container*) lo logra con tres piezas que ya existen en el núcleo:

1. Los **namespaces** (*espacios de nombres*) limitan **lo que el proceso ve**. Cada tipo recorta un recurso global y le da al proceso su propia copia: los números de proceso (PID, *process identifier*), las interfaces de red (NET), los montajes de archivos (MNT), los usuarios (USER), el nombre de la máquina (UTS, por *UNIX Time-sharing System*), la memoria compartida y las colas de mensajes (IPC, *inter-process communication*). Un contenedor es un proceso al que se le activaron varios.
2. Los **cgroups** (*control groups*) limitan **lo que el proceso puede gastar**: memoria, tiempo de CPU (*central processing unit*), ancho de banda de disco, número de procesos. Es el mecanismo con el que el núcleo evita que un contenedor deje sin recursos a los demás.
3. Un **sistema de archivos por capas** da a cada contenedor su raíz de archivos a partir de una **imagen**, que se comparte entre contenedores.

La historia es una acumulación: `chroot` (1979) cambiaba la raíz de un proceso; las *jails* de FreeBSD (2000) y las *zones* de Solaris (2004) hicieron aislamiento de verdad; Linux fue sumando *namespaces* desde 2002 (montajes) hasta 2013 (usuarios) y *cgroups* desde 2007; LXC (*Linux Containers*) los combinó en 2008; y **Docker** (2013) los empaquetó con imágenes y herramientas fáciles. Cómo se usa Docker y cómo se organiza una flota con Kubernetes está en [DevOps](https://aaramirez.github.io/devops/temario.html).

*Diagrama: **El namespace de PID.** El mismo proceso tiene dos números: el PID 4 en el anfitrión y el PID 1 dentro del contenedor, donde cree ser el primer proceso y no ve a ningún otro. Abajo, la tabla de los *namespaces* de Linux: PID, red, montajes, usuarios, nombre de máquina, IPC y cgroup.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/13-virtualizacion-y-contenedores.html#13-diagrama-3))

> **Laboratorio interactivo: Arma un contenedor a mano en el simulador: activa un namespace a la vez y mira qué deja de ver el proceso**
>
> Activa los namespaces de PID, red, montajes y usuarios uno por uno, y mira lo que ve el proceso `lista` en cada caso. Prueba `kill 2` (el comando de Linux, como ejemplo: no es una llamada del juguete) con y sin el *namespace* de PID, y mira por qué un «root» dentro del contenedor no lo es fuera cuando se activa el de usuarios.
>
> El proceso es `lista`, que corre dentro de un contenedor. Fuera, el anfitrión lo ve como el PID 4 (init es el 1 y consola el 2) con el uid 1000. Las direcciones son de documentación (192.0.2.0/24 y 198.51.100.0/24). En el juguete solo existe el namespace de PID; los otros tres se muestran como en Linux. Tampoco existe `kill` entre sus 20 llamadas: aquí es el comando de Linux, como ejemplo.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/13-virtualizacion-y-contenedores.html#13-lab-2

La **imagen** de un contenedor es un conjunto de capas de solo lectura, una encima de otra: una base mínima de distribución, las bibliotecas, la aplicación. Al arrancar el contenedor, el núcleo monta las capas con **OverlayFS** (incluido en Linux desde 2014) y agrega encima una **capa de escritura** propia. Si el proceso modifica un archivo de una capa inferior, el sistema lo copia primero a la capa de escritura (*copy-on-write*, la misma idea que hace barato a `fork` en el capítulo 10). Dos contenedores de la misma imagen comparten todas las capas de solo lectura: por eso arrancar el segundo casi no gasta disco.

*Diagrama: **El sistema de archivos por capas de un contenedor.** Las capas de la imagen son de solo lectura y las comparten los dos contenedores. Cada contenedor tiene encima su capa de escritura, y lo que el proceso ve es la vista unida de todas.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/13-virtualizacion-y-contenedores.html#13-diagrama-4))

Un *cgroup* de memoria es, en el fondo, un contador. El núcleo ya lleva la cuenta de cuántos marcos usa cada proceso para la paginación bajo demanda; el *cgroup* suma los de todos sus procesos, y en la versión 2 de la interfaz el archivo `memory.max` fija el techo. Cuando un fallo de página necesitaría un marco más allá del límite, el núcleo primero intenta **recuperar** páginas del propio grupo (mandarlas al área de intercambio, si el grupo lo permite, o descartar páginas de caché de archivos) y, si no puede, lanza el **OOM killer** (*out-of-memory killer*), que mata a un proceso del grupo con `SIGKILL` (*signal kill*, la señal 9, que termina al proceso sin dejarle atraparla ni ignorarla). El proceso termina por la señal 9; el shell y las herramientas de contenedores lo informan como el estado 137, que es 128 más la señal 9. Es el motivo por el que un contenedor aparece de pronto «muerto con 137».

> **Laboratorio interactivo: Un cgroup de memoria: baja el límite y mira cuándo el núcleo mata al proceso**
>
> Baja el límite del *cgroup* de 4 a 3 marcos y mira cómo el programa muere antes. Sube las páginas que toca el programa hasta que no quepa. Activa «Permitir intercambio (4 marcos)» y mira cómo el núcleo prefiere mandar páginas al *swap* antes de matar, y cuánto dura esa ventaja. Esa casilla no es el caso del sistema de juguete: muestra qué cambiaría si el *cgroup* tuviera `memory.swap.max` mayor que 0.
>
> Con paginación bajo demanda, el programa necesita 2 marcos de base (la página 0, con el texto y la lista, y la pila en la página 0xF) y toca una página nueva del montículo (desde 0x2000) en cada paso, así que su uso es 2 más las páginas tocadas. Un marco mide 4 KiB; el límite se cuenta en marcos. El contenedor del sistema de juguete no tiene intercambio propio (el *cgroup* cuenta memoria e intercambio juntos, como `memory.max` más `memory.swap.max` = 0), así que con la casilla apagada el núcleo mata al proceso al pasar el tope. La casilla solo sirve para comparar: con intercambio, el núcleo manda al *swap* la página más vieja en lugar de matar, hasta agotar los 4 marcos de intercambio. Un proceso muerto por SIGKILL (señal 9) se informa con el estado 137 (128 + 9).
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/13-virtualizacion-y-contenedores.html#13-lab-3

*Diagrama: **Pasarse del límite.** El proceso toca una página nueva y provoca un fallo de página. El núcleo intenta cargar un marco al *cgroup*, que ya está en su límite, no puede recuperar nada, porque el contenedor no tiene intercambio propio, y llama al OOM killer, que envía `SIGKILL` al proceso. El proceso termina por la señal 9, que quien lo lanzó informa como el estado 137 (128 + 9).* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/13-virtualizacion-y-contenedores.html#13-diagrama-5))

## Lo que comparte un contenedor con el anfitrión y por qué aísla menos que una VM

Un contenedor **comparte el núcleo** con el anfitrión y con los demás contenedores. De ahí salen sus ventajas (arranca en milisegundos, gasta casi nada de memoria extra, corre a la misma velocidad que un proceso normal) y su límite: cualquier falla en el núcleo, en una llamada al sistema o en un controlador es una puerta hacia el anfitrión y hacia los vecinos. Una máquina virtual comparte mucho menos: solo la interfaz con el hipervisor, que es pequeña (unas decenas de operaciones) frente a las más de trescientas llamadas al sistema de Linux.

Eso se ve en una lista de cosas que **no** se virtualizan en un contenedor:

- El **núcleo** y sus módulos: un contenedor no puede cargar otro, ni correr otro sistema operativo.
- La **hora** del sistema y, en muchas configuraciones, partes de `/proc` y `/sys`.
- Las **llamadas al sistema**: todas las que el contenedor no tenga prohibidas llegan al núcleo del anfitrión.
- El **mismo usuario root**, si no se activa el *namespace* de usuarios: un «root» en el contenedor puede ser el root real.

Por eso un contenedor se endurece con capas adicionales: **seccomp** (filtra qué llamadas al sistema puede hacer), **capacidades** (*capabilities*, de Linux, que descomponen el poder del root en piezas que se pueden quitar) y módulos de seguridad como AppArmor o SELinux. Esas capas son el tema del capítulo 14. La regla práctica: **se aísla bien a procesos de una misma aplicación y de una misma organización; para ejecutar código de desconocidos hace falta algo más fuerte que un contenedor común**.

## Puntos intermedios: gVisor, Firecracker y las microVM

Entre «mucho aislamiento y mucho costo» (VM) y «poco aislamiento y poco costo» (contenedor) hay un abanico:

- **gVisor** (de Google, 2018) intercepta las llamadas al sistema de un contenedor y las atiende con un núcleo escrito en un lenguaje seguro (Go) que corre **en modo usuario**, el *Sentry*. El contenedor ya no habla con el núcleo del anfitrión, sino con ese intermediario, que a su vez usa muy pocas llamadas del anfitrión. Cuesta rendimiento en llamadas pesadas, a cambio de una superficie de ataque mucho menor.
- **Firecracker** (de Amazon Web Services, AWS, 2018) es un hipervisor sobre KVM, escrito en Rust, que ofrece **microVM** (*micro virtual machines*): máquinas virtuales con un núcleo invitado mínimo y casi sin dispositivos emulados (un disco virtio, una red virtio y poco más). Arrancan en una fracción de segundo y pesan unos pocos MiB. Con ellas se ejecutan servicios de funciones sin servidor, donde decenas de clientes comparten un servidor y cada uno exige aislamiento de máquina virtual.
- **Kata Containers** corre cada contenedor (o grupo de contenedores) dentro de su propia microVM, de modo que quien lo usa ve un contenedor, pero cada uno lleva su núcleo.

El modo «contenedor dentro de una microVM» del primer laboratorio es esta última opción: cuesta una salida de la VM en las operaciones de dispositivos, igual que una VM común, y a cambio ningún contenedor ve el núcleo del anfitrión.

## El sistema de juguete gana sus contenedores (usar Docker y Kubernetes está en DevOps)

El sistema de juguete gana aquí dos mecanismos mínimos, uno por cada pata del contenedor, y una llamada al sistema, la número 19, `unshare`:

1. **El *namespace* de PID.** La tabla de procesos del juguete gana una columna: el PID dentro del *namespace*. `unshare(NS_PID)` (con la bandera en `a0`) marca al proceso que la llama de modo que **sus hijos próximos** nazcan en un *namespace* nuevo. `getpid` devuelve el número dentro del *namespace*, y `wait` solo encuentra hijos del propio *namespace*. El `kill` de Linux, que no está entre las 20 llamadas del juguete y se usa aquí solo como ejemplo, tampoco vería procesos de fuera. En el recorrido de la figura, la consola (PID 2) llama a `unshare`, luego `fork` y `exec` de `lista`. En el anfitrión, el hijo es el PID 4 (el 3 ya terminó y se recogió); dentro del contenedor es el PID 1.
2. **El límite de memoria, en marcos.** Cada contenedor tiene un contador de marcos y un tope. El tope del contenedor de la figura es de 4 marcos de 4 KiB, 16 KiB de los 64 KiB del sistema. Con paginación bajo demanda (capítulo 10), el programa de la lista necesita 2 (la página 0, con el texto y la lista, y la pila en la página 0xF), así que le sobran 2 para el montículo. El contenedor del juguete **no tiene intercambio propio**: el *cgroup* cuenta memoria e intercambio juntos (en Linux sería `memory.max` más `memory.swap.max` = 0), así que sus 4 marcos son todo lo que el proceso puede tener. Cuando el manejador de fallos de página (capítulo 10) necesita un marco y el contador está en el tope, el núcleo no hace reemplazo con el reloj dentro del grupo, porque no habría a dónde mandar la página vieja: mata al proceso. La casilla «Permitir intercambio (4 marcos)» del laboratorio del *cgroup* es solo para comparar: muestra qué pasaría si se le diera al contenedor un área de intercambio (el programa duraría más, pero cada página mandada fuera costaría un acceso a disco).

*Diagrama: **Un contenedor en el sistema de juguete.** La consola llama a `unshare` (llamada 19) con la bandera de PID, hace `fork` y el núcleo crea el hijo con PID 4 fuera y PID 1 dentro. El núcleo le crea un *cgroup* con el tope de 4 marcos y sin intercambio, y el hijo hace `exec` de `lista`. `lista` suma su lista, hace `exit(25)` y la consola recoge el 25 con `wait`.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/13-virtualizacion-y-contenedores.html#13-diagrama-6))

Lo que el juguete **no** tiene es la capa de archivos (una sola raíz, la de su disco de 64 bloques) ni la red. Pero el concepto está completo: un contenedor es un proceso al que el núcleo le cambia lo que ve y le pone un tope a lo que gasta.

### Práctica (en la terminal): Mira los namespaces y el cgroup de tu propia terminal

Vas a leer a qué *namespaces* y a qué *cgroup* pertenece tu terminal. En macOS y Windows, los *namespaces* son de Linux: usa una máquina virtual Linux o WSL (en PowerShell, `wsl` abre una terminal Linux si la instalaste). Son comandos de solo lectura.

```
# Windows (PowerShell, con WSL)
wsl ls -l /proc/self/ns
wsl cat /proc/self/cgroup

# macOS (dentro de una máquina virtual Linux)
ls -l /proc/self/ns
cat /proc/self/cgroup

# Linux
ls -l /proc/self/ns
cat /proc/self/cgroup
```

1. Cada línea de `/proc/self/ns` es un enlace del tipo `pid -> 'pid:[4026531836]'`. Anota el número entre corchetes.
2. Abre una segunda terminal y repite el comando: los números son los mismos, porque las dos pertenecen a los mismos *namespaces*. Si tienes acceso a un contenedor, repítelo allí y compara.

**Qué observar:** los identificadores (*inodes*) de cada *namespace*: dentro de un contenedor cambian los de `pid`, `net`, `mnt`, `uts` e `ipc`, porque son otros; fuera, son los mismos que los de cualquier proceso de tu sesión. En `/proc/self/cgroup`, un sistema con *cgroups* v2 muestra una sola línea que empieza con `0::` y la ruta del grupo (algo como `/user.slice/...`); dentro de un contenedor, suele ser `0::/`, porque ve su grupo como la raíz.

### Práctica (en la terminal): Comprueba si tu procesador soporta virtualización

Vas a buscar las banderas de virtualización por hardware. Son comandos de solo lectura.

```
# Windows (PowerShell)
systeminfo | Select-String -Pattern "Hyper-V|Virtualiz"
(Get-CimInstance Win32_Processor).VirtualizationFirmwareEnabled

# macOS
sysctl kern.hv_support

# Linux
grep -E -o -m1 'vmx|svm' /proc/cpuinfo
lscpu | grep -i virtualization
```

1. En Linux, `vmx` es Intel VT-x y `svm` es AMD-V. Si no sale nada, tu procesador no la tiene o está apagada en el firmware; si estás dentro de una máquina virtual, puede que no se la hayan expuesto.
2. En macOS, `kern.hv_support: 1` indica que el marco `Hypervisor.framework` puede crear máquinas virtuales.

**Qué observar:** la línea que indica soporte de virtualización por hardware. En Windows, si ya hay un hipervisor activo (Hyper-V, WSL 2 o la «integridad de memoria»), `systeminfo` dice «Se ha detectado un hipervisor» y `VirtualizationFirmwareEnabled` puede salir `False` aunque el procesador la soporte: el hipervisor ya usa esa función.

> **Un caso real.** Un operador de fibra al hogar de la región tenía en un mismo servidor físico el sistema de atención de clientes y una herramienta de monitoreo, cada una en su máquina virtual. Cuando la herramienta de monitoreo empezó a usar toda la memoria disponible, el hipervisor tuvo que quitarle memoria a las demás máquinas y el sistema de atención se volvió lentísimo, aunque su propio uso no había cambiado. La solución fue ponerle a cada máquina una reserva de memoria y un techo, y vigilar el uso del anfitrión, no solo el de cada invitado. Con los contenedores el problema aparece igual: un contenedor sin *cgroup* de memoria puede acabar con la memoria del anfitrión, y el sistema termina matando procesos que no tenían la culpa. La moraleja es la del capítulo: **aislar lo que se ve no limita lo que se gasta**.

> **En la práctica.** **Un contenedor muerto con estado 137.** Quien opera contenedores en producción conoce el estado de salida 137: el contenedor fue muerto con `SIGKILL`, casi siempre por el OOM killer al pasar su límite de memoria. La causa no suele estar en el programa que muere, sino en un límite mal puesto: demasiado bajo para su carga real o sin margen para los picos. Se mira con `docker inspect` (el campo `OOMKilled`) o con el registro del núcleo (`dmesg` en Linux). Los orquestadores como Kubernetes distinguen la **solicitud** de memoria (lo que se garantiza) del **límite** (el tope duro): pasarse del tope es lo que provoca el 137. Cómo se configuran está en [DevOps](https://aaramirez.github.io/devops/temario.html).

## La idea clave

Una **máquina virtual virtualiza el hardware**: el hipervisor engaña a un sistema operativo entero, con apoyo de VT-x o AMD-V, tablas de páginas anidadas y dispositivos virtio, y cada máquina trae su propio núcleo. Un **contenedor virtualiza la vista que el núcleo le da a un proceso**: *namespaces* para lo que ve, *cgroups* para lo que gasta y capas de archivos para su raíz; no hay otro núcleo, solo un proceso con anteojeras. Por eso el contenedor es barato y rápido, y por eso aísla menos: comparte el núcleo y todas sus llamadas al sistema. Entre los dos extremos están gVisor, Firecracker y las microVM, que compran aislamiento a cambio de un poco de costo.

## Pruébate

### Pruébate

- **¿Por qué un procesador x86 antiguo no se podía virtualizar con atrapar y emular?**
  Respuesta: Porque tenía instrucciones sensibles que no eran privilegiadas, como `POPF`: en modo usuario no hacían trampa, simplemente daban otro resultado, y el hipervisor no se enteraba.
- **¿Qué es una salida de la máquina virtual (VM exit) y por qué un `getpid` no la provoca?**
  Respuesta: Es el cambio del procesador desde el modo invitado hacia el hipervisor. Un `getpid` lo atiende el núcleo invitado con sus propios privilegios, sin tocar nada que el hipervisor deba controlar.
- **¿Por qué un contenedor arranca mucho más rápido que una máquina virtual?**
  Respuesta: Porque no arranca un sistema operativo: es un proceso nuevo del núcleo ya en marcha, con *namespaces*, un *cgroup* y una raíz de archivos montada por capas.
- **En el sistema de juguete, ¿qué PID tiene `lista` dentro del contenedor y cuál en el anfitrión?**
  Respuesta: Dentro del contenedor es el PID 1; en el anfitrión es el PID 4, porque `init` es el 1, `consola` el 2 y el 3 ya terminó.
- **Un contenedor con límite de 4 marcos corre un programa que necesita 2 de base y toca 4 páginas de montículo. ¿Qué pasa y con qué estado termina?**
  Respuesta: Muere en la tercera página de montículo (0x4000): ya usa 4 marcos y el contenedor del juguete no tiene intercambio propio, así que el núcleo no puede mover nada y lanza el OOM killer. Termina por SIGKILL (señal 9), que el shell informa como 137 (128 + 9).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los modos HS (*hypervisor-extended supervisor*) y VS (*virtual supervisor*) de la extensión H de RISC-V y cómo hace el procesador la traducción de direcciones en dos etapas?
   Pista: busca «RISC-V hypervisor extension HS-mode VS-mode two-stage address translation».
2. ¿Qué es una *unikernel* y en qué se parece a una máquina virtual con un solo programa?
   Pista: busca «unikernel MirageOS IncludeOS».
3. ¿Cuáles capacidades de Linux se le quitan por defecto a un contenedor y por qué esas?
   Pista: busca «Docker default Linux capabilities dropped CAP_SYS_ADMIN».
4. ¿Cómo hace un hipervisor para repartir la memoria entre máquinas virtuales (*ballooning*, KSM)?
   Pista: busca «memory ballooning KVM KSM».
5. ¿Qué diferencia hay entre cgroups v1 y v2?
   Pista: busca «cgroups v2 unified hierarchy kernel documentation».

## Para saber más

### Para saber más

- [Popek and Goldberg virtualization requirements](https://en.wikipedia.org/wiki/Popek_and_Goldberg_virtualization_requirements) · los tres requisitos y el teorema, con la referencia al artículo original de 1974, en inglés
- [namespaces(7), manual de Linux](https://man7.org/linux/man-pages/man7/namespaces.7.html) · los tipos de namespace y sus llamadas, en inglés
- [cgroups(7), manual de Linux](https://man7.org/linux/man-pages/man7/cgroups.7.html) · los cgroups v1 y v2 con la interfaz de memoria, en inglés
- [Firecracker: lightweight virtualization for serverless applications (NSDI 2020)](https://www.usenix.org/conference/nsdi20/presentation/agache) · el diseño de las microVM de Firecracker, en inglés

---

# Protección y seguridad del sistema operativo

*Todo el curso ha sido, en el fondo, una historia de separar: un proceso de otro, un usuario de otro, el programa del núcleo. Este último capítulo junta las defensas. Quién puede hacer qué con cada archivo, qué pasa si un programa tiene un error de memoria que un atacante intenta aprovechar, cómo se encierra a un programa de dudosa confianza y cómo se sabe que lo primero que corrió al encender el equipo es lo que debía ser.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-operativos/14-seguridad-del-sistema.html.

El material de Computación está en proceso de curado: puede tener errores.

## Protección frente a seguridad: el mecanismo y la política

Las dos palabras se usan como sinónimos, pero un sistema operativo las distingue:

- La **protección** (*protection*) es el **mecanismo**: lo que permite controlar el acceso de procesos y usuarios a los recursos. Es una pieza técnica: los modos de privilegio, la MMU (*memory management unit*, la pieza del procesador que traduce y vigila las direcciones de memoria), los bits de permiso de un archivo.
- La **seguridad** (*security*) es el **problema completo**: que el sistema se comporte como se espera aun frente a alguien que quiere que no lo haga. Incluye la protección, pero también las contraseñas, las actualizaciones, la cuenta con la que se arranca un servicio y el enfado de un empleado.

> **Imagínalo así.** Una cerradura es un mecanismo de protección: sirve igual para una casa que para una caja fuerte. La **política** es decidir quién recibe llave de cada puerta. Una buena cerradura con la llave bajo el felpudo da mala seguridad; una política perfecta con una cerradura de juguete, también. El sistema operativo ofrece las cerraduras y deja la política al administrador, y de ahí viene un principio de diseño: **separar el mecanismo de la política**, para cambiar quién puede qué sin reescribir el núcleo.

En 1975, Jerome Saltzer y Michael Schroeder reunieron los principios que todavía se enseñan. Los más usados:

- **Menor privilegio** (*least privilege*): cada programa y cada usuario recibe solo los permisos que necesita, y solo mientras los necesita.
- **Mediación completa** (*complete mediation*): cada acceso a cada objeto se comprueba, siempre. Una comprobación que se hace solo la primera vez es un agujero.
- **Valores por defecto seguros** (*fail-safe defaults*): sin permiso explícito, se niega.
- **Diseño abierto** (*open design*): la seguridad no depende de que el atacante ignore cómo funciona el sistema.
- **Economía de mecanismo**: lo que hace cumplir la seguridad debe ser pequeño, para poder revisarlo entero. Es el argumento a favor de los micronúcleos del capítulo 1.

## La matriz de acceso: listas de control (ACL) y capacidades

Para razonar sobre quién puede qué, Butler Lampson propuso en 1971 un modelo: la **matriz de acceso** (*access matrix*). Las filas son **sujetos** (usuarios, procesos), las columnas son **objetos** (archivos, dispositivos, otros procesos) y cada celda dice los **derechos** que el sujeto tiene sobre el objeto.

Con el sistema de juguete: tres usuarios (`root`, `usuario` e `invitado`) y tres archivos (`/bin/lista`, el programa de la lista; `/datos.txt` y `/secreto`). Una matriz así tiene 9 celdas con tres derechos cada una. Casi todas las celdas de un sistema real están vacías, por lo que nadie guarda la matriz entera: se guarda **por columnas** o **por filas**.

> **Imagínalo así.** Un evento con entradas. En la primera forma, la puerta tiene una **lista de invitados**: quien llega dice su nombre y el portero lo busca; para sacar a alguien se tacha de la lista, pero hay que saber quién eres. En la segunda, cada invitado lleva una **entrada**: quien la presenta pasa, sin importar quién sea; no se necesita saber nombres, pero revocar una entrada ya repartida es difícil y alguien puede prestársela a otro.

- **Listas de control de acceso** (*ACL, access control lists*): la matriz por columnas. Cada objeto lleva la lista de quién puede hacer qué con él. Es lo que usan NTFS (*New Technology File System*, el sistema de archivos de Windows), los permisos de Unix (que son una ACL mínima de nueve bits) y las ACL POSIX (*Portable Operating System Interface*) extendidas. Se revoca fácilmente editando la lista de un archivo, pero para saber qué puede hacer un usuario hay que recorrer todos los objetos.
- **Capacidades** (*capabilities*): la matriz por filas. Cada sujeto lleva una lista de referencias infalsificables, y poseerlas es el permiso. En Unix, un **descriptor de archivo** es una capacidad: tras `open`, quien tiene el descriptor puede leer, aunque después alguien cambie los permisos del archivo. Es también la base de los micronúcleos como seL4 (el último apartado) y de las llamadas que pasan un descriptor por un *socket*.

*Diagrama: **La matriz de acceso del juguete, por columnas y por filas.** Arriba a la izquierda, la matriz de tres usuarios por tres archivos. A la derecha, la ACL de cada archivo (por columnas). Abajo, las capacidades de cada usuario (por filas). Son la misma información guardada de dos maneras con ventajas opuestas.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/14-seguridad-del-sistema.html#14-diagrama-1))

> **Laboratorio interactivo: Matriz de acceso interactiva: asigna permisos a usuarios y archivos, y mírala convertida en ACL y en capacidades**
>
> Enciende y apaga los bits r, w y x de cada celda y mira cómo se reescriben a la vez las ACL y las capacidades. Pregunta si un usuario puede leer, escribir o ejecutar un archivo. Dale al invitado permiso de escribir sobre `/bin/lista` y mira la alarma: el programa que todos los usuarios ejecutan pasa a poder ser cambiado por cualquiera.
>
> Valores del juguete: `/bin/lista` con modo 0755 de root, `/datos.txt` con 0640 de usuario (grupo staff, del que solo usuario es miembro) y `/secreto` con 0600 de root. root puede leer y escribir cualquier archivo aunque el modo no se lo diga, por eso aparece con rw-. Cada celda tiene tres botones: r (leer), w (escribir) y x (ejecutar).
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/14-seguridad-del-sistema.html#14-lab-1

## Usuarios, grupos y permisos en Unix, `setuid` y el principio de menor privilegio

En Unix, cada proceso tiene un **identificador de usuario** (*uid*) y uno o más **identificadores de grupo** (*gid*), y cada archivo tiene un propietario, un grupo y **nueve bits de permiso**: tres de lectura, escritura y ejecución para el propietario, tres para el grupo y tres para todos los demás (*others*). `ls -l` los muestra como `-rw-r-----`, y `chmod` los cambia. En octal, `rw-` es 6 (4 + 2), `r--` es 4 y `---` es 0: el modo `-rw-r-----` es 0640.

El orden de la comprobación tiene un detalle que sorprende: se aplican **solo los bits del primer grupo que corresponde**. Si eres el propietario, valen los bits del propietario, aunque el grupo tenga más permisos que tú. Si no, y estás en el grupo, valen los del grupo. Si no, los de otros. El uid 0, `root`, se salta la comprobación (salvo para ejecutar un archivo que no tenga ningún bit `x`). Para los directorios, `x` significa «poder atravesarlo»: sin él no puedes llegar a los archivos que contiene, aunque conozcas el nombre. Otros bits: el **bit pegajoso** (*sticky*) de `/tmp`, que impide borrar los archivos de otro aunque el directorio sea de escritura pública, y `umask`, que quita permisos a los archivos nuevos.

*Diagrama: **Los nueve bits y el orden de la comprobación.** El modo 0640 de `/datos.txt`: el propietario lee y escribe (6), el grupo staff solo lee (4) y los demás no tienen nada (0). Abajo, el orden: root se salta la comprobación; si el uid es el del propietario, valen sus bits; si no, si está en el grupo, valen los del grupo; si no, los de otros.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/14-seguridad-del-sistema.html#14-diagrama-2))

### `setuid`: un permiso prestado

Hay un problema: `/etc/shadow` o su equivalente guarda las contraseñas y solo `root` debe escribirlo, pero cualquier usuario debe poder cambiar la suya. La solución de Unix es el bit **`setuid`**: un programa marcado con él corre con los permisos de **su propietario**, no de quien lo lanza. El proceso tiene entonces dos identidades: el uid **real** (quien lo lanzó) y el uid **efectivo** (con el que se hacen las comprobaciones). `passwd` es de `root` con el bit `setuid`: cuando un usuario lo ejecuta, su uid efectivo es 0 durante el tiempo que dura el programa. Es potente y peligroso, porque un error en cualquier programa `setuid` es una escalada de privilegios. Por eso se usa con **menor privilegio**: se mantiene el privilegio solo el tiempo mínimo y se descarta con `setuid(2)` en cuanto se puede.

*Diagrama: **Cambiar la contraseña con `setuid`.** Cuatro participantes: el shell de un usuario (uid 1000), el núcleo, `passwd` y el archivo de contraseñas, que es de `root`. El núcleo crea el proceso `passwd` con el uid real 1000 (quien lo lanzó) y el uid efectivo 0 (el del propietario del programa); al abrir el archivo, compara con el efectivo y concede. A la derecha, las fases; al terminar, el shell sigue con su uid de siempre.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/14-seguridad-del-sistema.html#14-diagrama-3))

Linux descompuso además el poder de `root` en unas cuarenta **capacidades** (*capabilities*, nombre desafortunado que no es el de arriba): `CAP_NET_BIND_SERVICE` permite escuchar en puertos menores de 1024; `CAP_SYS_TIME`, cambiar la hora; `CAP_SYS_ADMIN`, un comodín gigante. Un servidor web puede arrancar con la primera sola, sin ser `root`.

### El sistema de juguete gana usuarios y permisos

El sistema de juguete incorpora a la tabla de procesos el uid y el gid, y a cada inodo del capítulo 11 un propietario, un grupo y un modo de 9 bits. `init` corre como `root` (uid 0) y lanza a la consola (PID 2) con el uid 1000, `usuario`; `lista` hereda ese uid. El juguete no tiene `setuid(2)`: el uid se fija al crear el proceso. Dos cambios:

1. `open` (llamada 17) comprueba el modo según la regla de arriba. Si no hay permiso, `a0` vale −13 (`EACCES`) y no se crea ningún descriptor.
2. La llamada nueva, la número 20, es `chmod(ruta, modo)`: cambia el modo de un archivo, y el núcleo la acepta solo si el uid del proceso es el del propietario o es 0.

La consola abre `/datos.txt` (modo 0640, de `usuario`): el uid coincide con el propietario, `rw-` incluye lectura, y el núcleo devuelve el descriptor 3. Abre `/secreto` (modo 0600, de `root`): no es el propietario, no está en el grupo, y los bits de otros valen cero: `a0 = −13`.

*Diagrama: **Abrir y cambiar permisos en el juguete.** Tres casos: `open` de `/datos.txt` desde el uid 1000, que el núcleo concede porque el uid es el del propietario; `open` de `/secreto`, que rechaza con −13; y `chmod`, que solo acepta del propietario o de `root`.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/14-seguridad-del-sistema.html#14-diagrama-4))

### Práctica (en la terminal): Revisa permisos y propietarios

Vas a mirar los permisos de archivos del sistema y los grupos a los que perteneces. Son comandos de solo lectura.

```
# Windows (PowerShell)
(Get-Acl C:\Windows\System32\drivers\etc\hosts).Access | Select-Object IdentityReference, FileSystemRights, AccessControlType
whoami /groups

# macOS
ls -l /etc/hosts /etc/passwd /usr/bin/passwd
id

# Linux
ls -l /etc/hosts /etc/passwd /etc/shadow /usr/bin/passwd
id
```

1. En Linux y macOS, mira la primera columna de cada línea. En `/usr/bin/passwd`, una `s` en el lugar de la `x` del propietario (`-rwsr-xr-x`) es el bit `setuid`. En Linux, `ls -l /etc/shadow` puede decirte que no tienes permiso: eso también es un resultado.
2. Corre `id` y mira tu uid, tu gid y los grupos adicionales. En Windows, `whoami /groups` muestra también el nivel de integridad.

**Qué observar:** qué archivos del sistema puedes leer pero no escribir (`/etc/hosts` suele ser `rw-r--r--` de `root`: todos leen, solo `root` escribe) y que el archivo de contraseñas no lo puede leer cualquier usuario. En Windows, `Users` suele tener `ReadAndExecute` sobre `hosts` mientras `SYSTEM` y `Administrators` tienen `FullControl`: la misma idea con otra sintaxis.

## El modelo de Windows: identificadores de seguridad, tokens y niveles de integridad

Windows no usa uid sino **identificadores de seguridad** (*SID*, *security identifier*): cadenas como `S-1-5-18` (el sistema, `SYSTEM`) o `S-1-5-32-544` (el grupo de administradores) que identifican a un usuario, un grupo o un servicio, y que son únicas dentro del dominio o de la máquina. Cuando alguien inicia sesión, el sistema crea un **token de acceso** (*access token*) que viaja con cada proceso del usuario y contiene su SID, los SID de todos sus grupos y una lista de **privilegios** (como «apagar el sistema» o «depurar programas»).

Cada objeto asegurable (archivo, clave del registro, proceso) lleva un **descriptor de seguridad** con una **DACL** (*discretionary access control list*): una lista de entradas, cada una con un SID, un derecho y si lo **permite o lo niega**. Para decidir, el sistema recorre las entradas de la DACL en orden con el token del proceso: si una entrada que le corresponde niega un derecho que se pidió, deniega en el acto; si las entradas que permiten ya cubren, juntas, todo lo pedido, concede; y si llega al final sin cubrirlo, deniega. Por eso las entradas de negar se colocan antes que las de permitir. Es una ACL de verdad, mucho más fina que los tres grupos de Unix (el resultado de `Get-Acl` de la práctica anterior es una).

Windows añade una capa **obligatoria**: los **niveles de integridad** (*integrity levels*), de menor a mayor: bajo, medio, alto y sistema. Cada proceso y cada objeto tiene uno, y un proceso **no puede escribir** en un objeto de integridad mayor que la suya, aunque su DACL se lo permita. Las pestañas de un navegador corren con integridad baja: aunque el usuario sea el dueño de sus documentos, esos procesos no pueden escribir en ellos.

El **control de cuentas de usuario** (*UAC*, *User Account Control*) usa el mismo mecanismo: un administrador que inicia sesión recibe **dos tokens**, uno completo y uno recortado de integridad media. Todo corre con el recortado, y solo cuando se acepta el aviso de «ejecutar como administrador» se usa el completo. Es menor privilegio aplicado por defecto: un programa que se cuela no tiene automáticamente el poder del administrador.

## Defensas de memoria: ASLR, DEP o NX, canarios de pila (cómo se explotan está en Seguridad informática)

Muchos ataques aprovechan un error de memoria: un programa escrito en C copia más bytes de los que caben en un arreglo de la pila y sobrescribe la dirección de retorno que vimos en [Funciones, la pila y el montículo](https://aaramirez.github.io/arquitectura-del-computador/07-funciones-y-pila.html). El atacante quiere que `ret` salte a código suyo. Cómo se construye el ataque es tema de [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/temario.html). El sistema operativo y el compilador ponen tres obstáculos:

- **DEP o NX** (*data execution prevention*, *no-execute*): una página puede ser escribible o ejecutable, pero **no ambas a la vez** (se le llama *W^X*, «escribir o ejecutar»). El procesador tiene un bit de «no ejecutar» en cada entrada de la tabla de páginas (el NX de AMD, de 2003, y el XD (*execute disable*) de Intel). Si el atacante inyecta código en la pila y salta a él, el procesador hace una trampa.
- **Canarios de pila** (*stack canaries*): el compilador coloca un valor aleatorio entre las variables locales y la dirección de retorno, y lo comprueba antes de volver. Si un desbordamiento lo pisó, el programa se aborta en lugar de saltar. La idea es de StackGuard (1998) y se activa en GCC (el compilador de GNU) con `-fstack-protector`.
- **ASLR** (*address space layout randomization*): al cargar el programa, el núcleo coloca la pila, el montículo y las bibliotecas en direcciones **al azar**, distintas en cada ejecución, para que el atacante no sepa a dónde saltar. Linux la incluye desde 2005, Windows desde Vista (2007) y macOS desde 2007. Si además el propio ejecutable se compila como **PIE** (*position-independent executable*), también su código se mueve.

*Diagrama: **ASLR en las 16 páginas del juguete.** Cuatro mapas del mismo programa: sin ASLR, la pila siempre está en la página 0xF; con ASLR de 2 bits, baja entre 0 y 3 páginas, y un *exploit* (el código que aprovecha un error para tomar el control del programa) con la dirección fija 0xFE00 solo acierta cuando el desplazamiento es 0, una vez de cuatro.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/14-seguridad-del-sistema.html#14-diagrama-5))

La limitación fundamental: ASLR **no impide el error, solo hace más difícil explotarlo**, y depende de cuánta **entropía** haya (*entropy*: los bits de azar con que se elige la dirección; con 2 bits hay 4 posiciones posibles). En un espacio de 16 bits hay pocas páginas y se adivina enseguida; en x86-64 de Linux, las bibliotecas se mueven con unos 28 bits. Una **fuga de información** (*information leak*) que revele una sola dirección reduce la entropía a cero. Y lo que no se aleatoriza queda disponible: sin PIE, el código del programa siempre está en el mismo sitio. De eso trata el laboratorio.

> **Laboratorio interactivo: ASLR en acción: corre el mismo programa varias veces en el simulador y mira cómo cambian las direcciones, y qué pasa con un salto fijo**
>
> Ajusta los bits de entropía y corre el programa 16 veces: mira cuántas veces acierta un salto a la dirección fija 0xFE00 en la pila. Cambia al ataque que reusa una función del programa y activa PIE para que el código también se mueva. Activa la fuga de una dirección y mira cómo la defensa se cae.
>
> Espacio de 16 bits del sistema de juguete: 16 páginas de 4 KiB, con el texto desde la página 0, los datos en la 1, el montículo desde la 2 y la pila bajando desde la 0xF. Con ASLR, la pila baja entre 0 y 2^n − 1 páginas y, con PIE, el código sube otras tantas. El exploit usa una dirección fija escrita de antemano y solo acierta si esa región no se movió. El mapa dibujado es el de la última ejecución.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/14-seguridad-del-sistema.html#14-lab-2

### Práctica (en la terminal): Comprueba que ASLR está activo

Vas a ejecutar dos veces un comando que imprime una dirección de memoria y a comparar. Son comandos de solo lectura.

```
# Windows (PowerShell)
python -c "import ctypes; x=ctypes.c_int(0); print(hex(ctypes.addressof(x)))"
python -c "import ctypes; x=ctypes.c_int(0); print(hex(ctypes.addressof(x)))"

# macOS
python3 -c "import ctypes; x=ctypes.c_int(0); print(hex(ctypes.addressof(x)))"
python3 -c "import ctypes; x=ctypes.c_int(0); print(hex(ctypes.addressof(x)))"

# Linux
cat /proc/self/maps | grep stack
cat /proc/self/maps | grep stack
cat /proc/sys/kernel/randomize_va_space
```

1. Corre los dos comandos seguidos y compara las direcciones. En Linux, `[stack]` es la pila del proceso `cat`, que es nuevo cada vez.
2. En Linux, el último comando da 2 si ASLR completo está activo, 1 si solo mueve pila y bibliotecas, y 0 si está apagado.

**Qué observar:** que la dirección cambia en cada ejecución, sobre todo en los dígitos de en medio; los últimos pueden repetirse por la alineación (ASLR mueve por páginas, así que la posición dentro de la página puede coincidir entre ejecuciones, pero no es una regla). Si las dos direcciones son idénticas por completo, ASLR probablemente no está activo para ese proceso.

## *Sandboxing*: seccomp, AppArmor, SELinux y el aislamiento de las apps móviles

Si un programa va a tratar datos de desconocidos (un navegador abre páginas, un lector de PDF abre archivos), conviene suponer que alguna vez se equivocará y que alguien lo aprovechará. El **encierro** o ***sandboxing*** limita lo que puede hacer **aunque lo controle un atacante**. Es el principio de menor privilegio llevado al extremo: un programa que no puede abrir archivos ni crear procesos casi no sirve de puerta de entrada.

- **seccomp** (*secure computing*) de Linux: el proceso instala un filtro (escrito en BPF, *Berkeley Packet Filter*, un lenguaje mínimo) que el núcleo ejecuta con cada llamada al sistema, y que decide: permitir, devolver error o matar al proceso. El primer modo, de 2005, solo permitía cuatro llamadas (`read`, `write`, `exit`, `sigreturn`); el modo con filtros BPF existe desde Linux 3.5 (2012) y es la base de los *sandbox* de Chrome y de Docker.
- **AppArmor** y **SELinux**: **módulos de seguridad** de Linux de **control de acceso obligatorio** (*MAC*, *mandatory access control*). A diferencia de los permisos de Unix (controlados por el dueño: *DAC*, *discretionary access control*, control de acceso discrecional), aquí una **política del sistema** que el propietario no puede cambiar define qué puede hacer cada programa. AppArmor lo expresa con rutas de archivo (el perfil de un programa lista lo que puede abrir); SELinux, con **etiquetas** que se ponen a cada archivo y proceso y reglas de qué etiqueta puede tocar cuál. Ubuntu usa AppArmor; Fedora, Red Hat y las versiones recientes de SUSE, SELinux; Android, SELinux.
- **Aislamiento de las apps móviles:** en Android, cada aplicación corre con su **propio uid** (el modelo multiusuario de Unix aplicado a aplicaciones), tiene su carpeta privada y necesita permisos explícitos para la cámara o los contactos, y SELinux refuerza todo. En iOS, cada app vive en un contenedor y recibe **derechos** (*entitlements*) firmados. Un navegador de escritorio hace algo parecido con **un proceso por pestaña** de integridad baja.

*Diagrama: **Cuatro puertas para una llamada al sistema.** Un proceso confinado pasa primero el filtro seccomp, luego la comprobación de capacidades, luego los permisos del archivo (DAC) y, por último, la política de AppArmor o SELinux (MAC). Basta con que una diga que no.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/14-seguridad-del-sistema.html#14-diagrama-6))

Las puertas se **apilan**: un contenedor de Docker las usa todas (los *namespaces* y *cgroups* del capítulo 13 más un perfil seccomp por defecto que bloquea decenas de llamadas, capacidades recortadas y un perfil de AppArmor o SELinux). Ninguna basta sola, y por eso se llama **defensa en profundidad**.

## Arranque seguro, TPM y la cadena de confianza

Todas las defensas anteriores suponen que el núcleo es el que debía ser. Pero un atacante con acceso al disco o al firmware podría cambiar el cargador o el núcleo antes de que corran, y entonces **ya no hay defensa que valga**: corre por debajo de todas. La respuesta es una **cadena de confianza** (*chain of trust*): cada etapa del arranque comprueba la firma digital de la siguiente antes de entregarle el control. La primera etapa, en la ROM (*read-only memory*) del procesador, no se puede modificar: es la **raíz de confianza**.

- En **UEFI Secure Boot** (*Unified Extensible Firmware Interface*, la interfaz del firmware moderno que sustituyó a la BIOS, *Basic Input/Output System*), el firmware guarda unas claves y listas: *PK* (*platform key*, la clave del dueño de la plataforma), *KEK* (*key exchange key*, las claves que pueden actualizar las listas), *db* (*signature database*, las firmas permitidas) y *dbx* (la lista de firmas revocadas), y solo ejecuta cargadores firmados por ellas. Los cargadores verifican entonces el núcleo y sus módulos, y ahí termina lo que cubre el arranque seguro estándar: el primer proceso, `init`, no se verifica, salvo que se añada `dm-verity` (comprobación de los bloques del disco) o IMA (*Integrity Measurement Architecture*, comprobación de archivos). Linux usa un pequeño cargador intermedio, `shim`, firmado por Microsoft, para poder arrancar en máquinas con las claves de fábrica.
- Un **TPM** (*Trusted Platform Module*) es un chip que guarda claves y unos registros llamados **PCR** (*platform configuration registers*). En el **arranque medido** (*measured boot*), cada etapa calcula un resumen criptográfico (hash) de la siguiente y lo **extiende** al PCR antes de ejecutarla: un PCR no se puede escribir, solo combinar con un valor nuevo, así que acaba reflejando la secuencia entera. El arranque medido no detiene nada; deja un registro que un servidor remoto puede pedir (**atestación**): «demuestra qué arrancaste».

*Diagrama: **Arranque seguro.** Cinco etapas: la ROM de arranque, el firmware UEFI (el firmware moderno, sucesor de la BIOS), el cargador, el núcleo y el primer proceso. Cada una verifica la firma de la siguiente hasta el núcleo; de ahí al primer proceso, la flecha punteada indica que no hay verificación con el arranque seguro estándar (salvo `dm-verity` o IMA). Debajo, el TPM recibe el resumen de cada etapa en sus registros PCR, lo que permite luego a un tercero comprobar qué arrancó.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/14-seguridad-del-sistema.html#14-diagrama-7))

Hay equivalentes por todos lados: **Verified Boot** en Android, la cadena de arranque de iOS y macOS con su chip de seguridad, y los requisitos de TPM 2.0 y arranque seguro de Windows 11. La cadena es solo tan fuerte como su eslabón más débil: una falla en un cargador firmado, o una clave revocada que no se actualizó, abre toda la cadena. Cómo atacar y defender esa cadena en profundidad está en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/temario.html).

## Núcleos verificados: seL4 y lo que significa demostrar un sistema operativo

Los errores de un núcleo son una vulnerabilidad para todo lo que corre encima, y los núcleos tienen millones de líneas. ¿Se puede **demostrar** que un núcleo no tiene errores? En 2009 un grupo de Australia terminó la primera demostración formal de **corrección funcional** de un núcleo de propósito general: **seL4**, un micronúcleo de la familia L4 de menos de diez mil líneas de C. Con un asistente de pruebas (Isabelle/HOL) demostraron que la implementación en C se comporta **exactamente como su especificación matemática**: sin desbordamientos, sin punteros nulos, sin salidas de memoria. Después se demostraron propiedades de seguridad: que la **integridad** y la **confidencialidad** que la especificación promete no se pueden violar por errores del núcleo.

Importa qué significa «demostrado». Es una prueba de que el código cumple una especificación **bajo unas hipótesis**: que el compilador traduce bien (hay pruebas también de eso, y verificaciones del binario), que el hardware cumple su modelo, que el código de arranque es correcto y que la especificación pide lo que uno quería. No dice que **todo el sistema** es seguro: dice que el núcleo, que es lo más pequeño y crítico, no es la causa. Por eso seL4 se usa donde un fallo es muy grave: drones, vehículos, equipos médicos y de defensa. Es el ejemplo extremo de «economía de mecanismo»: se hizo el núcleo tan pequeño que se pudo demostrar.

Con él se cierra el recorrido del curso. El mismo hilo une todos los capítulos: un hardware con modos de privilegio, un núcleo que reparte y protege, y capas de política encima.

> **Un caso real.** Un operador de fibra al hogar de la región tenía un servidor de configuración de equipos cuyo servicio corría como administrador del sistema por comodidad: «así nunca falla por permisos». Cuando una falla del servicio dejó que un tercero ejecutara comandos, los ejecutó con ese mismo poder y llegó a tocar archivos de otras aplicaciones. Tras el incidente, el servicio pasó a correr con un usuario propio sin privilegios, con permisos solo sobre su carpeta de datos y con permiso de escuchar en su puerto mediante una sola capacidad. Una falla igual después afectó a ese usuario y a nadie más. La lección es la del principio más antiguo: **un programa debe tener el poder que necesita y ni uno más**, porque tarde o temprano alguien lo usará por él.

> **En la práctica.** **Mira con qué usuario corre cada servicio.** Una auditoría básica de seguridad empieza por una lista corta: ¿qué procesos corren como `root` o como administrador y por qué? En Linux, `ps -eo user,comm` o `systemctl show -p User <servicio>`; en Windows, el Administrador de tareas con la columna «Nombre de usuario» o `Get-CimInstance Win32_Service | Select Name, StartName`. Todo servicio de red que corra con el poder máximo es un candidato a ser reducido: es la corrección más barata y la que más riesgo quita.

## La idea clave

El núcleo da a cada programa **solo los permisos que necesita** y pone **barreras en capas** para cuando algo falla. La protección es el mecanismo (la matriz de acceso, guardada como **ACL** o como **capacidades**) y la política es quién recibe qué: en Unix, nueve bits y un uid; en Windows, SID, tokens y niveles de integridad. Los errores de memoria se encarecen con **DEP**, **canarios** y **ASLR**, que solo ayudan si hay entropía y si todo se mueve. Los programas dudosos se **encierran** con seccomp, AppArmor o SELinux. Y todo descansa en la **cadena de confianza** del arranque y en un núcleo que, idealmente, sea tan pequeño que se pueda demostrar correcto, como seL4.

## Pruébate

### Pruébate

- **¿Cuál es la diferencia entre una ACL y una lista de capacidades?**
  Respuesta: Son la misma matriz de acceso guardada de dos maneras: la ACL por columnas (cada objeto lleva la lista de quién puede usarlo) y las capacidades por filas (cada sujeto lleva las referencias a lo que puede usar). Un descriptor de archivo de Unix es una capacidad.
- **Un archivo tiene modo 0640 y propietario `usuario`, grupo `staff`. ¿Qué puede hacer `usuario`, un miembro de `staff` y un tercero?**
  Respuesta: `usuario` puede leer y escribir (6); un miembro de `staff` solo leer (4); un tercero, nada (0), y su `open` devuelve −13 (`EACCES`).
- **¿Por qué `passwd` necesita el bit `setuid`?**
  Respuesta: Porque cualquier usuario debe poder cambiar su contraseña, pero el archivo donde se guardan solo puede escribirlo `root`. Con `setuid`, `passwd` corre con el uid efectivo de su propietario, `root`, solo mientras dura el programa.
- **Un exploit salta a la dirección fija 0xFE00 de la pila. ¿Qué probabilidad tiene de acertar con 2 bits de entropía de ASLR?**
  Respuesta: Una de cuatro (25 %), porque la pila puede estar en cuatro posiciones y el exploit solo funciona si no se movió. Con una fuga de dirección, cien por ciento.
- **¿Qué diferencia hay entre el arranque seguro y el arranque medido?**
  Respuesta: El seguro detiene el arranque si una firma no es válida; el medido no detiene nada, pero deja en el TPM un resumen de cada etapa para que alguien pueda verificar después qué arrancó.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la ejecución confidencial (*confidential computing*) con enclaves como Intel SGX o AMD SEV y qué protege?
   Pista: busca «confidential computing enclave SGX SEV».
2. ¿Cómo funcionan los *Control-flow Enforcement Technology* (CET) y las pilas sombra contra los ataques ROP?
   Pista: busca «Intel CET shadow stack ROP».
3. ¿Qué es el modelo de capacidades de CHERI y qué problema de memoria resuelve en hardware?
   Pista: busca «CHERI capability hardware memory safety».
4. ¿Qué es Landlock en Linux y en qué se parece a seccomp?
   Pista: busca «Landlock LSM Linux unprivileged sandboxing».
5. ¿Cómo se revoca una clave comprometida del arranque seguro de UEFI (la lista dbx) y qué dificultades tuvo?
   Pista: busca «UEFI dbx revocation Secure Boot».

## Para saber más

### Para saber más

- [The Protection of Information in Computer Systems (Saltzer y Schroeder, 1975)](https://www.cs.virginia.edu/~evans/cs551/saltzer/) · los principios de diseño de la protección, en inglés
- [credentials(7), manual de Linux](https://man7.org/linux/man-pages/man7/credentials.7.html) · uid, gid, uid efectivo y la comprobación de permisos, en inglés
- [Access tokens, Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-tokens) · el token, los SID y los privilegios de Windows, en inglés
- [seL4, la fundación](https://sel4.systems/) · el núcleo verificado, sus pruebas y sus usos, en inglés

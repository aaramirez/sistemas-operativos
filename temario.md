---
titulo: "Tabla de contenido"
curso: "Sistemas operativos"
url: https://aaramirez.github.io/sistemas-operativos/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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

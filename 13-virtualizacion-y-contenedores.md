---
titulo: "Virtualización y contenedores por dentro"
curso: "Sistemas operativos"
posicion: "Capítulo 13 de 14"
url: https://aaramirez.github.io/sistemas-operativos/13-virtualizacion-y-contenedores.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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

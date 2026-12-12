---
titulo: "Procesos: un programa en ejecución"
curso: "Sistemas operativos"
posicion: "Capítulo 03 de 14"
url: https://aaramirez.github.io/sistemas-operativos/03-procesos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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

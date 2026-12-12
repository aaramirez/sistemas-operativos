---
titulo: "Hilos: varias ejecuciones en un mismo proceso"
curso: "Sistemas operativos"
posicion: "Capítulo 04 de 14"
url: https://aaramirez.github.io/sistemas-operativos/04-hilos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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

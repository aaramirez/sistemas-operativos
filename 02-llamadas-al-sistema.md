---
titulo: "Llamadas al sistema: cruzar la frontera"
curso: "Sistemas operativos"
posicion: "Capítulo 02 de 14"
url: https://aaramirez.github.io/sistemas-operativos/02-llamadas-al-sistema.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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

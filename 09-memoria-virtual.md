---
titulo: "Memoria virtual y paginación"
curso: "Sistemas operativos"
posicion: "Capítulo 09 de 14"
url: https://aaramirez.github.io/sistemas-operativos/09-memoria-virtual.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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

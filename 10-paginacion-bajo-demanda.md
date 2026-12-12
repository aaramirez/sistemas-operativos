---
titulo: "Fallos de página y reemplazo"
curso: "Sistemas operativos"
posicion: "Capítulo 10 de 14"
url: https://aaramirez.github.io/sistemas-operativos/10-paginacion-bajo-demanda.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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

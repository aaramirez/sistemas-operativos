---
titulo: "Sistemas de archivos"
curso: "Sistemas operativos"
posicion: "Capítulo 11 de 14"
url: https://aaramirez.github.io/sistemas-operativos/11-sistemas-de-archivos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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

---
titulo: "Protección y seguridad del sistema operativo"
curso: "Sistemas operativos"
posicion: "Capítulo 14 de 14"
url: https://aaramirez.github.io/sistemas-operativos/14-seguridad-del-sistema.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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

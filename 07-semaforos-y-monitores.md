---
titulo: "Semáforos, monitores y los problemas clásicos"
curso: "Sistemas operativos"
posicion: "Capítulo 07 de 14"
url: https://aaramirez.github.io/sistemas-operativos/07-semaforos-y-monitores.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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

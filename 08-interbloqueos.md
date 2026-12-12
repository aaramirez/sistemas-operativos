---
titulo: "Interbloqueos"
curso: "Sistemas operativos"
posicion: "Capítulo 08 de 14"
url: https://aaramirez.github.io/sistemas-operativos/08-interbloqueos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Interbloqueos

*Cuatro carros llegan a la vez a un cruce sin semáforo. Cada uno ocupa una esquina y espera a que se libere la siguiente, que tiene el carro de su derecha. Nadie avanza, nadie retrocede, y no hay árbitro. Eso es un interbloqueo, y en un sistema operativo lo causan dos cerrojos tomados en distinto orden. Este capítulo da las cuatro condiciones que lo hacen posible, las tres formas de tratarlo (prevenir, evitar, detectar) y el algoritmo del banquero, y termina con sus primos: el livelock, la inanición y la inversión de prioridad.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-operativos/08-interbloqueos.html.

El material de Computación está en proceso de curado: puede tener errores.

## Un interbloqueo en la vida real: el cruce de cuatro esquinas

El capítulo anterior presentó a los cinco filósofos, todos con un tenedor en la mano esperando el otro. Ese es un **interbloqueo** (*deadlock*): un conjunto de procesos en el que **cada uno espera algo que solo otro del conjunto puede dar**, y como todos esperan, nadie lo da. Se ve más claro con carros.

> **Imagínalo así.** Cuatro calles se cruzan en una esquina sin semáforo, y cuatro carros llegan al mismo tiempo, uno por calle. Cada uno avanza hasta la mitad del cruce y queda ocupando un cuadrante. Para seguir necesita el cuadrante de adelante, que ya tiene otro carro, el de su derecha. Ninguno puede avanzar, y ninguno puede retroceder, porque los carros de atrás ya llenaron la calle. El cruce está tomado por quienes lo están esperando.

*Diagrama: **El cruce de cuatro esquinas.** Cuatro carros, uno por calle, ocupan los cuatro cuadrantes del cruce. El carro 1 está en el noroeste y quiere el noreste; el 2, en el noreste y quiere el sureste; el 3, en el sureste y quiere el suroeste; el 4, en el suroeste y quiere el noroeste. Cada uno tiene lo que el siguiente necesita y espera lo que el anterior tiene: una espera circular.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/08-interbloqueos.html#08-diagrama-1))

En un sistema operativo los carros son hilos o procesos (se ejecutan en la CPU, *Central Processing Unit*), y los cuadrantes son **recursos**: un cerrojo, un archivo, una conexión, una impresora, una fila de una base de datos. El interbloqueo es una de las fallas más desagradables, porque el programa no se cae ni da un error: **se queda quieto**. La CPU está en reposo, el servidor sigue aceptando conexiones, y nada avanza. A diferencia de la condición de carrera, que da un resultado incorrecto, el interbloqueo da ningún resultado.

## Las cuatro condiciones de Coffman

En 1971, Edward Coffman, Michael Elphick y Arie Shoshani publicaron las condiciones que tienen que cumplirse **a la vez** para que haya un interbloqueo. Son cuatro:

1. **Exclusión mutua** (*mutual exclusion*): al menos un recurso no se puede compartir; lo usa un proceso a la vez. En el cruce, un cuadrante lo ocupa un solo carro.
2. **Retener y esperar** (*hold and wait*): un proceso tiene al menos un recurso mientras pide otros. El carro conserva su cuadrante y pide el siguiente.
3. **Sin expropiación** (*no preemption*): un recurso no se le puede quitar a quien lo tiene; solo lo suelta voluntariamente. Nadie puede sacar a un carro del cuadrante.
4. **Espera circular** (*circular wait*): existe una cadena de procesos P₀, P₁, …, Pₙ en la que cada uno espera un recurso del siguiente, y el último, uno del primero. Los cuatro carros forman un ciclo.

Si falta **una sola**, el interbloqueo es imposible. Esa es toda la estrategia del capítulo: prevenir es garantizar de antemano que una condición no se cumpla; evitar es mirar cada petición y negar las que acercan al abismo; detectar es dejar que ocurra y reaccionar.

*Diagrama: **Las cuatro condiciones y cómo romper cada una.** Una tabla con cuatro filas: exclusión mutua, retener y esperar, sin expropiación y espera circular. Cada una tiene su manifestación en el cruce y una manera de romperla: hacer el recurso compartible, pedir todo junto o soltar antes de pedir, permitir quitar el recurso, y numerar los recursos y pedirlos siempre en orden creciente.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/08-interbloqueos.html#08-diagrama-2))

## El grafo de asignación de recursos y los ciclos

Para razonar sobre interbloqueos se dibuja el **grafo de asignación de recursos** (*resource-allocation graph*), de Richard Holt (1972): los procesos son círculos, los recursos son cuadrados, y hay dos clases de flechas. Una flecha de un **recurso a un proceso** significa «este recurso está asignado a ese proceso»; una de un **proceso a un recurso**, «este proceso lo está pidiendo». Si un recurso tiene varias unidades (varios tenedores iguales), se dibuja con un punto por unidad.

La lectura es una regla sencilla:

- **Si el grafo no tiene ciclos, no hay interbloqueo.** Siempre hay alguien que puede terminar y liberar lo que tiene.
- **Si tiene un ciclo y cada recurso tiene una sola unidad, hay interbloqueo**, sin excepción: cada proceso del ciclo espera al siguiente.
- **Si tiene un ciclo pero algún recurso tiene varias unidades**, puede haberlo o no: depende de si alguna unidad la tiene un proceso que no está en el ciclo y la va a soltar.

*Diagrama: **Dos grafos de asignación.** A la izquierda, sin ciclo: R1 está asignado a P1 y P2 lo pide y espera, pero P1 terminará y lo liberará. A la derecha, con ciclo: P1 tiene R1 y pide R2, P2 tiene R2 y pide R1. Con una unidad por recurso, ese ciclo es un interbloqueo.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/08-interbloqueos.html#08-diagrama-3))

> **Laboratorio interactivo: Grafo de asignación interactivo: pide y libera recursos, y el simulador marca el ciclo cuando aparece**
>
> Empieza con el guion «dos cerrojos en orden opuesto» y pulsa «Siguiente paso» cuatro veces: al cuarto aparece el ciclo. Reinicia y prueba «los dos con el mismo orden»: nunca se cierra. Después arma tus propios casos con «Pide» y «Libera», y rompe el ciclo con «Termina el proceso».
>
> Un círculo es un proceso y un cuadrado, un recurso con una sola unidad. Una flecha continua de un recurso a un proceso significa «está asignado a»; una punteada de un proceso a un recurso, «lo está pidiendo». Un proceso que espera está bloqueado y no puede pedir ni liberar nada más. Con una unidad por recurso, un ciclo equivale a un interbloqueo.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/08-interbloqueos.html#08-lab-1

El ciclo del laboratorio es el más pequeño posible, el que dos hilos forman con dos cerrojos: el hilo 1 hace `lock(A); lock(B)` y el hilo 2, `lock(B); lock(A)`. Si el planificador deja que cada uno tome el primero antes de que el otro tome el segundo, queda trabado para siempre. Y como en los filósofos, casi siempre funciona: el interbloqueo solo aparece cuando los dos hilos coinciden en una ventana de microsegundos.

### Práctica (en la terminal): Provoca un interbloqueo de dos cerrojos y mira cómo se arregla con el orden

Vas a guardar un programa de Python con dos hilos y dos cerrojos, primero tomados en orden opuesto y luego en el mismo orden. Para no colgar tu terminal, el segundo cerrojo se pide con un límite de un segundo. Guárdalo como `interbloqueo.py`.

```
import threading
import time

a = threading.Lock()
b = threading.Lock()

def tarea(nombre, primero, segundo, n1, n2):
    with primero:
        print(f"{nombre}: tengo {n1} y voy por {n2}")
        time.sleep(0.2)
        if segundo.acquire(timeout=1):
            print(f"{nombre}: tengo los dos, trabajo y suelto")
            segundo.release()
        else:
            print(f"{nombre}: esperé 1 s por {n2} y nadie lo soltó: interbloqueo")

def ronda(titulo, orden1, orden2):
    print(titulo)
    t1 = threading.Thread(target=tarea, args=("hilo 1", *orden1))
    t2 = threading.Thread(target=tarea, args=("hilo 2", *orden2))
    t1.start()
    t2.start()
    t1.join()
    t2.join()
    print()

ronda("Orden opuesto (A y luego B, B y luego A):", (a, b, "A", "B"), (b, a, "B", "A"))
ronda("Mismo orden (A y luego B, los dos):", (a, b, "A", "B"), (a, b, "A", "B"))
```

```
# Windows (PowerShell)
python interbloqueo.py

# macOS y Linux
python3 interbloqueo.py
```

1. Comprueba que los dos hilos avisan del interbloqueo y cuánto tarda la primera ronda (alrededor de 1 s).
2. Quita el `timeout=1` (déjalo como `segundo.acquire()`), crea los dos hilos con `daemon=True` (por ejemplo, `threading.Thread(target=tarea, args=("hilo 1", *orden1), daemon=True)`) y vuelve a correr solo la primera ronda. Los hilos quedan bloqueados para siempre y Ctrl+C no siempre logra salir: si no sale, pulsa Ctrl+Break en Windows o Ctrl+\ en macOS y Linux, o cierra la terminal.

**Qué observar:** que con orden opuesto los dos hilos se quedan esperando (aquí lo vemos solo porque el límite de un segundo los rescata) y que con el mismo orden el segundo hilo simplemente espera su turno y termina bien. Sin el límite, el programa se cuelga sin error y sin gastar CPU.

## Prevenir: romper una condición, con el orden global de cerrojos como la más usada

**Prevenir** (*prevention*) es diseñar el sistema para que alguna de las cuatro condiciones sea imposible. Cada una tiene su precio:

- **Romper la exclusión mutua**: hacer los recursos compartibles. Sirve para los de solo lectura, pero no para una impresora ni para un dato que se modifica. Las estructuras de datos sin cerrojos (*lock-free*) siguen esta idea y son muy difíciles de escribir.
- **Romper retener y esperar**: que un proceso pida **todos** sus recursos juntos, antes de empezar, o que suelte los que tiene antes de pedir más. El costo es el desperdicio: quien reserva todo desde el principio los tiene sin usar mucho tiempo, y puede sufrir **inanición** (*starvation*): esperar sin fin mientras el resto del sistema avanza (se explica al final del capítulo), porque nunca están todos libres a la vez.
- **Romper la ausencia de expropiación**: permitir que un recurso se le quite a quien lo tiene. Es natural en la CPU y la memoria, cuyo estado se puede guardar y restaurar, pero no en una impresora a mitad de página ni en un cerrojo a mitad de una operación.
- **Romper la espera circular**: **numerar** todos los recursos y exigir que cada proceso los pida **siempre en orden creciente**. Si el hilo 1 y el hilo 2 deben tomar primero A y luego B, no pueden formar un ciclo: un ciclo exigiría que alguien tome B antes que A.

Esta última es, con muchísima ventaja, la más usada, porque no cuesta nada en tiempo de ejecución, solo disciplina. El kernel de Linux la documenta como una jerarquía de cerrojos (el cerrojo del directorio antes que el del archivo, por ejemplo) y una herramienta, **lockdep**, vigila en tiempo de ejecución que nadie la rompa: registra el orden en que se toman las clases de cerrojos y avisa si alguna vez ve el ciclo A→B y B→A, aunque nunca llegue a colgarse. En el programa de usuario, la regla práctica es la misma: si necesitas dos cerrojos, ordénalos (por dirección de memoria, por identificador de cuenta, por nombre) y toma siempre el menor primero. Eso es lo que hace el orden global de los filósofos del capítulo anterior, y lo que arregla la transferencia bancaria clásica: para pasar dinero de la cuenta X a la Y, bloquea primero la de identificador menor, sin importar de cuál a cuál sea la transferencia.

## Evitar: estados seguros y el algoritmo del banquero

Prevenir con reglas fijas desperdicia recursos. **Evitar** (*avoidance*) es más fino: se permite que las condiciones se cumplan, pero antes de conceder cada recurso el sistema comprueba si la concesión lo deja en un estado desde el cual **siempre** habrá una salida. Para eso necesita saber de antemano **el máximo** que cada proceso puede llegar a pedir.

Un estado es **seguro** (*safe state*) si existe al menos un orden de los procesos, una **secuencia segura**, en el que cada uno puede conseguir todo lo que le falta con lo que haya disponible más lo que devuelvan los anteriores, terminar y liberar. Un estado **inseguro** no es todavía un interbloqueo, pero ya no hay garantía: si los procesos piden lo máximo en el peor orden, el interbloqueo es posible. Evitar es mantenerse siempre en estados seguros.

El **algoritmo del banquero** (*banker's algorithm*), de Dijkstra, lleva ese nombre por una analogía bancaria: un banquero tiene un capital y clientes con líneas de crédito. Solo presta si, después de prestar, puede seguir atendiendo a todos los clientes hasta que paguen. Sus datos, con **cinco procesos** P0 a P4 y tres tipos de recurso A, B y C, con **10, 5 y 7 unidades** en total:

| Proceso | Asignado (A B C) | Máximo (A B C) | Necesidad (A B C) |
|---|---|---|---|
| P0 | 0 1 0 | 7 5 3 | 7 4 3 |
| P1 | 2 0 0 | 3 2 2 | 1 2 2 |
| P2 | 3 0 2 | 9 0 2 | 6 0 0 |
| P3 | 2 1 1 | 2 2 2 | 0 1 1 |
| P4 | 0 0 2 | 4 3 3 | 4 3 1 |

La **necesidad** (*need*) es el máximo menos lo asignado. De los 10, 5 y 7 totales, lo asignado suma 7, 2 y 5, así que quedan **disponibles** (3, 3, 2). El **algoritmo de seguridad** busca una secuencia segura: parte de un vector de trabajo igual al disponible; busca un proceso cuya necesidad quepa en él; supone que ese proceso termina y devuelve sus recursos; y repite. Aquí encuentra **P1, P3, P4, P0, P2**: P1 necesita (1, 2, 2) y cabe en (3, 3, 2); al terminar devuelve (2, 0, 0) y el trabajo pasa a (5, 3, 2); sigue P3, luego P4, P0 y P2, y el vector termina en el total (10, 5, 7). El estado es seguro (P1, P3, P4, P2, P0 también vale).

*Diagrama: **El banquero con los cinco procesos.** Arriba, el vector de trabajo a lo largo del orden seguro P1, P3, P4, P0, P2: (3, 3, 2) → (5, 3, 2) → (7, 4, 3) → (7, 4, 5) → (7, 5, 5) → (10, 5, 7). Abajo, el caso de P4 pidiendo (3, 3, 0): el disponible quedaría en (0, 0, 2) y ningún proceso podría terminar. Al final, las tres peticiones del laboratorio.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/08-interbloqueos.html#08-diagrama-4))

Cuando un proceso pide recursos, el banquero hace tres comprobaciones, en este orden: (1) ¿la petición es menor o igual que la necesidad declarada del proceso? Si no, error. (2) ¿Es menor o igual que lo disponible? Si no, el proceso espera. (3) **Se simula la concesión** y se corre el algoritmo de seguridad sobre el estado resultante; si es seguro, se concede de verdad; si no, se niega y el proceso espera, aunque haya recursos.

*Diagrama: **Cómo decide el banquero.** Un diagrama de flujo vertical. La petición pasa tres filtros: ¿excede la necesidad? (error, se rechaza), ¿excede lo disponible? (el proceso espera) y, tras conceder en prueba, ¿pueden terminar todos? Si sí, se concede de verdad; si no, se deshace la prueba y el proceso espera.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/08-interbloqueos.html#08-diagrama-5))

Con los datos de arriba: **P1 pide (1, 0, 2)**. Hay recursos (3, 3, 2) y su necesidad es (1, 2, 2), así que pasa los dos primeros filtros. Concedida, el disponible queda en (2, 3, 0) y el estado sigue siendo seguro: **se concede**. **P4 pide (3, 3, 0)**: hay recursos y su necesidad lo permite, pero concedida el disponible bajaría a (0, 0, 2) y ningún proceso podría terminar (P3, el que menos necesita, quiere (0, 1, 1)). El estado sería inseguro: **se niega**, aunque haya recursos de sobra para atenderlo hoy. **P0 pide (0, 2, 0)**: queda (3, 1, 2), seguro (con la secuencia P3, P1, P2, P0, P4): **se concede**.

> **Laboratorio interactivo: El algoritmo del banquero paso a paso: decide si conceder una petición y mira si el estado sigue siendo seguro**
>
> Con el estado inicial pulsa «P1 pide (1, 0, 2)», «P4 pide (3, 3, 0)» y «P0 pide (0, 2, 0)» y compara lo que dice cada comprobación. Concede la de P1 con el botón y vuelve a evaluar otras peticiones sobre el nuevo estado. Después inventa una: pide más de la necesidad, o más de lo disponible, y mira qué filtro la detiene.
>
> Tres tipos de recurso, A, B y C, con 10, 5 y 7 unidades en total. La necesidad es lo que cada proceso aún puede pedir: máximo menos asignado. Un estado es seguro si existe un orden en que todos pueden terminar con lo que hay. El banquero concede una petición solo si, después de concederla, el estado sigue siendo seguro.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/08-interbloqueos.html#08-lab-2

El banquero es elegante, pero casi nadie lo usa en sistemas reales por tres razones: exige conocer de antemano el máximo de cada proceso, que casi nunca se sabe; supone un número fijo de procesos y de recursos; y es costoso, del orden de n²·m operaciones por cada petición (n procesos, m tipos de recurso). Sigue siendo la mejor forma de entender qué significa «seguro».

## Detectar y recuperar: matar, revertir o ignorar (el algoritmo del avestruz)

La tercera estrategia es no impedir nada, dejar que el interbloqueo ocurra y **detectarlo** (*detection*). Si cada recurso tiene una sola unidad, basta construir el **grafo de espera** (*wait-for graph*), que es el de asignación sin los recursos (una flecha de P a Q si P espera algo que tiene Q) y buscar ciclos. Si hay varias unidades, se usa una variante del algoritmo del banquero que no necesita los máximos: parte de lo disponible y de las peticiones **actuales**, y los procesos que no pueden terminar con eso quedan marcados como interbloqueados. El sistema lo corre cada cierto tiempo, o cuando la CPU baja sospechosamente.

Detectarlo es la mitad: hay que **recuperarse**. Hay tres opciones:

- **Matar procesos**: todos los del ciclo (drástico, pero seguro) o uno por uno hasta que el ciclo desaparezca, eligiendo la víctima por su costo (cuánto lleva calculado, cuántos recursos tiene).
- **Revertir** (*rollback*): volver a un punto anterior guardado y reintentar. Es lo que hacen las **bases de datos**: detectan el ciclo de esperas entre transacciones, eligen una **víctima**, deshacen su trabajo y le avisan, con un error como «*Deadlock found when trying to get lock; try restarting transaction*» (MySQL InnoDB) o «*deadlock detected*» (PostgreSQL). La aplicación debe reintentar.
- **Expropiar** recursos a un proceso para dárselos a otro, si el recurso lo permite.

Y existe una cuarta opción, deliberadamente irónica: el **algoritmo del avestruz** (*ostrich algorithm*): meter la cabeza en la tierra e ignorar el problema. Es lo que hacen Unix, Linux y Windows con los interbloqueos de **procesos de usuario**: si dos programas se cuelgan entre sí, el sistema no hace nada; el usuario mata uno. El razonamiento es de costos: los interbloqueos son raros, detectarlos o evitarlos cuesta en cada operación, y es más barato que el humano reinicie de vez en cuando. En cambio, el **núcleo** sí es cuidadoso consigo mismo: usa jerarquías de cerrojos y herramientas como lockdep, porque un interbloqueo dentro del núcleo cuelga toda la máquina.

> **En la práctica.** **Cómo mirar un interbloqueo de verdad.** Cuando un programa se cuelga sin gastar CPU, lo primero es pedirle a cada hilo dónde está parado. En Java, `jstack <pid>` (o `jcmd <pid> Thread.print`) vuelca las pilas de todos los hilos y, si encuentra un ciclo de cerrojos, lo dice con todas sus letras: «*Found one Java-level deadlock*». En Python, `py-spy dump --pid <pid>` y el módulo `faulthandler` muestran qué línea espera cada hilo. En C y C++, `gdb -p <pid>` con `thread apply all bt` muestra dónde espera cada hilo. En los tres casos se busca lo mismo: dos hilos, cada uno esperando un cerrojo que tiene el otro.

## *Livelock*, inanición e inversión de prioridad (el caso de la Mars Pathfinder, la herencia y el techo de prioridad están en Sistemas embebidos)

El interbloqueo tiene primos que se le parecen por fuera, pero necesitan otra cura:

- **Livelock** (*bloqueo vivo*): los procesos **no están quietos, están ocupados**, pero no avanzan, porque cada uno reacciona a lo que hace el otro. Es el par de personas que se cruzan en un pasillo y se mueven al mismo lado una y otra vez. En software, es el hilo que toma un cerrojo, ve que no puede tomar el segundo, suelta el primero y reintenta, en sincronía con otro que hace lo mismo. A diferencia del interbloqueo, gasta CPU. La cura es romper la simetría con **retrocesos aleatorios** (*random backoff*): esperar un tiempo distinto cada vez, como hace Ethernet cuando dos tarjetas transmiten a la vez.
- **Inanición**: un proceso espera sin fin, **aunque el sistema avanza** para los demás. Pasa con un lector que nunca entra porque los escritores tienen preferencia, o con un proceso de baja prioridad. A diferencia del interbloqueo, no hay ciclo: es una política injusta. Se cura con el **envejecimiento** (*aging*: subir poco a poco la prioridad de quien lleva mucho esperando), colas justas o espera acotada.
- **Inversión de prioridad** (*priority inversion*): una tarea de **alta** prioridad espera un cerrojo que tiene una de **baja**, y una tercera de prioridad **media**, que no necesita el cerrojo, se adelanta a la baja y la deja sin CPU. Resultado: la alta espera, indirectamente, a la media. No hay ciclo ni se cuelga para siempre, pero la urgente llega tarde.

*Diagrama: **Inversión de prioridad.** Dos líneas de tiempo con tres tareas: alta, media y baja. Arriba, sin herencia: la baja toma el cerrojo, la alta lo pide y se bloquea, la media despierta y corre largo rato porque tiene más prioridad que la baja, y la alta espera a las dos. Abajo, con herencia de prioridad: la baja hereda la prioridad de la alta, termina enseguida su sección crítica y la alta corre antes de que la media tenga turno.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/08-interbloqueos.html#08-diagrama-6))

La solución es la **herencia de prioridad** (*priority inheritance*): mientras la baja tiene un cerrojo que pide una más alta, se le sube temporalmente la prioridad a la de la alta, para que la media no se le adelante, y recupera la suya al soltarlo. El caso más famoso fue el de la sonda *Mars Pathfinder* en 1997, que se reiniciaba sola por una inversión de prioridad y se arregló desde la Tierra activando la herencia; los detalles, junto con el techo de prioridad, están en [Sistemas embebidos e IoT](https://aaramirez.github.io/sistemas-embebidos/temario.html).

> **Un caso real.** Un caso típico en una aplicación de inventario: la venta toma primero la fila de la venta y luego la del producto, y el reabastecimiento toma primero la del producto y luego la de la entrada. Casi nunca coinciden, pero de vez en cuando dos transacciones se cruzan, y la base de datos aborta una con un error de interbloqueo que el usuario ve como un «error al vender». El arreglo no toca la base de datos: basta con que las dos operaciones tomen las filas siempre en el mismo orden. Es el orden global de cerrojos aplicado a filas.

## La idea clave

Un **interbloqueo** exige cuatro condiciones a la vez: **exclusión mutua**, **retener y esperar**, **sin expropiación** y **espera circular**. Se ve en el **grafo de asignación**: un ciclo con una unidad por recurso es un interbloqueo. Se puede **prevenir** rompiendo una condición, y la más barata es el **orden global de cerrojos**; se puede **evitar** con el **algoritmo del banquero**, que concede solo si el estado resultante es **seguro**, pero necesita conocer los máximos; y se puede **detectar** y recuperar matando, revirtiendo (como las bases de datos) o, en la mayoría de los sistemas, **ignorar** el problema, el algoritmo del avestruz. Hay primos distintos: el *livelock*, que gasta CPU sin avanzar; la inanición, que es una política injusta; y la inversión de prioridad, que se arregla con herencia. Basta con romper una condición, y el orden global de cerrojos es la más barata.

## Pruébate

### Pruébate

- **¿Cuáles son las cuatro condiciones de Coffman y cuántas hay que romper para evitar el interbloqueo?**
  Respuesta: Exclusión mutua, retener y esperar, sin expropiación y espera circular. Basta con romper una, porque deben cumplirse las cuatro a la vez.
- **En un grafo de asignación donde cada recurso tiene una sola unidad, ¿qué significa que haya un ciclo?**
  Respuesta: Hay un interbloqueo: cada proceso del ciclo espera un recurso que tiene el siguiente, y ninguno puede avanzar para liberarlo. Si el grafo no tiene ciclo, no hay interbloqueo.
- **¿Por qué es seguro el estado inicial del banquero con 10, 5 y 7 unidades y qué orden lo demuestra?**
  Respuesta: Porque con lo disponible, (3, 3, 2), P1 puede terminar y devolver (2, 0, 0); luego pueden P3, P4, P0 y P2, en ese orden. Existe un orden en que todos terminan.
- **P4 pide (3, 3, 0) y hay recursos para dárselo. ¿Por qué el banquero lo niega?**
  Respuesta: Porque concedida, el disponible quedaría en (0, 0, 2) y ningún proceso podría terminar con eso: el estado sería inseguro, y el banquero solo concede si el estado resultante es seguro.
- **¿Por qué el orden global de cerrojos evita el interbloqueo, y por qué es la técnica más usada?**
  Respuesta: Porque si todos los hilos toman los cerrojos en el mismo orden, nadie puede esperar un cerrojo menor mientras tiene uno mayor, así que no se forma un ciclo (se rompe la espera circular). Es la más usada porque no cuesta tiempo de ejecución, solo disciplina de código.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo detecta Linux las tareas colgadas con el detector `hung_task`, y qué imprime cuando encuentra una?
   Pista: busca «Linux hung_task_timeout_secs khungtaskd».
2. ¿Qué es el protocolo de dos fases (*two-phase locking*) de las bases de datos y cómo se relaciona con los interbloqueos?
   Pista: busca «two-phase locking deadlock detection wait-for graph transactions».
3. ¿Qué es el techo de prioridad (*priority ceiling*) y en qué se diferencia de la herencia de prioridad?
   Pista: busca «priority ceiling protocol Sha Rajkumar Lehoczky».
4. ¿Cómo evita Go los interbloqueos de canales y qué es su detector «all goroutines are asleep»?
   Pista: busca «Go fatal error all goroutines are asleep deadlock».
5. ¿Qué es un cerrojo sin espera (*wait-free*) y en qué se diferencia de uno sin cerrojos (*lock-free*)?
   Pista: busca «wait-free lock-free obstruction-free progress guarantees».

## Para saber más

### Para saber más

- [Operating Systems: Three Easy Pieces, «Common Concurrency Problems»](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-bugs.pdf) · interbloqueos reales en programas reales y cómo se previenen, en inglés
- [Wikipedia, «Deadlock (computer science)»](https://en.wikipedia.org/wiki/Deadlock_%28computer_science%29) · las cuatro condiciones de Coffman y las estrategias de tratamiento, con las referencias originales, en inglés
- [Documentación del núcleo Linux: Runtime locking correctness validator](https://docs.kernel.org/locking/lockdep-design.html) · cómo lockdep vigila el orden de los cerrojos, en inglés
- [Edsger Dijkstra, «Een algorithme ter voorkoming van de dodelijke omarming»](https://www.cs.utexas.edu/~EWD/ewd01xx/EWD108.PDF) · el manuscrito original del algoritmo del banquero, en neerlandés

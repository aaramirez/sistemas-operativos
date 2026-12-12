---
titulo: "Condiciones de carrera y cerrojos"
curso: "Sistemas operativos"
posicion: "Capítulo 06 de 14"
url: https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Condiciones de carrera y cerrojos

*Dos hilos suman 1 al mismo contador mil veces cada uno. Debería quedar 2.000, y casi nunca queda. El motivo es que `contador++` no es una instrucción sino tres, y el planificador puede cortar a un hilo en medio. Este capítulo muestra la carrera, formula el problema de la sección crítica, prueba soluciones solo con software y llega a la que funciona: una instrucción atómica del hardware, el cerrojo que se construye sobre ella y el futex que lo hace rápido.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html.

El material de Computación está en proceso de curado: puede tener errores.

## Una condición de carrera: `contador++` no es una instrucción

Al final del capítulo de hilos quedó una pregunta abierta: dos hilos de un mismo proceso comparten el montículo y los datos, y por eso pueden tocar la misma variable al mismo tiempo. Veamos qué pasa.

> **Imagínalo así.** Dos cajeros de un banco atienden a dos clientes que depositan en la misma cuenta, que tiene 100. Cada cajero **lee** el saldo en su pantalla, **suma** el depósito de cabeza y **escribe** el resultado. Si los dos leen 100 antes de que el otro escriba, uno escribe 110 y el otro 120: la cuenta queda con 120 en vez de 130, y un depósito desapareció sin que nadie viera un error.

Eso mismo pasa con el programa más corto posible. Dos hilos ejecutan, cada uno, `contador++` mil veces con una variable `contador` que parte en 0. Debe quedar 2.000. En el computador del curso, `contador++` es una secuencia de tres instrucciones:

```
lw   t0, (contador)     # lee el valor de la memoria a un registro
addi t0, t0, 1          # le suma 1 en el registro
sw   t0, (contador)     # escribe el resultado en la memoria
```

El `(contador)` está simplificado: en el procesador real la dirección de `contador` ya estaría en otro registro, y ese sería el que va entre paréntesis.

El registro `t0` es propio de cada hilo (el núcleo lo guarda y lo restaura al cambiar de hilo), pero `contador` está en la memoria compartida. Si el temporizador corta a un hilo entre el `lw` y el `sw`, el otro puede leer, sumar y escribir, y cuando el primero retome, escribirá un valor viejo encima.

*Diagrama: **Cómo se pierde un incremento.** Tres participantes: el hilo A, la memoria con `contador` y el hilo B. ① A lee `contador`: 0. Se le agota el cuanto. ② B lee `contador`: también 0. ③ B suma 1 en su registro. ④ B escribe 1. ⑤ A retoma con su valor viejo y suma 1: su registro vale 1. ⑥ A escribe 1 y pisa el valor de B. Dos incrementos, un resultado de 1 en vez de 2.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html#06-diagrama-1))

Una **condición de carrera** (*race condition*) es un error cuyo resultado depende del orden en que se intercalan los hilos. Es la clase de error más traicionera porque casi nunca se repite igual: el programa pasa mil pruebas y falla en producción un martes, y al intentar reproducirlo en el depurador, que cambia los tiempos, desaparece. Cada intercalación posible es un resultado posible: el laboratorio las recorre.

> **Laboratorio interactivo: Carrera visible: dos hilos incrementan un contador mil veces, intercala sus instrucciones paso a paso y encuentra el resultado incorrecto**
>
> Con «Uno entero y luego el otro» el contador termina en 2.000. Con «Alternar cada k instrucciones» y k = 2 termina en 1.000. Prueba k = 3 y mira por qué da bien. Elige «El peor caso posible» para ver el mínimo, 2. Corre 20 veces al azar y compara los resultados, y luego activa el cerrojo.
>
> Cada hilo hace `contador++` el número de veces que pides. Sin cerrojo, ese incremento son tres instrucciones (`lw`, `addi`, `sw`) y el resultado correcto es el doble de los incrementos. Con el cerrojo se agregan la toma y la liberación. Un paso en que un hilo gira esperando el cerrojo cuenta como instrucción, pero no avanza.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html#06-lab-1

Lo que muestra el laboratorio es sorprendente: el resultado va de 2.000 (correcto) a un mínimo de **2**. Se puede construir una intercalación en que un hilo lee 0 al principio, el otro hace 999 incrementos, el primero escribe 1, el segundo lee ese 1, el primero hace los otros 999 y el segundo escribe 2. De 2.000 incrementos, solo quedaron dos.

### Práctica (en la terminal): Corre el contador de dos hilos sin cerrojo y con cerrojo

Vas a guardar un programa de Python que hace lo mismo que el laboratorio, con una pausa entre leer y escribir para forzar el cambio de hilo, y a correrlo tres veces. Guárdalo como `carrera.py`. Solo lee y escribe una variable en memoria.

```
import threading
import time

contador = 0
cerrojo = threading.Lock()

def sumar(n, con_cerrojo):
    global contador
    for _ in range(n):
        if con_cerrojo:
            with cerrojo:
                valor = contador
                time.sleep(0)
                contador = valor + 1
        else:
            valor = contador
            time.sleep(0)
            contador = valor + 1

def correr(con_cerrojo, n=1000):
    global contador
    contador = 0
    hilos = [threading.Thread(target=sumar, args=(n, con_cerrojo)) for _ in range(2)]
    t0 = time.perf_counter()
    for h in hilos:
        h.start()
    for h in hilos:
        h.join()
    return contador, time.perf_counter() - t0

for _ in range(3):
    a, ta = correr(False)
    b, tb = correr(True)
    print(f"sin cerrojo: {a} ({ta*1000:.1f} ms)   con cerrojo: {b} ({tb*1000:.1f} ms)   esperado: 2000")
```

```
# Windows (PowerShell)
python carrera.py

# macOS y Linux
python3 carrera.py
```

**Qué observar:** que sin cerrojo el resultado es menor de 2.000 y cambia de una corrida a otra (en una prueba salió 1.280 y 1.000), y que con cerrojo siempre es 2.000, pero tarda más: los hilos se turnan. Sin el `time.sleep(0)`, CPython (la implementación estándar de Python) casi nunca muestra la carrera, porque su cerrojo global del intérprete (el GIL, *Global Interpreter Lock*) corta a los hilos solo en puntos concretos: el error sigue ahí, escondido, y aparece en otros lenguajes o en las versiones de Python sin GIL.

## El problema de la sección crítica: exclusión mutua, progreso y espera acotada

El trozo de código que toca un dato compartido y que no se puede intercalar con otro hilo se llama **sección crítica** (*critical section*). En el ejemplo, son las tres instrucciones del `contador++`. El problema es diseñar un protocolo para que los hilos las ejecuten **de uno en uno**. Cada hilo repite este ciclo: una **sección de entrada** (*entry section*) que pide permiso, la sección crítica, una **sección de salida** (*exit section*) que avisa, y el resto del código.

*Diagrama: **El ciclo de un hilo y los tres requisitos.** Cuatro cajas en ciclo: sección de entrada, sección crítica, sección de salida y resto del código. Debajo, los tres requisitos de una solución correcta: exclusión mutua, progreso y espera acotada.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html#06-diagrama-2))

Una solución es correcta si cumple tres requisitos:

1. **Exclusión mutua** (*mutual exclusion*): como máximo un hilo está dentro de la sección crítica.
2. **Progreso** (*progress*): si nadie está dentro y alguien quiere entrar, la decisión de quién entra la toman solo los que quieren entrar, y no se pospone para siempre. Un protocolo que deje a todos esperando a que otro avise falla aquí.
3. **Espera acotada** (*bounded waiting*): existe un límite de cuántas veces otros hilos pueden entrar antes que uno que lleva esperando. Sin él, un hilo puede sufrir **inanición** (*starvation*): esperar sin fin mientras otros pasan una y otra vez.

Cumplir el primero es fácil, ¡basta con que nadie entre nunca! Lo difícil es cumplir los tres sin suponer nada sobre la velocidad de los hilos ni sobre cuántos procesadores hay. La salida más ingenua, apagar las interrupciones mientras se está dentro, evita que el temporizador corte al hilo, y los núcleos monoprocesador lo hacían así por dentro. Pero no sirve en un sistema con varios núcleos (el otro núcleo sigue corriendo), y si un programa de usuario pudiera apagarlas, un error suyo congelaría la máquina entera.

## Soluciones solo con software: el algoritmo de Peterson y por qué falla en procesadores modernos

¿Se puede resolver con variables normales y nada más? Para dos hilos, sí: el matemático Theodorus Dekker lo hizo en los años sesenta, y en 1981 Gary Peterson publicó una versión de pocas líneas. Cada hilo `i` (con `j` el otro) usa dos variables compartidas: `flag[i]`, una bandera que dice «quiero entrar», y `turn`, que dice a quién le toca ceder.

```
flag[i] = true            // quiero entrar
turn = j                  // pero, si el otro también quiere, le cedo el turno
while (flag[j] && turn == j) ;     // espero mientras el otro quiera y sea su turno
    /* sección crítica */
flag[i] = false           // ya salí
```

La idea es cortés: «tú primero». Si solo uno quiere entrar, `flag[j]` es falso y pasa. Si los dos quieren, los dos escriben `turn`, y el que lo escribió **último** es el que cede, porque `turn` queda apuntando a él. Entra el otro. Cumple los tres requisitos para dos hilos: la exclusión mutua porque nunca pueden valer a la vez `turn == 0` y `turn == 1`, el progreso porque si el otro no quiere, `flag[j]` es falso, y la espera acotada porque, cuando uno sale, el otro entra antes de que el primero pueda volver a pasar.

*Diagrama: **Peterson y su punto débil.** Arriba, el código de cada hilo y las tres variables compartidas: `flag[0]`, `flag[1]` y `turn`. Abajo, el fallo con memoria reordenada: cada hilo guarda sus escrituras en un búfer y lee la bandera del otro antes de que llegue; los dos leen falso y entran juntos.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html#06-diagrama-3))

El problema aparece al llevarlo a un procesador real. Para el algoritmo, **el orden importa**: las escrituras a `flag[i]` y a `turn` deben ser visibles para el otro hilo antes de que este lea. Pero los procesadores modernos tienen **búferes de escritura** (*store buffers*): una escritura se queda en una cola privada del núcleo y llega a la memoria compartida un poco después, y mientras tanto el núcleo ya puede leer otras direcciones. En x86 (la familia de procesadores de Intel y AMD), una lectura puede adelantarse a una escritura anterior a otra dirección; en ARM (*Advanced RISC Machines*) y en RISC-V (*Reduced Instruction Set Computer Five*, el conjunto de instrucciones abierto del curso) se puede reordenar casi todo. Y los compiladores también reordenan. Con eso, los dos hilos pueden escribir su bandera, leer la del otro **antes** de que la escritura del otro llegue, ver `false` y entrar juntos.

> **Laboratorio interactivo: El algoritmo de Peterson animado, primero con memoria secuencial y luego con reordenamiento, y el momento en que falla**
>
> Con la memoria normal, avanza los hilos en el orden que quieras (o pulsa «Un paso al azar» muchas veces): nunca entran los dos. Activa el reordenamiento y pulsa «Guion que rompe Peterson»: los dos leen false y entran. Después reinicia y prueba a vaciar el búfer del hilo 0 antes de que lea el hilo 1.
>
> Cada hilo i ejecuta una sola vuelta de Peterson: pone su bandera, cede el turno al otro y espera mientras el otro quiere entrar y es su turno. Primero prueba con la memoria normal y elige quién avanza como quieras: nunca entrarán los dos. Luego activa el reordenamiento y pulsa «Guion que rompe Peterson».
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html#06-lab-2

Se puede arreglar con **barreras de memoria** (*memory fences*), instrucciones que prohíben reordenar a través de ellas, y con eso Peterson vuelve a funcionar. Pero lo importante es la lección: con memoria normal y reordenamientos, los algoritmos «solo con software» son frágiles, funcionan para dos hilos y se complican con más. Los sistemas reales usan otra cosa. Cómo se definen los reordenamientos que permite cada procesador, y cómo hablar de ellos con precisión (los **modelos de memoria**), está en [Computación paralela y GPU](https://aaramirez.github.io/computacion-paralela/temario.html).

## Ayuda del hardware: *test-and-set*, intercambio y *compare-and-swap*

La salida es que el hardware ofrezca una operación de **leer y escribir una dirección de memoria como un solo paso indivisible**: una **operación atómica** (*atomic operation*). Mientras se ejecuta, ningún otro núcleo puede meterse entre la lectura y la escritura. Las tres clásicas son:

- **Test-and-set**: escribe 1 en una variable y devuelve el valor que tenía antes.
- **Intercambio** (*swap*, `xchg` en los procesadores x86 de Intel y AMD): intercambia el contenido de un registro con el de una dirección de memoria.
- **Compare-and-swap** (*CAS*, comparar e intercambiar): «si la memoria vale lo que espero, ponle este valor nuevo; si no, no hagas nada, y dime si lo logré». Es la base de casi toda la programación sin cerrojos. En x86 es `lock cmpxchg`; en ARM, una pareja `ldxr`/`stxr` o la instrucción `cas`.

En RISC-V, el computador del curso las tiene dentro de la extensión «A» (*atomic*, atómica): `lr.w` y `sc.w` forman una pareja de lectura reservada y escritura condicionada, y las **AMO** (*Atomic Memory Operations*, operaciones atómicas de memoria) hacen el intercambio directamente. La que usa el curso es **`amoswap.w`**: lee la palabra de memoria, la guarda en el registro destino y escribe en memoria el valor de otro registro, todo como una sola operación. Con ella, un cerrojo cabe en tres instrucciones:

```
        li    t0, 1
espera: amoswap.w t1, t0, (a0)   # t1 = cerrojo; cerrojo = 1, sin que nadie se meta en medio
        bnez  t1, espera         # si t1 era 1, el cerrojo ya estaba tomado: reintenta
        ...                      # sección crítica
        amoswap.w x0, x0, (a0)   # cerrojo = 0: lo libera
```

Si el cerrojo valía 0, el intercambio devuelve 0 y deja 1: **lo tomaste**. Si valía 1, devuelve 1 y deja 1 (no cambió nada): lo tiene otro y hay que reintentar. Es exactamente el protocolo de «tomo la llave del baño si está colgada», pero con una sola operación indivisible para mirar y tomar. (La versión de la especificación agrega los bits `aq` y `rl`, de orden de memoria, para que las instrucciones de la sección crítica no se escapen por encima ni por debajo del cerrojo).

*Diagrama: **Un cerrojo con `amoswap.w`.** Cuatro pasos en orden entre dos hilos, cada uno con el valor del cerrojo antes, la instrucción atómica, qué pasa y el valor después. ① A toma el cerrojo (0 → 1). ② B intenta y ve 1: sigue girando. ③ A lo libera (→ 0). ④ B lo toma.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html#06-diagrama-4))

La operación **lee y escribe en un solo paso** gracias a la coherencia de la caché: el núcleo que ejecuta una AMO consigue la línea de caché en exclusiva y no la suelta hasta terminar. Por eso las atómicas cuestan más que una escritura común, y por eso no deben usarse sin necesidad (el protocolo de coherencia está en el [capítulo de Arquitectura sobre la caché](https://aaramirez.github.io/arquitectura-del-computador/12-la-cache.html) y el de [muchos núcleos](https://aaramirez.github.io/arquitectura-del-computador/14-multinucleo-y-energia.html)).

## Cerrojos de espera activa (*spinlocks*) frente a cerrojos que duermen

El cerrojo de arriba es un **cerrojo de espera activa** (*spinlock*): el hilo que no lo consigue **gira** en un ciclo, preguntando y preguntando, y gasta CPU (*Central Processing Unit*, unidad central de procesamiento) mientras espera. Es perfecto cuando la sección crítica es cortísima (unas pocas instrucciones) y no hay manera de que el hilo que tiene el cerrojo se duerma. Es lo que el propio núcleo usa para proteger sus estructuras, como la cola de listos del capítulo anterior, en las que además se apagan las interrupciones mientras se tiene el cerrojo.

En un programa de usuario, girar es un desperdicio: si el hilo que tiene el cerrojo fue sacado de la CPU por el planificador, el que gira malgasta todo su cuanto sin que el otro pueda avanzar. Para eso están los **cerrojos que duermen** (*sleeping locks*, *mutex*, de *mutual exclusion*): si no se consigue el cerrojo, el hilo se **bloquea**, sale de la cola de listos y el núcleo lo despierta cuando el cerrojo se libera. Cuesta más, porque dormir y despertar implican llamadas al sistema y cambios de contexto, pero la CPU queda libre para quien pueda usarla.

La regla práctica: **gira si lo que vas a esperar es menos que lo que cuesta dormir** (unos microsegundos), y duerme si es más. Los cerrojos reales son **híbridos**: giran unas pocas veces y, si no consiguen entrar, duermen.

## El *futex* de Linux: rápido cuando no hay disputa

Un mutex ideal tendría estas dos propiedades: **sin disputa**, que cueste una sola instrucción atómica y nada de núcleo; **con disputa**, que duerma de verdad. El **futex** (*fast user-space mutex*, mutex rápido de espacio de usuario), de Linux (2002), lo logra repartiendo el trabajo. El cerrojo es una simple palabra en la memoria del programa. Tomarlo y soltarlo se hace **en espacio de usuario** con una instrucción atómica: si funciona, no se llama al núcleo. Solo si hay disputa, el hilo llama a `futex(FUTEX_WAIT)` con la dirección de la palabra y el valor que cree que tiene: el núcleo comprueba que **sigue valiendo eso**, para no dormirse tras un despertar perdido, y lo duerme. Al soltar, si había alguien esperando, el hilo llama a `futex(FUTEX_WAKE)`.

*Diagrama: **Un futex con disputa.** Cuatro participantes: el hilo A, la palabra del cerrojo, el núcleo y el hilo B. ① A toma el cerrojo con una instrucción atómica, sin llamada al sistema. ② B intenta tomarlo y falla. ③ B llama a `futex_esperar`. ④ El núcleo comprueba que el valor sigue en 1 y duerme a B. ⑤ A pone 0. ⑥ A llama a `futex_despertar`. ⑦ El núcleo despierta a B. ⑧ B reintenta y lo toma. A la derecha: sin disputa, cero llamadas al sistema; con disputa, dos.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html#06-diagrama-5))

Es una de las ideas más reutilizadas del sistema operativo: `pthread_mutex_t` (de la interfaz POSIX (*Portable Operating System Interface*), la estándar de Unix), los `Mutex` de C++, Rust y Go y, en el fondo, el `threading.Lock` de Python en Linux (a través de los semáforos POSIX de la biblioteca C) se construyen sobre el futex o algo equivalente (en Windows, `WaitOnAddress` y `WakeByAddressSingle`; en macOS, `os_unfair_lock` y las llamadas `ulock`).

### El sistema de juguete gana sus cerrojos

El sistema de juguete recibe sus **cerrojos** en dos capas. La de espera activa es el ciclo `amoswap.w` de arriba, y el núcleo la usa para proteger su cola de listos y su tabla de procesos. Para los programas de usuario, el núcleo agrega dos llamadas al sistema con la forma del futex: **`futex_esperar`**, la número 11 (`a0` = dirección de la palabra, `a1` = valor esperado: si la palabra todavía lo tiene, el proceso se bloquea en la cola de esa dirección) y **`futex_despertar`**, la número 12 (`a0` = dirección, `a1` = cuántos despertar). Con ellas, la biblioteca del juguete escribe su mutex en pocas líneas: `amoswap.w` primero, y solo si falla, `ecall` con `a7` = 11.

*Diagrama: **Las capas de un cerrojo.** De arriba abajo: tu programa, la biblioteca del lenguaje, el núcleo con el futex, el cerrojo de espera activa y el hardware con la instrucción atómica. Cada capa usa la de abajo; solo la del núcleo se despierta cuando dos hilos se disputan el cerrojo.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html#06-diagrama-6))

## Cuánto cuesta un cerrojo y cuándo usar operaciones atómicas (los modelos de memoria a fondo están en Computación paralela y GPU)

Un cerrojo sin disputa es barato, del orden de decenas de nanosegundos: una o dos operaciones atómicas. Con disputa, el costo se dispara por tres motivos:

- **La línea de caché viaja.** Cada núcleo que toma el cerrojo necesita la línea en exclusiva, y esa línea pasa de caché en caché cada vez, a cientos de ciclos por salto.
- **Dormir y despertar son llamadas al sistema.** Un `futex_esperar` más el cambio de contexto cuesta microsegundos, miles de veces más que la propia atómica.
- **Se serializa.** Mientras uno está dentro, los demás esperan: con un 10 % del trabajo dentro de la sección crítica, ni con mil núcleos se acelera más de diez veces (es la ley de Amdahl).

Cuando lo protegido es **un solo dato simple**, como el contador del capítulo, el cerrojo es excesivo: la operación atómica `fetch_add` hace el `contador++` entero en una sola instrucción indivisible (`lock xadd` en x86, `amoadd.w` en RISC-V), sin dormir nunca. Si hay mucha disputa, es mejor que cada hilo cuente en un contador **propio** y se sumen al final; si hay que proteger varios datos que cambian juntos, hace falta un cerrojo. Los cerrojos también traen sus propios problemas: olvidar liberarlos, tomarlos en un orden distinto (la causa de los **interbloqueos** o *deadlocks*, dos hilos que se esperan para siempre: [capítulo 8](https://aaramirez.github.io/sistemas-operativos/08-interbloqueos.html)) y mantenerlos mientras se hace E/S (entrada y salida) lenta.

> **Un caso real.** Cuando Linux aprendió a usar varios procesadores, en la versión 2.0 (1996), el núcleo estaba escrito para uno solo. La solución rápida fue un único cerrojo gigante, el *Big Kernel Lock*: solo un procesador podía estar dentro del núcleo a la vez. Funcionó, pero era el caso extremo de un cerrojo mal ubicado: uno enorme, en el que todos hacían cola. Fue necesario reemplazarlo poco a poco por cerrojos pequeños, cada uno para su estructura, y la última pieza se retiró en la versión 2.6.39, en 2011: quince años de trabajo para quitar un solo cerrojo.

## La idea clave

Una **condición de carrera** ocurre cuando varios hilos tocan un dato compartido y el resultado depende de cómo se intercalan: `contador++` son tres instrucciones y el planificador puede cortarlas, así que 2.000 incrementos pueden terminar en 2. El **problema de la sección crítica** pide **exclusión mutua**, **progreso** y **espera acotada**. Los algoritmos solo con software, como **Peterson**, funcionan en teoría y fallan en procesadores con reordenamiento de memoria. La solución real es una **instrucción atómica** del hardware (`amoswap.w`, *test-and-set* o *compare-and-swap*), sobre la que se construyen los **spinlocks**, que giran, y los mutex, que duermen, mediante el **futex**, que solo entra al núcleo cuando hay disputa. La exclusión mutua necesita una instrucción atómica del hardware; todo cerrojo se construye sobre ella.

## Pruébate

### Pruébate

- **¿Por qué `contador++` puede perder incrementos aunque sea una sola línea de código?**
  Respuesta: Porque se traduce en tres instrucciones (leer, sumar, escribir) y el planificador puede cortar al hilo entre ellas: si el otro hilo escribe en medio, el primero escribirá encima un valor calculado con un dato viejo.
- **Dos hilos hacen 1.000 incrementos cada uno sin cerrojo. ¿Cuál es el resultado correcto y cuál es el mínimo posible?**
  Respuesta: El correcto es 2.000. El mínimo teórico es 2: un hilo lee 0 al principio, el otro hace 999 incrementos, el primero escribe 1, el segundo lee ese 1, el primero termina sus otros 999 y el segundo escribe 2.
- **¿Qué tres requisitos debe cumplir una solución al problema de la sección crítica?**
  Respuesta: Exclusión mutua (a lo sumo un hilo dentro), progreso (si nadie está dentro y alguien quiere entrar, la decisión no se pospone para siempre) y espera acotada (un límite de cuántas veces otros pueden entrar antes que uno que espera).
- **¿Por qué falla Peterson en un procesador moderno aunque sea correcto en teoría?**
  Respuesta: Porque supone que las escrituras a `flag` y a `turn` son visibles para el otro hilo en el orden en que se hacen; con búferes de escritura y reordenamientos, un hilo puede leer la bandera del otro antes de que la escritura de este llegue, ver `false` y entrar a la vez.
- **¿Qué ventaja tiene el futex sobre un mutex que siempre llama al núcleo?**
  Respuesta: Sin disputa, tomar y soltar el cerrojo es solo una instrucción atómica en espacio de usuario, sin llamada al sistema. El núcleo interviene únicamente cuando hay que dormir o despertar a alguien.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una barrera de memoria (*memory fence*) y qué diferencia hay entre una de adquisición y una de liberación?
   Pista: busca «acquire release semantics memory ordering C++ std::memory_order».
2. ¿Qué es el problema ABA (así llamado por los valores A, B, A que ve la memoria) en una operación compare-and-swap?
   Pista: busca «ABA problem compare-and-swap lock-free stack».
3. ¿Cómo funcionan los cerrojos *ticket* y los de cola MCS (por sus autores, Mellor-Crummey y Scott), y qué problema de los spinlocks resuelven?
   Pista: busca «ticket lock MCS lock fairness cache line».
4. ¿Qué es la memoria transaccional por hardware, como TSX (*Transactional Synchronization Extensions*) de Intel, y por qué se desactivó en varios procesadores?
   Pista: busca «Intel TSX transactional memory lock elision».
5. ¿Qué hace `PTHREAD_MUTEX_ADAPTIVE_NP`? ¿Cómo decide glibc cuántas vueltas girar antes de dormir?
   Pista: busca «glibc adaptive mutex spin count».

## Para saber más

### Para saber más

- [Operating Systems: Three Easy Pieces, «Locks»](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-locks.pdf) · de la carrera al spinlock y al futex, con el mismo enfoque de este capítulo, en inglés
- [Ulrich Drepper, «Futexes Are Tricky»](https://www.akkadia.org/drepper/futex.pdf) · el artículo clásico del futex, con sus errores típicos, en inglés
- [futex(2), página del manual de Linux](https://man7.org/linux/man-pages/man2/futex.2.html) · la llamada al sistema, sus operaciones y su contrato, en inglés
- [Especificaciones ratificadas de RISC-V](https://riscv.org/specifications/ratified/) · el volumen I, extensión «A», define lr/sc y las operaciones atómicas AMO, en inglés

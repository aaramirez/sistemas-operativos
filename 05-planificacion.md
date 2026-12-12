---
titulo: "Planificación de la CPU"
curso: "Sistemas operativos"
posicion: "Capítulo 05 de 14"
url: https://aaramirez.github.io/sistemas-operativos/05-planificacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Planificación de la CPU

*Tu equipo tiene decenas de procesos y unos pocos núcleos. Cada pocos milisegundos el núcleo decide quién corre ahora, y esa decisión lo cambia todo: si el cursor responde al instante, si un cálculo largo termina hoy o mañana, si alguien se queda esperando para siempre. Este capítulo reparte cinco procesos de juguete con seis políticas distintas y mide quién gana y quién pierde en cada una.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-operativos/05-planificacion.html.

El material de Computación está en proceso de curado: puede tener errores.

## Qué se mide: tiempo de retorno, de espera, de respuesta, rendimiento y equidad

Hasta el capítulo anterior, cada proceso o hilo parecía tener un procesador para él solo. No es así: hay muchos más hilos listos que núcleos. Cuando uno termina su turno, otro tiene que ocupar su lugar, y quien lo decide es el **planificador** (*scheduler*), la parte del núcleo que elige, de entre los procesos **listos** (*ready*), cuál usa la CPU (*Central Processing Unit*, unidad central de procesamiento). Ya viste en el [capítulo 3](https://aaramirez.github.io/sistemas-operativos/03-procesos.html) que un proceso listo espera en una cola; aquí se decide en qué orden sale de ella.

> **Imagínalo así.** Piensa en la caja única de una tienda pequeña. Quien atiende tiene que decidir a quién cobra primero: ¿a quien llegó antes?, ¿a quien lleva una sola barra de pan?, ¿a quien tiene prisa? Cualquier regla que elija favorece a alguien y hace esperar a otro. Un planificador es esa regla, repetida mil veces por segundo, sin poder preguntarle a nadie.

Para comparar reglas hacen falta medidas. Un proceso alterna **ráfagas de CPU** (*CPU bursts*), en las que calcula, con esperas de **E/S** (*I/O*, entrada y salida), en las que no usa el procesador. Para simplificar, en este capítulo cada proceso es una sola ráfaga: llega, usa la CPU un tiempo fijo y termina. Con eso se definen las cinco medidas del capítulo:

- **Tiempo de retorno** (*turnaround time*): desde que el proceso llega hasta que termina. Es lo que siente quien lanzó un trabajo largo.
- **Tiempo de espera** (*waiting time*): el tiempo que pasó listo sin correr. Es el retorno menos la ráfaga.
- **Tiempo de respuesta** (*response time*): desde que llega hasta la primera vez que corre. Es lo que siente quien teclea y espera ver una letra.
- **Rendimiento** (*throughput*): cuántos procesos terminan por unidad de tiempo.
- **Equidad** (*fairness*): que nadie se quede esperando mucho más de lo que le toca, y que nadie se muera de hambre.

Ninguna política gana en todo. Y eso se ve mejor con números, así que el capítulo usa una sola carga, la misma para todas las políticas. Son cinco procesos de juguete, con tiempos en milisegundos (ms) y la prioridad 1 como la más alta:

| Proceso | Llega en | Ráfaga | Prioridad |
|---|---|---|---|
| A | 0 | 8 | 3 |
| B | 1 | 4 | 1 |
| C | 2 | 9 | 4 |
| D | 3 | 5 | 2 |
| E | 4 | 2 | 5 |

En total son 28 ms de trabajo: si la CPU nunca se queda ociosa, el último proceso termina en el milisegundo 28 con cualquier política. Lo que cambia es el orden, y el orden reparte la espera. El **diagrama de Gantt** (*Gantt chart*) es una barra de tiempo en la que cada tramo muestra quién usó la CPU: es la figura de todo el capítulo.

## FCFS y el efecto convoy

La regla más simple es **FCFS** (*First-Come, First-Served*, primero en llegar, primero en ser atendido): una cola, sin expropiar. El que llega espera su turno y, cuando corre, corre hasta terminar.

*Diagrama: **La misma carga, tres políticas.** Arriba, los cinco procesos con su llegada, su ráfaga y su prioridad. Debajo, tres diagramas de Gantt con el mismo eje de tiempo, de 0 a 28 ms: FCFS (A, B, C, D, E en el orden de llegada), SJF (A, E, B, D, C) y SRTF (A parte en el milisegundo 1 y reanuda en el 12). Bajo cada barra están los tres promedios: retorno, espera y respuesta.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/05-planificacion.html#05-diagrama-1))

Con la carga del capítulo, FCFS da A de 0 a 8, B de 8 a 12, C de 12 a 21, D de 21 a 26 y E de 26 a 28. Los promedios son de 17,0 ms de retorno, 11,4 ms de espera y 11,4 ms de respuesta (en FCFS, un proceso espera lo mismo que tarda en responder, porque cuando empieza ya no se detiene). Es justa en el orden de llegada, simple de programar y mala si hay una ráfaga larga delante.

Esa es la trampa del **efecto convoy** (*convoy effect*): un proceso largo que ocupa la CPU hace esperar a una fila de procesos cortos, como un camión lento en una carretera de un carril. Si en lugar de A de 8 ms, el primero en llegar fuera de 24 ms y los otros cuatro, de 2, 2, 1 y 3 ms, FCFS daría una espera promedio de 19,4 ms entre los cinco, mientras que SRTF la deja en 2,4 ms.

> **Laboratorio interactivo: Simulador de planificación: carga procesos con su llegada y su ráfaga, elige el algoritmo y mira el diagrama de Gantt y los tiempos promedio**
>
> Elige FCFS y la carga A–E: debes ver los promedios de 17,0, 11,4 y 11,4 ms. Cambia la ráfaga de A de 8 a 30 y mira cómo crece la espera de todos. Pulsa «Probar el efecto convoy» y compara FCFS con SRTF. Después edita llegadas, ráfagas y prioridades a tu gusto: el simulador te dice cuál política gana en espera y cuál en respuesta.
>
> Todo se mide en milisegundos enteros. En Round Robin, el proceso que llega entra a la cola antes que el que acaba de agotar su cuanto. Prueba cambiar una ráfaga o una llegada y fíjate qué política cambia más.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/05-planificacion.html#05-lab-1

## SJF y SRTF: la menor espera, imposibles sin adivinar el futuro

Si se pudiera elegir, convendría atender primero al más corto. Es la regla de **SJF** (*Shortest Job First*, el trabajo más corto primero), sin expropiar: cuando la CPU queda libre, entra el listo con la ráfaga más corta. Con la carga del capítulo: A (el único que hay en el milisegundo 0) corre de 0 a 8; luego, de los cuatro que ya llegaron, E (2 ms), B (4), D (5) y C (9) en ese orden. Los promedios bajan a 13,8 ms de retorno y 8,2 ms de espera.

La versión que expropia se llama **SRTF** (*Shortest Remaining Time First*, el menor tiempo restante primero): cada vez que llega un proceso, se compara lo que le falta al que corre con la ráfaga del recién llegado, y gana el menor. Aquí B llega en el milisegundo 1 con 4 ms y A todavía debe 7: A cede, B corre de 1 a 5, y A solo vuelve cuando nadie más corto lo supera, de 12 a 19. Los promedios son los mejores del capítulo: 12,2 ms de retorno, 6,6 de espera y 4,4 de respuesta.

SJF es **óptimo** (*optimal*) para el tiempo de espera promedio cuando todos los procesos llegan a la vez: no existe un orden que lo deje más bajo. Con llegadas escalonadas, como en esta carga, ya no lo es, porque no puede quitarle la CPU a A: SJF da 8,2 ms de espera y SRTF, 6,6, que es el mínimo posible. La demostración es la intuición de la caja de la tienda: dejar pasar a quien lleva una barra antes que a quien lleva un carrito lleno ahorra más espera total que la que cuesta. Pero tienen dos problemas:

1. **Hay que conocer la ráfaga** antes de que ocurra, y nadie la sabe. Los sistemas reales la estiman con un **promedio exponencial** de las ráfagas anteriores: la predicción siguiente es τ(n+1) = α · t(n) + (1 − α) · τ(n), donde t(n) es la ráfaga que acaba de medirse y α pesa cuánto se confía en lo último que ocurrió.
2. **Los largos pueden esperar sin fin** (*starvation*, inanición): si siguen llegando procesos cortos, uno largo nunca corre. En la carga del capítulo, C, el de 9 ms, corre al final en SJF y en SRTF.

## Round Robin y el tamaño del cuanto

Para que nadie espere sin fin y para que todos respondan pronto, está **Round Robin** (*RR*, turno rotatorio): cada proceso corre como máximo un **cuanto** o **quantum** (*time slice*, rebanada de tiempo), y si no termina, vuelve al final de la cola. Lo que fuerza el cambio es el temporizador: cuando el cuanto se agota, llega una interrupción del reloj, el núcleo guarda al proceso y pasa al siguiente (la interrupción y el cambio de modo son las del [capítulo de Arquitectura sobre interrupciones y privilegios](https://aaramirez.github.io/arquitectura-del-computador/13-interrupciones-y-privilegios.html)).

*Diagrama: **Un cuanto que se agota, paso a paso.** Cuatro participantes: el proceso A en modo usuario, el temporizador, el núcleo con su planificador y el proceso B. ① A calcula. ② El temporizador interrumpe cuando se acaba el cuanto de A. ③ El núcleo guarda los registros de A en su bloque de control. ④ El planificador pone a A al final de la cola de listos y elige a B. ⑤ El núcleo restaura los registros de B y su tabla de páginas. ⑥ Una instrucción de regreso devuelve el control a B, en modo usuario. A la derecha, las tres fases: entrada, decisión y cambio, y salida.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/05-planificacion.html#05-diagrama-2))

Un detalle de la cola: si un proceso llega justo cuando otro agota su cuanto, quien llega entra a la cola **antes**. Con esa regla y un cuanto de 2 ms, la carga del capítulo da este orden: A 0–2, B 2–4, C 4–6, A 6–8, D 8–10, E 10–12, B 12–14, C 14–16, A 16–18, D 18–20, C 20–22, A 22–24, D 24–25 y C 25–28. Son 13 cambios de proceso. La respuesta promedio es de 2,8 ms, mucho mejor que los 11,4 de FCFS, y el retorno promedio sube a 18,6 ms, el peor del capítulo.

*Diagrama: **Round Robin con tres cuantos.** Tres diagramas de Gantt de la misma carga. Con cuanto de 1 ms, la barra se parte en 28 tajadas y hay 25 cambios de proceso; la respuesta promedio es de 1,2 ms. Con 2 ms hay 13 cambios y 2,8 ms de respuesta. Con 4 ms hay 8 cambios y 6,0 ms. En los tres el retorno promedio es de 18,6 ms y la espera, de 13,0 ms.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/05-planificacion.html#05-diagrama-3))

El tamaño del cuanto es el dilema de Round Robin. Cada cambio de proceso cuesta: se guardan y restauran registros, se cambia la tabla de páginas y se enfría la caché (los costos están en el capítulo de [Memoria virtual](https://aaramirez.github.io/sistemas-operativos/09-memoria-virtual.html) y en el de [Arquitectura sobre la caché](https://aaramirez.github.io/arquitectura-del-computador/12-la-cache.html)). Con un cuanto muy corto, la CPU se va en cambiar de proceso; con uno muy largo, Round Robin se vuelve FCFS: con un cuanto de 9 ms o más, ninguna ráfaga de la carga se parte y se obtiene exactamente FCFS. Los sistemas reales eligen cuantos de unos pocos milisegundos a unas decenas, de modo que el costo del cambio, de microsegundos, quede por debajo de una fracción pequeña del cuanto.

Hay una sorpresa con esta carga: el retorno de Round Robin es 18,6 ms con cuantos de 1, 2 y 4, pero con un cuanto de 3 ms sube a 20,2 y con uno de 5 baja a 18,2. No existe una relación simple entre el cuanto y el retorno. Lo que sí es predecible es la respuesta, que crece con el cuanto (1,2; 2,8; 6,0 ms), y la cantidad de cambios, que baja (25, 13, 8).

> **Laboratorio interactivo: Mueve el cuanto de Round Robin de 1 a 100 ms y mira cómo cambian la respuesta y el costo de los cambios de contexto**
>
> Mueve el cuanto con la barra y mira el diagrama de Gantt, el número de cambios y la respuesta promedio. Sube el costo de cada cambio de contexto y mira qué fracción de la CPU se pierde con un cuanto de 1 ms. Busca el cuanto a partir del cual Round Robin da lo mismo que FCFS.
>
> Carga A–E del curso (28 ms de trabajo). El costo del cambio se suma aparte de los promedios, para ver el precio sin mover las demás cifras. En la gráfica, la línea azul es la respuesta promedio y la roja, la CPU perdida; las dos comparten la escala de la izquierda en ms y de la derecha en %.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/05-planificacion.html#05-lab-2

### El sistema de juguete gana su planificador

El sistema de juguete del curso ya tiene procesos e hilos. Ahora recibe una **cola de listos** y un planificador **Round Robin con cuanto de 2 ms**. El temporizador del computador del curso interrumpe cada milisegundo; el manejador descuenta del cuanto del proceso en ejecución, y cuando llega a cero llama al planificador, que guarda los registros en el TCB (*Thread Control Block*, bloque de control del hilo, desde el [capítulo 4](https://aaramirez.github.io/sistemas-operativos/04-hilos.html)), mueve el proceso al final de la cola y restaura los del siguiente. Un proceso también puede ceder voluntariamente con la llamada **`yield`**, la número 10 de su tabla: pasa al final de la cola sin esperar a que el temporizador lo obligue. Con esto, `init`, `consola` y `lista` comparten la CPU y, aunque `lista` solo suma cinco números, la consola sigue respondiendo.

## Prioridades, inanición y envejecimiento

A veces no todos los procesos valen lo mismo: el que atiende el teclado importa más que el que reindexa archivos. Con **prioridades** (*priorities*), cada proceso lleva un número y la CPU es del listo más importante (en este capítulo, siguiendo la costumbre de Unix, un número **menor** es más urgente: la prioridad 1 es la más alta). Puede ser sin expropiar, o con expropiación, en cuyo caso un recién llegado más urgente le quita la CPU al que corre.

*Diagrama: **Prioridades con y sin expropiación.** Dos diagramas de Gantt con la prioridad de cada proceso (A 3, B 1, C 4, D 2, E 5). Sin expropiación: A corre de 0 a 8 aunque B, más urgente, llegue en el 1; luego B, D, C y E. Con expropiación: B le quita la CPU a A en el milisegundo 1 y, cuando B termina, D, más urgente que A, corre antes que él. E, la menos urgente, corre al final en los dos casos.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/05-planificacion.html#05-diagrama-4))

Con la carga del capítulo, sin expropiar: A 0–8, B 8–12, D 12–17, C 17–26 y E 26–28, con 16,2 ms de retorno y 10,6 de espera. Con expropiación: A 0–1, B 1–5, D 5–10, A 10–17, C 17–26 y E 26–28, con 15,2 y 9,6 ms, y una respuesta de 7,8 ms. SJF es en realidad un caso particular de prioridades: la prioridad es la duración de la ráfaga.

El problema es el mismo de SJF: la **inanición** (*starvation*), un proceso de baja prioridad que nunca corre porque siempre hay uno más urgente. E tuvo suerte aquí porque la carga es finita; en un sistema real, con procesos llegando sin parar, esperaría para siempre. El remedio es el **envejecimiento** (*aging*): cada cierto tiempo de espera, el núcleo le sube un punto de prioridad al proceso. Si E espera lo suficiente, termina siendo el más urgente y corre.

## La cola multinivel con retroalimentación (MLFQ): aprender del comportamiento del proceso

SJF necesita conocer el futuro; Round Robin trata igual al que teclea y al que calcula. La **cola multinivel con retroalimentación** (*Multi-Level Feedback Queue*, **MLFQ**), inventada en el sistema CTSS (*Compatible Time-Sharing System*) del MIT en los años sesenta y descrita con claridad en el libro de Arpaci-Dusseau, aprende de lo que ve. Sus reglas, en versión corta:

1. Hay varias colas con prioridades distintas. El planificador siempre elige de la cola más alta que tenga un proceso listo, y dentro de cada cola reparte con Round Robin.
2. Un proceso nuevo entra en la cola más alta.
3. Si un proceso **agota su cuanto**, baja a la cola siguiente: parece un proceso de cálculo.
4. Si **se bloquea antes de agotarlo** (esperando una tecla, un disco), se queda donde está: parece un proceso interactivo.
5. Cada cierto tiempo, el **refuerzo de prioridad** (*priority boost*) devuelve a todos a la cola más alta.

*Diagrama: **MLFQ con tres colas.** Q0 tiene cuanto de 2 ms, Q1 de 4 ms y Q2 de 8 ms. Un proceso nuevo entra en Q0; una flecha baja a la cola siguiente cuando agota el cuanto, otra lo deja en su cola si se bloquea antes, y una flecha punteada devuelve todos a Q0 en el refuerzo. El planificador elige siempre de la cola más alta con procesos listos.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/05-planificacion.html#05-diagrama-5))

La belleza de estas reglas es que el proceso interactivo nunca avisa que lo es, pero se porta como tal y por eso se queda arriba, y el de cálculo se hunde hasta Q2, donde corre cuando nadie más quiere la CPU. Las dos últimas reglas existen por los problemas que traen las anteriores. Sin el refuerzo, un proceso de cálculo en Q2 sufre inanición si hay suficientes interactivos; con él, tiene su turno aunque sea breve. Y un proceso **tramposo** puede pedir una E/S justo antes de agotar el cuanto, una y otra vez, para quedarse siempre en Q0 con casi toda la CPU; la defensa es contar el tiempo total que lleva en una cola, se bloquee o no, y bajarlo cuando suma un cuanto.

> **Laboratorio interactivo: MLFQ en acción: un proceso interactivo y uno de cálculo compiten, y mira cómo el planificador los separa**
>
> Con los valores iniciales, un proceso interactivo (1 ms de CPU y 3 de espera) compite con uno de cálculo: mira cómo uno se queda en Q0 y el otro baja a Q2. Sube a cuatro interactivos y observa cómo el de cálculo casi no corre; activa el refuerzo y míralo volver a Q0. Agrega el tramposo y luego la regla anti-trampa.
>
> Tres colas con cuantos de 2, 4 y 8 ms. Todo proceso nace en Q0; al agotar el cuanto baja una cola, y al bloquearse antes se queda. Un borde naranja marca el instante del refuerzo, cuando todos vuelven a Q0. El interactivo y el de cálculo del capítulo son los dos primeros renglones.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-operativos/05-planificacion.html#05-lab-3

Con cuatro interactivos y sin refuerzo, el proceso de cálculo recibe 2 de los 80 ms del laboratorio, un 2,5 %; con un refuerzo cada 20 ms recibe 8 ms, un 10 %. Con un interactivo y un tramposo, sin la regla el tramposo recibe 39 de los 80 ms (49 %) y el de cálculo, 21 (26 %); con la regla, el tramposo baja a 30 ms y el de cálculo sube a 36 (45 %). La regla tiene un costo: castiga también al interactivo honesto, que gasta 2 ms en total y baja de cola hasta el próximo refuerzo (de 20 a 14 ms de CPU en este caso).

## Planificadores reales: CFS y EEVDF en Linux, prioridades dinámicas en Windows

Los sistemas reales mezclan las ideas anteriores. Linux distingue clases de planificación (*scheduling classes*): `SCHED_OTHER`, la normal, para casi todo; `SCHED_FIFO` y `SCHED_RR`, de **tiempo real** (*real time*: el sistema se compromete a atender cada tarea dentro de un plazo) con prioridades fijas; y `SCHED_DEADLINE`, que reserva tiempo con plazos. Para los procesos normales, de 2007 a 2023 usó **CFS** (*Completely Fair Scheduler*, planificador completamente justo), de Ingo Molnár, que dejó de pensar en colas y cuantos fijos. Su idea es llevar la cuenta del **tiempo virtual de ejecución** (`vruntime`) de cada tarea y correr siempre la que menos haya gastado. Las tareas viven en un árbol ordenado por `vruntime` y la de más a la izquierda es la siguiente.

La prioridad entra por el **nice** (*nice value*, «amabilidad»: cuanto más alto, más le cede el proceso a los demás), un valor de −20 a 19 que se traduce en un **peso**: nice 0 pesa 1024 y nice 19, 15. El `vruntime` de una tarea crece como el tiempo real multiplicado por 1024 y dividido por su peso: la de nice 19 avanza unas 68 veces más rápido que la de nice 0, y por eso se le da turno muy pocas veces. Es lo que verás en la práctica de abajo.

*Diagrama: **CFS: corre el que menos tiempo virtual ha gastado.** Cuatro tareas con su `vruntime`: B es la menor y corre ahora, seguida de C y A. D tiene nice 19, con un peso de 15 frente a 1024, de modo que su `vruntime` crece mucho más deprisa y recibe muy poca CPU. Al terminar su turno, la tarea vuelve a ocupar su lugar según el nuevo valor.* ([ver el diagrama](https://aaramirez.github.io/sistemas-operativos/05-planificacion.html#05-diagrama-6))

### Práctica (en la terminal): Lanza dos cálculos largos con distinta prioridad y mira cuánta CPU recibe cada uno

Vas a crear dos procesos que no hacen más que girar en un ciclo, los fuerzas a competir por el mismo núcleo y comparas cuánto tiempo de CPU acumula cada uno en cinco segundos. Los comandos solo tocan los procesos que lanzas tú; al final los detienes.

```
# Windows (PowerShell)
$a = Start-Process powershell -ArgumentList '-NoProfile','-Command','while($true){}' -PassThru -WindowStyle Hidden
$b = Start-Process powershell -ArgumentList '-NoProfile','-Command','while($true){}' -PassThru -WindowStyle Hidden
$a.ProcessorAffinity = 1; $b.ProcessorAffinity = 1; $b.PriorityClass = 'Idle'
Start-Sleep 5
Get-Process -Id $a.Id,$b.Id | Select-Object Id,PriorityClass,TotalProcessorTime
Stop-Process -Id $a.Id,$b.Id

# macOS
for i in $(seq $(sysctl -n hw.ncpu)); do nice -n 0 yes > /dev/null & done
nice -n 19 yes > /dev/null &
sleep 5
ps -o pid,nice,pcpu,time,command -p "$(jobs -p | paste -sd, -)"
kill $(jobs -p)

# Linux
taskset -c 0 nice -n 0 sh -c 'while :; do :; done' &
taskset -c 0 nice -n 19 sh -c 'while :; do :; done' &
sleep 5
ps -o pid,ni,pcpu,time,cmd -p "$(jobs -p | paste -sd, -)"
kill $(jobs -p)
```

1. Compara el tiempo de CPU (`TotalProcessorTime` en Windows, `TIME` en macOS y Linux) de los dos procesos.
2. En otra terminal, mira `top` (o el Administrador de tareas en Windows) mientras corren, y repítelo con solo uno de los dos procesos.

**Qué observar:** que el proceso de prioridad normal se queda con casi todo el núcleo y el de prioridad baja recibe migajas, pero no cero: en Linux, `nice 19` recibe alrededor del 1,4 % frente a `nice 0` (los pesos de arriba son 15 contra 1024). Y que con un solo proceso, la prioridad no importa: recibe el 100 % de todos modos.

Desde Linux 6.6, en 2023, CFS fue reemplazado por **EEVDF** (*Earliest Eligible Virtual Deadline First*, primero el de plazo virtual más temprano entre los elegibles), basado en un artículo de 1995. Cada tarea recibe una parte justa y, además, un **plazo virtual** proporcional a su rebanada de tiempo (en versiones posteriores, una tarea puede pedir su propia rebanada): las tareas con rebanadas cortas, como las interactivas, tienen plazos cercanos y corren antes, sin que haya que adivinar nada con heurísticas. La idea es la misma, la justicia en tiempo virtual, pero con una noción explícita de latencia.

Windows usa un esquema de prioridades más parecido a MLFQ: 32 niveles, del 0 al 31, donde 16 a 31 son de tiempo real y 1 a 15 son «dinámicas». Una **prioridad dinámica** significa que el núcleo la sube temporalmente cuando un hilo termina una E/S o cuando su ventana pasa a primer plano, y la baja de a poco mientras consume cuantos. Dentro de cada nivel, reparte con Round Robin. El Administrador de tareas muestra la «clase de prioridad» que tú puedes cambiar, y el núcleo hace el resto.

> **Un caso real.** El planificador «O(1)» de Linux, de 2003, se basaba en prioridades y en heurísticas para adivinar qué programas eran interactivos. En 2007 lo reemplazó CFS, después de una discusión pública sobre por qué el escritorio se sentía lento bajo carga. Dieciséis años después, en 2023, CFS cedió su lugar a EEVDF, que maneja mejor la latencia de las tareas interactivas sin tantas heurísticas. La lección es que no hay planificador definitivo: cambia con las cargas de trabajo.

## Varios núcleos: afinidad, colas por núcleo y balanceo de carga (el tiempo real estricto está en Sistemas embebidos e IoT)

Con varios núcleos aparece una pregunta nueva: ¿una sola cola de listos para todos o una por núcleo? Una cola global es la más justa pero es un cuello de botella, porque todos los núcleos pelean por su cerrojo (el [capítulo 6](https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html) trata de eso). Por eso los sistemas reales tienen **una cola por núcleo** (*per-CPU run queue*), cada una con su planificador. Ganan velocidad y, además, **afinidad** (*affinity*): un proceso que vuelve al mismo núcleo encuentra sus datos todavía en la caché de ese núcleo. Se llama afinidad suave cuando el núcleo prefiere dejarlo donde estaba, y dura cuando el usuario lo exige con `taskset` en Linux o la afinidad del Administrador de tareas en Windows.

El costo es el desequilibrio: un núcleo puede tener diez procesos listos y otro, ninguno. El **balanceo de carga** (*load balancing*) lo corrige de dos maneras. Un núcleo ocioso **roba** trabajo de otro (*work stealing*), y cada cierto tiempo el núcleo mira la carga de sus vecinos y migra procesos. Migrar tiene un precio, la caché fría, así que el balanceador también considera la topología: prefiere migrar entre núcleos que comparten caché antes que entre procesadores distintos (los núcleos, las cachés y los dominios de energía están en el [capítulo de Arquitectura sobre muchos núcleos](https://aaramirez.github.io/arquitectura-del-computador/14-multinucleo-y-energia.html)).

El tiempo real **estricto**, en el que perder un plazo es una falla, usa planificadores propios con garantías demostrables, como *Rate Monotonic* y *Earliest Deadline First*; están en [Sistemas embebidos e IoT](https://aaramirez.github.io/sistemas-embebidos/temario.html).

## La idea clave

El planificador decide quién corre ahora, y toda decisión sacrifica una medida para mejorar otra. **FCFS** es simple pero sufre el efecto convoy; **SJF y SRTF** buscan la menor espera (SRTF la logra aun con llegadas escalonadas) pero necesitan adivinar la ráfaga y pueden dejar sin CPU a los largos; **Round Robin** da buena respuesta a costa de cambios de contexto, y su cuanto es un dilema entre capacidad de respuesta y desperdicio; las **prioridades** protegen lo urgente pero necesitan **envejecimiento** contra la inanición; y **MLFQ** aprende mirando cómo se porta cada proceso. Linux y Windows combinan todo esto con pesos, plazos y prioridades dinámicas, y reparten en una cola por núcleo con afinidad y balanceo. No hay un planificador óptimo para todo: cada algoritmo elige qué métrica sacrificar.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre el tiempo de espera y el de respuesta?**
  Respuesta: La espera es todo el tiempo que el proceso pasó listo sin correr, desde que llegó hasta que terminó. La respuesta es solo hasta la primera vez que corre. Con FCFS son iguales; con Round Robin la respuesta es mucho menor que la espera.
- **¿Por qué SRTF da la menor espera promedio de la carga A–E y por qué no se usa tal cual?**
  Respuesta: Porque dejar pasar primero al que le falta menos reduce la espera acumulada de todos (6,6 ms de promedio). No se usa tal cual porque el núcleo no conoce la ráfaga que le queda a cada proceso, solo puede estimarla, y porque los procesos largos pueden sufrir inanición.
- **Con la carga A–E y Round Robin, ¿qué pasa con la respuesta y con los cambios de proceso al pasar el cuanto de 2 a 4 ms?**
  Respuesta: La respuesta empeora, de 2,8 a 6,0 ms, y los cambios bajan de 13 a 8. El retorno promedio sigue en 18,6 ms.
- **¿Cómo evita el envejecimiento la inanición?**
  Respuesta: Sube poco a poco la prioridad de un proceso que lleva mucho tiempo esperando, hasta que se vuelve el más urgente y corre.
- **Un proceso pide E/S justo antes de agotar su cuanto una y otra vez. ¿Qué gana en MLFQ y cómo se le frena?**
  Respuesta: Se queda siempre en la cola más alta y se lleva casi toda la CPU. Se le frena contando el tiempo total que lleva en una cola, se bloquee o no, y bajándolo de cola cuando suma un cuanto.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un planificador de reparto proporcional como el *lottery scheduling* y cómo se compara con CFS?
   Pista: busca «lottery scheduling Waldspurger stride scheduling».
2. ¿Cómo se divide el tiempo entre contenedores con los *cgroups* de CPU (`cpu.weight` y `cpu.max`)?
   Pista: busca «cgroup v2 cpu.weight cpu.max».
3. ¿Por qué los planificadores de tiempo real usan prioridades fijas y qué garantiza *Rate Monotonic* sobre los plazos?
   Pista: busca «rate monotonic Liu Layland utilization bound».
4. ¿Cómo decide un procesador con núcleos de rendimiento y de eficiencia, como los híbridos de Intel y Apple, en cuál núcleo poner cada hilo?
   Pista: busca «Intel Thread Director hybrid scheduler».
5. ¿Qué son los planificadores en espacio de usuario que Linux permite cargar con `sched_ext`?
   Pista: busca «Linux sched_ext eBPF scheduler».

## Para saber más

### Para saber más

- [Operating Systems: Three Easy Pieces, «Scheduling: Introduction» y «Multi-Level Feedback Queue»](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-sched-mlfq.pdf) · el capítulo de MLFQ del libro, con las cinco reglas y el problema del tramposo, en inglés
- [Documentación del núcleo Linux: CFS Scheduler](https://docs.kernel.org/scheduler/sched-design-CFS.html) · el diseño de CFS contado por sus autores, en inglés
- [Documentación del núcleo Linux: EEVDF Scheduler](https://docs.kernel.org/scheduler/sched-eevdf.html) · el planificador que lo reemplazó en la versión 6.6, en inglés
- [Microsoft Learn: Scheduling Priorities](https://learn.microsoft.com/en-us/windows/win32/procthread/scheduling-priorities) · los niveles de prioridad de Windows y su aumento dinámico, en inglés

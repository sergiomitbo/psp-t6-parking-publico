# Tarea · Parking público · Semáforos, synchronized y monitores

PSP · Tema 6 · 2.º A DAM · 2026/2027 · Nombre y apellidos: Sergio Mitchell Bocero

## Estado de la tarea

| Nivel | Clase | Qué hay que hacer | Hecho |
|---|---|---|---|
| 1 | `Nivel1SinControl` | Ejecutar y observar (no se cambia el código) | ☑ |
| 2 | `Nivel2Synchronized` | TODO 2a-2c | ☑ |
| 3 | `Nivel3Semaforos` | TODO 3a-3g | ☑ |
| 4 | `Nivel4Monitor` | TODO 4a-4c | ☑ |

Resumen de lo que he hecho en cada nivel:

- **Nivel 1:** lo he ejecutado varias veces sin tocar nada. Siempre salen ERROR en «Nunca hubo más coches que plazas» y en «La caja cuadra», con números distintos en cada ejecución.
- **Nivel 2:** `entrar()`, `salir()` y los tres getters son `synchronized`. He dejado los `Util.dormir()`.
- **Nivel 3:** `plazas = new Semaphore(PLAZAS, true)`, `cajero = new Semaphore(1)`. Los coches normales usan `acquire()` y el impaciente `tryAcquire(400, TimeUnit.MILLISECONDS)`. Justo después de conseguir la plaza empieza un `try` y el `release()` de la plaza va en el `finally`. El cajero tiene su propio `try/finally`. Los tres métodos de `Caja` son `synchronized`.
- **Nivel 4:** todos los métodos del parking son `synchronized`. `entrar()` espera con `while (libres == 0) { Util.log(...); wait(); }` y `salir()` avisa con `notifyAll()`. No hay semáforos.

He ejecutado los niveles 2, 3 y 4 quince veces seguidas cada uno y todas las comprobaciones han salido OK.

## Capturas

### Nivel 2 · synchronized
![Nivel 2](capturas/nivel2.png)

### Nivel 3 · Semáforos
![Nivel 3](capturas/nivel3.png)

### Nivel 4 · Monitor
![Nivel 4](capturas/nivel4.png)

## Respuestas a «Para pensar»

Los cambios de cada pregunta los he probado en una copia del proyecto. El código entregado es el correcto.

### Nivel 1
1. **Quita `Util.dormir(5);` de `entrar()` y ejecuta diez veces. ¿Sigue fallando siempre? ¿Significa eso que el programa ya es correcto?**

   No falla siempre. En mis 10 ejecuciones «Nunca hubo más coches que plazas» salió OK las 10 veces, pero «La caja cuadra» falló en 5 (el `dormir(10)` de `salir()` sigue estando) y una vez tampoco quedaron 3 plazas libres al cerrar. Aunque saliera todo OK, el programa no sería correcto: el `if` y el `libres--` siguen sin ser atómicos. El `dormir` solo hace más grande el hueco por el que se cuela otro hilo. Sin él, el fallo pasa menos veces, pero puede pasar (con más coches, en otro ordenador, etc.).

2. **Si cambias `libres--` por `libres = libres - 1`, ¿se arregla algo? ¿Por qué?**

   No se arregla nada. Lo probé 5 veces y salieron los mismos ERROR. `libres--` y `libres = libres - 1` hacen lo mismo: leer el valor, restar 1 y escribirlo, y entre esos pasos puede entrar otro hilo. Además, el problema principal está entre el `if (libres > 0)` y la resta, y eso sigue igual.

### Nivel 2
3. **`entrar()` devuelve las plazas que quedan en vez de que el coche las lea después con `getLibres()`. ¿Qué podría pasar si las leyera después?**

   Que mostraría un valor que no es el suyo. Lo probé cambiando el log para que usara `parking.getLibres()` después de entrar: en 10 ejecuciones, 29 de las 30 líneas de «entra» decían «Libres: 0», cuando en realidad cada coche dejó 2, 1 y 0. Entre que el coche sale de `entrar()` y llama a `getLibres()` suelta el cerrojo, y otro coche puede entrar o salir y cambiar el valor. Aunque cada método sea `synchronized`, dos llamadas seguidas no forman una sola sección crítica.

4. **Quita `synchronized` solo de `salir()`. ¿Qué comprobación puede fallar ahora?**

   «La caja cuadra». En 20 ejecuciones falló 3 veces. Si dos coches salen a la vez, los dos leen el mismo `recaudado`, esperan el `dormir(10)` y escriben su suma: el segundo pisa el pago del primero y se pierden 2 €. También podrían fallar `libres++` y `dentro--`, pero en este programa es mucho más difícil de ver.

### Nivel 3
5. **Cambia `new Semaphore(PLAZAS, true)` por `new Semaphore(PLAZAS)`. ¿Siguen entrando en orden de llegada? ¿Qué problema podría aparecer con muchos coches?**

   En mis 15 ejecuciones siguieron entrando en orden (4, 5, 6, 7) porque los coches llegan con 20 ms de diferencia y se quedan en la cola uno detrás de otro. Pero un semáforo no justo no garantiza el orden: si un coche nuevo llega justo cuando se libera una plaza, puede llevársela antes que los que ya estaban esperando. Con muchos coches llegando todo el rato, uno podría quedarse esperando siempre porque otros se le cuelan (inanición).

6. **Mueve `plazas.release()` fuera del `finally`, justo después de pagar. ¿En qué situación dejaría de funcionar?**

   Con el código normal sigue funcionando (5 de 5 OK), porque nunca salta una excepción. Deja de funcionar si salta una excepción mientras el coche está dentro. Lo probé haciendo que `cobrar()` lanzara una excepción para el Coche-2: el `release()` no se ejecutó, solo pagaron 6 coches y al cierre salió **ERROR «Al cerrar, el semáforo tiene sus 3 permisos»** porque quedaban 2. Esa plaza se pierde para siempre y, si se perdieran las 3, el parking se quedaría bloqueado. Con el `release()` en el `finally` y la misma excepción, todo salió OK.

7. **¿Qué pasaría si el cajero fuera `new Semaphore(2)`? ¿Y `new Semaphore(0)`?**

   Con `Semaphore(2)` pueden pagar dos conductores a la vez en el mismo cajero. En una ejecución el Coche-2 empezó a pagar a los 0,33 s y el Coche-1 a los 0,35 s, cuando el pago dura 50 ms. Las comprobaciones salen OK porque la `Caja` es `synchronized`, pero ya no es un cajero único.

   Con `Semaphore(0)` no hay ningún permiso y nadie puede pagar nunca. Los coches 1, 2 y 3 se quedan parados en `cajero.acquire()` con su plaza ocupada, los coches 4 a 7 esperan plaza para siempre y solo el Coche-8 (el impaciente) se va a los 400 ms. El programa se queda colgado y lo tuve que parar.

### Nivel 4
8. **En el panel, ¿en qué estado está un coche que espera plaza? ¿Y uno que está aparcado? ¿Por qué no son el mismo?**

   El que espera plaza está en **WAIT** (`WAITING`) y el aparcado en **TWAIT** (`TIMED_WAITING`). Por ejemplo:
   `LIBRES 0 | C1=TWAIT C2=TWAIT C3=TWAIT C4=WAIT C5=WAIT C6=WAIT C7=WAIT C8=WAIT`.
   El que espera plaza está en `wait()` sin tiempo: no sabe cuándo se va a despertar y depende de que otro coche haga `notifyAll()`. El aparcado está en `Util.dormir()`, que es un `Thread.sleep()` con tiempo, y se despierta solo cuando pasa ese tiempo.

9. **Cambia `notifyAll()` por `notify()`. Aquí sigue funcionando. ¿En qué tipo de programa dejaría de funcionar?**

   Aquí funciona (15 de 15 OK) porque todos los que esperan quieren lo mismo, una plaza, y cada salida libera una, así que da igual a cuál despierte. Dejaría de funcionar cuando en el mismo objeto esperan hilos que necesitan condiciones distintas, como en el productor-consumidor: los productores esperan a que el buffer no esté lleno y los consumidores a que no esté vacío. `notify()` despierta a uno cualquiera. Si un productor despierta a otro productor, este vuelve a dormirse y el consumidor que sí podía seguir no se entera. Al final pueden quedarse todos esperando (bloqueo).

10. **Cambia el `while` por `if` y ejecuta varias veces. ¿Qué comprobación falla? Explica con una secuencia concreta de coches por qué ocurre.**

    Falla **«Nunca hubo más coches que plazas»**. A mí me falló en las 30 ejecuciones que hice (en 29 el máximo fue 7/3). Secuencia de una ejecución real:
    1. Entran Coche-1, Coche-2 y Coche-3 → libres = 0.
    2. Coche-4, 5, 6, 7 y 8 encuentran el parking lleno y hacen `wait()`.
    3. A los 0,29 s sale Coche-1 → libres = 1 y `notifyAll()` despierta a los cinco.
    4. Coche-4 coge el cerrojo y entra → libres = 0.
    5. Coche-5 coge el cerrojo. Con `if` no vuelve a comprobar `libres` y entra → libres = -1. Lo mismo hacen Coche-6 (-2), Coche-7 (-3) y Coche-8 (-4).

    Quedan 7 coches dentro con 3 plazas. Con `while`, Coche-5 habría vuelto a mirar `libres == 0` y se habría dormido otra vez. «Al cerrar quedan 3 plazas libres» sale OK porque al final todos salen y se suman las plazas, aunque por el camino el valor fue negativo.

## Uso de IA

Por la dificultad de la tarea, el profesor me dio permiso para usar una IA distinta del NotebookLM del módulo. He usado **Claude** (Anthropic) para:

- Programar los TODO de los niveles 2, 3 y 4 siguiendo la guía.
- Preparar y ejecutar las pruebas de las preguntas «Para pensar» (quitar el `dormir`, cambiar `while` por `if`, `notify()`, semáforo no justo, etc.) y redactar las respuestas a partir de lo que salió.
- Redactar este README y generar las capturas a partir de la salida de las ejecuciones.

He revisado el código y las respuestas, y las comprobaciones de los niveles 2, 3 y 4 salen OK.

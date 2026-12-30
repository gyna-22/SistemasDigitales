# Clase 

# Procesos, Threads y conceptos de planificación

Los procesos y los hilos permiten organizar la ejecución de los
programas dentro de un sistema operativo. La planificación ayuda
a decidir qué actividad debe utilizar el procesador y en qué momento.

---

## 1. Procesos

### ¿Qué es un proceso?

Un proceso es un programa que se encuentra en ejecución y que cuenta
con su propio espacio de memoria y los recursos necesarios para
realizar sus actividades.

Por ejemplo, cuando abrimos una aplicación en una computadora,
el sistema operativo puede crear un proceso para ejecutarla.

### Estados de un proceso

- **Nuevo:** el proceso está siendo creado.
- **Listo:** espera que se le asigne el procesador.
- **En ejecución:** está utilizando el procesador.
- **Bloqueado:** espera un recurso o evento para continuar.
- **Terminado:** ha finalizado su ejecución.

---

## 2. Threads (Hilos)

### ¿Qué es un hilo?

Un hilo es una unidad de ejecución que forma parte de un proceso.
Un mismo proceso puede tener varios hilos realizando diferentes
actividades y compartiendo recursos.

Por ejemplo, una aplicación puede tener un hilo encargado de recibir
información y otro encargado de mostrarla en pantalla.

### Diferencias entre procesos e hilos

| Procesos | Hilos |
| --- | --- |
| Tienen su propio espacio de memoria. | Comparten la memoria del proceso. |
| Son más independientes. | Pertenecen a un proceso. |
| Consumen generalmente más recursos. | Consumen generalmente menos recursos. |
| Su creación suele ser más costosa. | Su creación suele ser más rápida. |

---

## 3. Concurrencia y paralelismo

- **Concurrencia:** varias tareas avanzan durante un mismo período
  de tiempo, alternando o compartiendo los recursos disponibles.
- **Paralelismo:** varias tareas se ejecutan realmente al mismo
  tiempo utilizando diferentes núcleos del procesador.

No siempre que existe concurrencia significa que las tareas se
están ejecutando simultáneamente.

---

## 4. Planificación de tareas (Scheduling)

Es el mecanismo que utiliza el sistema operativo para decidir
qué tarea debe ejecutarse, cuándo y durante cuánto tiempo.

### Tipos de planificación

- **Preemptive (expropiativa):** una tarea puede ser interrumpida
  para permitir la ejecución de otra, por ejemplo, de mayor prioridad.
- **Non-Preemptive (no expropiativa):** una tarea mantiene el
  procesador hasta finalizar, bloquearse o cederlo voluntariamente.

### Algoritmos de planificación

| Algoritmo | Funcionamiento |
| --- | --- |
| FCFS | Ejecuta las tareas según su orden de llegada. |
| SJF | Ejecuta primero la tarea con menor tiempo de ejecución. |
| Round Robin | Asigna un intervalo de tiempo a cada tarea. |
| Priority Scheduling | Ejecuta las tareas según su prioridad. |
| Rate Monotonic (RM) | Da mayor prioridad a las tareas periódicas con menor período. |
| Earliest Deadline First (EDF) | Ejecuta primero la tarea con el plazo más próximo. |

---

## 5. Cambio de contexto (Context Switching)

Ocurre cuando el procesador deja de ejecutar una tarea para comenzar
o continuar otra.

El sistema guarda el estado de la tarea actual y recupera el estado
de la siguiente para que pueda continuar desde donde se quedó.

---

## 6. Problemas relacionados con la concurrencia

- **Condición de carrera:** varias tareas acceden a un recurso
  compartido y el resultado depende del orden de ejecución.
- **Deadlock:** dos o más tareas quedan esperando recursos entre
  sí y ninguna puede continuar.
- **Starvation:** una tarea permanece esperando porque otras
  reciben continuamente acceso a los recursos.
- **Inversión de prioridad:** una tarea de mayor prioridad espera
  un recurso ocupado por otra de menor prioridad.

Para evitar algunos de estos problemas se utilizan mecanismos
de sincronización como los semáforos y mutex.

---

## 7. NOTA

Los procesos y los hilos permiten dividir las actividades de un
programa, mientras que la planificación ayuda a organizar su
ejecución.

En los sistemas de tiempo real es importante asignar correctamente
las prioridades para que las tareas críticas puedan ejecutarse
dentro del tiempo establecido.

---

## Referencias bibliográficas

- Arpaci-Dusseau, R. H., y Arpaci-Dusseau, A. C. (2018).
  Operating Systems: Three Easy Pieces.
  University of Wisconsin-Madison.
  https://research.cs.wisc.edu/wind/OSTEP/

- FreeRTOS. (s.f.). FreeRTOS Scheduling.
  https://developer.freertos.org/Documentation/02-Kernel/02-Kernel-features/01-Tasks-and-co-routines/04-Task-scheduling

- FreeRTOS. (s.f.). RTOS Fundamentals.
  https://learn.freertos.org/Documentation/01-FreeRTOS-quick-start/01-Beginners-guide/01-RTOS-fundamentals

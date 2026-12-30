# Clase

# Introducción a FreeRTOS

FreeRTOS es un sistema operativo de tiempo real de código abierto,
utilizado principalmente en microcontroladores y sistemas embebidos,
como el ESP32.

Permite dividir un programa en diferentes tareas, asignarles
prioridades y organizar su ejecución sin necesidad de colocar
todas las instrucciones dentro de un único ciclo.

---

## 1. Componentes principales de FreeRTOS

- **Tasks (tareas):** realizan actividades específicas dentro
  del programa.
- **Scheduler:** decide qué tarea debe ejecutarse.
- **Queues (colas):** permiten intercambiar información entre tareas.
- **Semáforos:** permiten sincronizar tareas y eventos.
- **Mutex:** protege los recursos compartidos mediante exclusión mutua.
- **Software Timers:** permiten ejecutar acciones después de un
  tiempo determinado o de manera periódica.

---

## 2. Estados de las tareas

Una tarea en FreeRTOS puede encontrarse en diferentes estados:

- **Running:** se encuentra utilizando el procesador.
- **Ready:** está preparada para ejecutarse.
- **Blocked:** espera un evento o un tiempo determinado.
- **Suspended:** está suspendida y necesita ser reanudada explícitamente.

---

## 3. Prioridades de las tareas

Cada tarea tiene una prioridad que permite determinar su importancia
dentro del sistema.

El planificador selecciona normalmente la tarea de mayor prioridad
que se encuentra lista para ejecutarse.

Por ejemplo, en un sistema de monitoreo de temperatura:

- Prioridad alta: detectar temperaturas peligrosas.
- Prioridad media: leer los datos del sensor.
- Prioridad baja: mostrar información en una pantalla.

---

## 4. Funciones importantes de FreeRTOS

| Función | Utilidad |
| --- | --- |
| `xTaskCreate()` | Crear una nueva tarea. |
| `vTaskDelay()` | Bloquear una tarea durante un tiempo determinado. |
| `vTaskDelete()` | Eliminar una tarea. |
| `vTaskSuspend()` | Suspender una tarea. |
| `vTaskResume()` | Reanudar una tarea. |
| `xQueueCreate()` | Crear una cola. |
| `xQueueSend()` | Enviar información a una cola. |
| `xQueueReceive()` | Recibir información de una cola. |
| `xSemaphoreTake()` | Obtener un semáforo o mutex. |
| `xSemaphoreGive()` | Entregar un semáforo o liberar un mutex. |

---

## 5. Creación de una tarea en FreeRTOS

La función `xTaskCreate()` permite crear una tarea indicando
los siguientes parámetros:

- Función que ejecutará la tarea.
- Nombre de la tarea.
- Tamaño de la pila (stack).
- Parámetros que recibe la función.
- Prioridad de la tarea.
- Manejador o identificador de la tarea.

---

## 6. Ejemplo básico con ESP32

El siguiente ejemplo permite encender y apagar un LED utilizando
una tarea de FreeRTOS en Arduino.

```cpp
void tareaLED(void *parameter) {
    while (true) {
        digitalWrite(2, HIGH);
        vTaskDelay(pdMS_TO_TICKS(1000));

        digitalWrite(2, LOW);
        vTaskDelay(pdMS_TO_TICKS(1000));
    }
}

void setup() {
    pinMode(2, OUTPUT);

    xTaskCreate(
        tareaLED,
        "Tarea LED",
        2048,
        NULL,
        1,
        NULL
    );
}

void loop() {
}
```

### ¿Cómo funciona?

- Se configura el GPIO 2 como salida.
- Se crea una tarea llamada `tareaLED`.
- El LED se enciende y se apaga cada segundo.
- `vTaskDelay()` bloquea temporalmente la tarea, permitiendo
  que otras tareas puedan utilizar el procesador.
- `pdMS_TO_TICKS()` convierte los milisegundos en ticks del sistema.

---

## 7. Comunicación y sincronización entre tareas

### Queues (Colas)

Permiten enviar y recibir información entre diferentes tareas
de forma segura.

**Ejemplo:** una tarea lee un sensor y envía los datos a otra
tarea encargada de mostrarlos.

### Semáforos

Permiten sincronizar las tareas y notificar cuando ocurre
un determinado evento.

### Mutex

Permite que solamente una tarea utilice un recurso compartido
a la vez, evitando conflictos.

---

## 8. Ventajas de utilizar FreeRTOS

- Permite organizar mejor el código.
- Facilita la ejecución concurrente de tareas.
- Permite establecer prioridades.
- Facilita la comunicación y sincronización entre tareas.
- Es adecuado para dispositivos con recursos limitados.
- Ayuda a desarrollar sistemas con requisitos de tiempo real.

---

## Referencias bibliográficas

- Amazon Web Services. (s.f.). FreeRTOS User Guide.
  https://docs.aws.amazon.com/pdfs/freertos/latest/userguide/freertos-ug.pdf

- Amazon Web Services. (s.f.). Intertask Coordination - FreeRTOS.
  https://docs.aws.amazon.com/freertos/latest/userguide/inter-task-coordination.html

- FreeRTOS. (s.f.). FreeRTOS Scheduling.
  https://developer.freertos.org/Documentation/02-Kernel/02-Kernel-features/01-Tasks-and-co-routines/04-Task-scheduling

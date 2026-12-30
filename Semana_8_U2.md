# Clase 

# Sistemas Operativos de Tiempo Real (RTOS)

Un RTOS (Real-Time Operating System) es un sistema operativo diseñado
para ejecutar tareas dentro de tiempos establecidos. Lo importante no
es solamente que sea rápido, sino que pueda responder en el momento
requerido.

Se utiliza principalmente en sistemas embebidos, donde se necesita
controlar diferentes actividades de manera organizada.

---

## 1. Características principales de un RTOS

- **Determinismo:** los tiempos de respuesta son predecibles.
- **Multitarea:** permite gestionar varias tareas de manera concurrente.
- **Prioridades:** las tareas más importantes pueden ejecutarse primero.
- **Baja latencia:** permite responder rápidamente ante eventos.
- **Gestión de recursos:** administra la memoria y el procesador.

---

## 2. Tipos de sistemas de tiempo real

### Hard Real-Time (Tiempo real estricto)

Las tareas deben cumplir obligatoriamente con los tiempos establecidos,
ya que un retraso podría provocar consecuencias graves.

**Ejemplo:** sistemas de control de vuelo o equipos médicos críticos.

### Soft Real-Time (Tiempo real flexible)

Permite pequeños retrasos sin que el sistema deje de funcionar,
aunque puede disminuir la calidad del servicio.

**Ejemplo:** reproducción de audio y video.

### Firm Real-Time (Tiempo real firme)

Si una tarea no cumple con el tiempo establecido, su resultado pierde
utilidad, pero no necesariamente provoca un fallo crítico.

---

## 3. Diferencias entre un RTOS y un sistema operativo tradicional

| RTOS | Sistema operativo tradicional |
| --- | --- |
| Prioriza el cumplimiento de tiempos. | Prioriza el rendimiento general. |
| Respuestas predecibles. | Tiempos de respuesta variables. |
| Utilizado en sistemas embebidos. | Utilizado en computadoras personales. |
| Ejemplo: FreeRTOS. | Ejemplo: Windows. |

---

## 4. Conceptos importantes

- **Deadline:** tiempo límite que tiene una tarea para finalizar.
- **Latencia:** tiempo que tarda el sistema en responder a un evento.
- **Scheduler:** encargado de decidir qué tarea debe ejecutarse.
- **Interrupción:** señal que permite atender un evento que requiere
  la atención del procesador.
- **Jitter:** variación en los tiempos de ejecución o respuesta.

---

## 5. Aplicaciones de los RTOS

- Sistemas de automatización industrial.
- Dispositivos médicos.
- Sistemas automotrices.
- Robótica.
- Internet de las Cosas (IoT).
- Microcontroladores como el ESP32.
---

## Referencias bibliográficas

- IBM. (s.f.). What is a real-time operating system (RTOS)?
  https://www.ibm.com/think/topics/real-time-operating-system

- FreeRTOS. (s.f.). RTOS Fundamentals.
  https://learn.freertos.org/Documentation/01-FreeRTOS-quick-start/01-Beginners-guide/01-RTOS-fundamentals

- ARM. (s.f.). About Real Time Operating Systems.
  https://support.arm.com/documentation/dui0335/a/rtos-support/about-real-time-operating-systems

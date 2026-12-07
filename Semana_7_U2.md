# Clase 1 - 01/02/2026
# Interfaces Seriales en ESP32: UART, I2C y SPI

Las **interfaces seriales** son protocolos de comunicación que permiten al ESP32 intercambiar datos **bit por bit** con otros dispositivos (sensores, pantallas, memorias o una PC). Elegir la correcta depende de cuántos pines tienes disponibles, cuántos dispositivos vas a conectar y qué velocidad necesitas.

---

## 1. UART (Universal Asynchronous Receiver-Transmitter)

### ¿Qué es?
Es una comunicación serial **asíncrona** (no usa cable de reloj) y **punto a punto** (conecta un dispositivo con otro).

### ¿Cómo funciona?
* Usa **2 líneas cruzadas** (`TX` de uno conectado al `RX` del otro) más tierra común (`GND`).
* Al no tener señal de reloj, ambos dispositivos deben configurarse exactamente a la misma velocidad (**Baud Rate**, ej. `9600` o `115200` bps).
* Cada byte viaja dentro de una **trama** con: *bit de inicio (Start)* + *bits de datos* (normalmente 8) + *paridad* (opcional) + *bit(s) de parada (Stop)*.
* **En el ESP32:** Tiene **3 UARTs por hardware** y sus pines se pueden reasignar mediante la *GPIO Matrix*.

### ¿Para qué sirve?
* Depurar código y ver mensajes en el **Monitor Serie** de la PC.
* Conectar módulos simples como **GPS, Bluetooth, GSM o LoRa**.

* **Ventaja:** Muy fácil de usar y requiere pocos cables.
* **Desventaja:** Solo comunica 2 dispositivos a la vez (1 a 1) y es relativamente lenta.

---

## 2. I2C (Inter-Integrated Circuit)

### ¿Qué es?
Es un bus serial **síncrono** (usa reloj) de solo **2 cables** diseñado para conectar **múltiples dispositivos en paralelo** ahorrando pines.

### ¿Cómo funciona?
* Usa **SDA** (datos bidireccionales), **SCL** (reloj) y **GND**.
* Funciona bajo arquitectura **Controller / Target** *(antes Master / Slave)*: el ESP32 (Controller) controla el reloj e inicia la comunicación; los periféricos (Targets) solo responden cuando los llaman.
* **Direcciones de 7 bits:** Cada dispositivo tiene una dirección única (`0x00` a `0x7F`). El ESP32 envía la dirección + un bit de lectura/escritura (`R/W`) y el dispositivo correspondiente responde con un **ACK** (confirmación).
* **Bus Open-Drain y Pull-Ups:** Los dispositivos solo pueden bajar la línea a `0` (GND), por lo que el bus **necesita resistencias pull-up** para mantener las líneas en `1` lógico y evitar cortocircuitos.
* **En el ESP32:** Pines por defecto `SDA = GPIO21` y `SCL = GPIO22` (reasignables por software). Trabaja a **3.3 V** (usar conversor de niveles si se conectan módulos de 5 V).

### ¿Para qué sirve?
* Conectar varios **sensores** (temperatura, humedad, acelerómetros), **pantallas OLED/LCD** pequeñas y **relojes RTC** usando los mismos 2 pines.

* **Ventaja:** Ahorra muchos GPIOs y mantiene el cableado limpio y escalable.
* **Desventaja:** Es más lento que SPI (`100 kHz` o `400 kHz`), requiere resistencias pull-up, falla con cables largos (por capacitancia) y puede haber conflictos si dos sensores tienen la misma dirección fija.

---

## 3. SPI (Serial Peripheral Interface)

### ¿Qué es?
Es un bus serial **síncrono**, **full-duplex** (envía y recibe datos al mismo tiempo) pensado para **alta velocidad**.

### ¿Cómo funciona?
* Usa **4 líneas + GND**:
  * **MOSI:** Datos del ESP32 hacia el periférico.
  * **MISO:** Datos del periférico hacia el ESP32.
  * **SCK:** Señal de reloj.
  * **CS / SS (Chip Select):** Pin dedicado (activo en bajo) para elegir con qué dispositivo hablar.
* A diferencia de I2C, **no usa direcciones**: cada dispositivo extra necesita su propio cable `CS`.
* **En el ESP32:** Cuenta con dos buses principales para usuario:
  * **VSPI (por defecto):** `MOSI = 23`, `MISO = 19`, `SCK = 18`, `CS = 5`.
  * **HSPI:** `MOSI = 13`, `MISO = 12`, `SCK = 14`, `CS = 15`.

### ¿Para qué sirve?
* Periféricos que transfieren grandes volúmenes de datos rápido: **pantallas TFT a color**, **tarjetas microSD**, **memorias Flash**, módulos **Ethernet** y **RFID**.

* **Ventaja:** Máxima velocidad (varios MHz) y comunicación simultánea (full-duplex).
* **Desventaja:** Consume muchos pines (4 cables base + 1 pin `CS` adicional por cada dispositivo nuevo).

---

## 4. Diferencias Clave 

| Característica | UART | I2C | SPI |
| :--- | :--- | :--- | :--- |
| **¿Qué prioriza?** | Simplicidad (1 a 1) | Ahorro de pines | Máxima velocidad |
| **Cables (sin GND)** | 2 (`TX`, `RX`) | 2 (`SDA`, `SCL`) | 4 (`MOSI`, `MISO`, `SCK`, `CS`) |
| **Reloj (Sincronismo)** | Asíncrono (usa Baud Rate) | Síncrono (`SCL`) | Síncrono (`SCK`) |
| **Dirección de datos** | Full-duplex | Half-duplex | Full-duplex |
| **Velocidad** | Baja / Media | Media (`100` – `400 kHz`) | Alta (varios `MHz`) |
| **Múltiples dispositivos** | No (solo 1 a 1) | Sí (por dirección de 7 bits) | Sí (1 pin `CS` extra por cada uno) |
| **Uso típico** | Monitor serie, GPS, Bluetooth | Sensores, OLED/LCD, RTC | Pantallas TFT, tarjetas SD, Flash |

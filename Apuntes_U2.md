

## Semana 5

### Clase 1 – 24/11/2026

#### Clase invertida: Procesamiento digital de señales (PDS)

Las señales analógicas se convierten en digitales mediante un **ADC** (Convertidor Analógico-Digital). El resultado son secuencias de números que un microcontrolador puede manipular, modificar y sintetizar.

**Ventajas de las señales digitales:**

- Inmunes al ruido y a las interferencias electromagnéticas
- Reprogramables
- Tienen una precisión estable

> **Ejemplo:** un osciloscopio, ya que lee y muestra la señal digital.

#### Cadena de digitalización

1. Sensor
2. Muestreo
3. Cuantización
4. Codificación

> La resolución del ADC necesita **4096** niveles (12 bits).

#### Teorema de muestreo de Nyquist
	fs > 2 · fmax

> La frecuencia de muestreo debe superar el doble de la frecuencia máxima de la señal.

**Aliasing**

Si f_s es insuficiente, una frecuencia alta se disfraza de una frecuencia baja falsa, y no se puede revertir.

**Solución:** filtro anti-aliasing (RC) antes del ADC.
#### Operaciones fundamentales de PDS

- Filtrado digital FIR / IIR
- Transformada rápida de Fourier (FFT)
- Convolución discreta
- ADC del ESP32
- Manejo de pantallas LCD en ESP32 (la LCD se conecta a 5.5 V)

---

### Refuerzo del docente

#### Muestreo

**¿Cada cuánto tiempo medimos?**

| Concepto | Definición |
|---|---|
| **Muestra** | Valor de la señal en un instante → *una foto* |
| **Muestreo** | Tomar muestras a intervalos fijos → *película de 24 fotos* |
| **Notación** | x[n]|
| **Ts** (periodo de muestreo) | Tiempo entre dos muestras consecutivas |
| **fs** (frecuencia de muestreo) | Muestras por segundo (Hz = veces por segundo) |

	fs = 1 / Ts

#### Teorema de Nyquist

fs > 2 · fmax

#### Aliasing

Muestrear demasiado lento **engaña**: aparece una señal falsa.

**¿A qué frecuencia aparece la señal falsa?**

f_falsa = |f − k · fs|

donde **k** es el número entero que dé el resultado más pequeño.

#### Cuantización

- **Cuantización:** redondear cada muestra al escalón más cercano.
- **Error de cuantización:** lo que se pierde al redondear.

#### ¿Cuántos escalones tiene el ADC?

| Bits (N) | Escalones (2^N) | Números posibles |
|:---:|:---:|:---:|
| 3 | 8 | 0 a 7 |
| 10 | 1024 | 0 a 1023 |
| 12 | 4096 | 0 a 4095 |

#### LSB (bit menos significativo)

El LSB es el **tamaño de un escalón**:

LSB = fondo de escala / 2^N

> **Analogía:** una escalera de 1 m con 8 peldaños → 1 m ÷ 8 = 12.5 cm por peldaño.

**LSB en voltios:**

| Placa | Cálculo | Resultado | Resolución |
|---|---|---|---|
| **Arduino UNO** | 5000 mV / 1024 | ≈ 4.9 mV por escalón | 10 bits |
| **ESP32** | 1100 mV / 4096 | ≈ 0.27 mV por escalón | 12 bits |

#### ADC del ESP32

El ESP32 tiene **2 ADC**:

- **ADC1** → GPIO 32 a 39 (8 canales). Es el que usaremos.
- **ADC2** → no funciona cuando el WiFi está activo.

---

### Clase 2 – 25/11/2026

#### El decibelio (dB)

Medida de la intensidad de potencia, voltaje, sonido o porcentaje. Sirve para **comparar algo con algo dentro de la misma magnitud**.

dB = 10 · log10(P / P0)

#### Cuantización y ruido

- La cuantización mide cuántos decibelios se meten en una señal.
- **Ruido del escalón (ruido de cuantización):** diferencia entre la señal original y la "escalera". Es el **error en amplitud**.
- **Aliasing:** error en el tiempo, se mide en Hz.

#### Sensor LM35

- Entrega **10 mV por cada grado**.
- Viene ajustado de fábrica.
- Con la conexión básica mide desde 2 °C.

#### Procesamiento paso a paso

**Paso 1 – Escalar las unidades físicas**

**Paso 2 – Filtrar con media móvil**

- **Buffer circular:** asigna un nuevo número a la casilla más vieja, así se actualiza continuamente cada vez que cambia la lectura.
- Tiempo de respuesta:

T_respuesta = N · Ts

**Paso 3 – Decidir con histéresis**

Define en qué momento se apaga o se prende una salida; debe haber un **espacio (banda) entre ambos umbrales**.

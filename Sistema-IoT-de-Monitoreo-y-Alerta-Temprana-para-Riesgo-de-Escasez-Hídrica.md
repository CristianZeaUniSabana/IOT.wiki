# AQUASENSE — Sistema IoT de Monitoreo y Alerta Temprana para Riesgo de Escasez Hídrica

> **Asignatura:** Internet de las Cosas (IoT)  
> **Institución:** Universidad de La Sabana — Facultad de Ingeniería  
> **Semestre:** 2026-2  
> **Docente:** Andrés Felipe Beltrán Pulido (@afbeltranp)  
> **Fecha límite de entregables no tangibles:** 22 de Agosto de 2026  

---

##  Resumen General del Proyecto

**AQUASENSE** es un prototipo funcional de bajo costo diseñado para el monitoreo en tiempo real de la disponibilidad y riesgo de escasez de agua en puntos críticos de almacenamiento de la región de **Sabana Centro (Cundinamarca)**. 

A diferencia de los sistemas tradicionales de medición basados en umbrales estáticos de nivel, AQUASENSE integra **lógica de fusión de datos en el Edge (ESP32)**. El sistema procesa simultáneamente el nivel del reservorio, la velocidad de descenso del recurso y las variables meteorológicas del entorno (temperatura, humedad relativa, presión atmosférica y radiación UV) para calcular un **Índice de Riesgo Hídrico (IRH)** dinámico.

El sistema funciona de manera autónoma, emitiendo **alertas físicas in situ** (visuales y sonoras) directas para las comunidades rurales y autoridades locales sin depender de redes de comunicación convencionales ni servicios en la nube.

---

##  Motivación y Justificación

Durante el año 2026, la confirmación oficial del inicio anticipado del **Fenómeno de El Niño** por parte del Gobierno Nacional y el IDEAM ha extremado las vulnerabilidades hídricas en la Sabana de Bogotá y Cundinamarca. La disminución acelerada de precipitaciones y el incremento de la evaporación solar amenazan el abastecimiento de agua potable y la seguridad agroindustrial en más de 20 municipios identificados en riesgo extremo por la CAR.

Ante la falta de herramientas comunitarias locales que integren variables hidráulicas y atmosféricas en tiempo real, AQUASENSE propone una infraestructura distribuida, económica y de respuesta inmediata para mitigar el impacto de la sequía y anticipar eventos de desabastecimiento.

---

## Pregunta Guía del Reto

> *¿Cómo diseñar un sistema IoT que mida y analice en tiempo real el nivel y/o caudal del agua, la evaporación potencial y variables meteorológicas (radiación solar, temperatura, humedad y presión atmosférica) en la región Sabana Centro (Cundinamarca), que combine múltiples señales ambientales críticas mediante lógica de fusión para generar alertas válidas y emita alertas tempranas in situ a las autoridades locales de manera efectiva, sin el uso de redes de comunicación convencionales?*

---

##  Arquitectura General del Sistema

AQUASENSE se organiza modularmente en tres capas operativas:

<img width="892" height="492" alt="image" src="https://github.com/user-attachments/assets/37a569be-60c1-4eab-be40-852d0acb320e" />

# 03. Identificación de Requisitos

Para garantizar el cumplimiento de los Objetivos de Aprendizaje (RPA) y satisfacer las necesidades del reto en Sabana Centro, se han estructurado los requisitos del sistema en **Funcionales** (lo que el sistema hace) y **No Funcionales** (las propiedades operativas del sistema)

---

## Requisitos Funcionales (RF)

| Código | Categoría | Descripción del Requisito |
| :--- | :--- | :--- |
| **RF-01** | Sensado Hidráulico | El sistema debe medir en tiempo real el nivel del agua en el reservorio utilizando el sensor ultrasónico JSN-SR04T. |
| **RF-02** | Cálculo Dinámico | El sistema debe calcular en el Edge la velocidad o tasa de descenso del agua ($\frac{\Delta \text{nivel}}{\Delta t}$) en intervalos regulares. |
| **RF-03** | Sensado Ambiental | El sistema debe medir temperatura ambiente, humedad relativa y presión atmosférica mediante el módulo BME280. |
| **RF-04** | Sensado de Radiación | El sistema debe capturar la intensidad de radiación solar/UV incidente mediante el sensor GUVA-S12SD. |
| **RF-05** | Fusión de Datos | El microcontrolador debe ejecutar un algoritmo de ponderación que combine las 6 variables medidas para calcular el **Índice de Riesgo Hídrico (IRH)** en una escala de 0 a 100. |
| **RF-06** | Interfaz Visual LCD | El sistema debe mostrar localmente en una pantalla LCD 16x2 (o pantalla OLED) las lecturas de los sensores, la tasa de descenso y el estado del IRH |
| **RF-07** | Indicación de Semáforo | El sistema debe actualizar el estado de tres LEDs (Verde, Amarillo, Rojo) indicando el nivel de riesgo: Normal, Precaución, Alerta o Crítico. |
| **RF-08** | Alerta Sonora (Buzzer) | El sistema debe emitir diferentes patrones audibles mediante un buzzer piezoeléctrico según la gravedad del IRH (sin sonido en Normal, beeps intermitentes en Precaución/Alerta y tono continuo en Crítico) |

---

## Requisitos No Funcionales (RNF)

| Código | Categoría | Descripción del Requisito |
| :--- | :--- | :--- |
| **RNF-01** | Autonomía Local | El sistema debe operar de forma completamente independiente a redes de comunicación convencionales (sin depender de celular, Wi-Fi ni servicios en la nube). |
| **RNF-02** | Tiempo de Respuesta | El tiempo entre la lectura de las variables físicas y la actualización de las alarmas *in situ* no debe superar los 2 segundos. |
| **RNF-03** | Claridad de la Interfaz | La pantalla informativa debe alternar los datos de manera legible para un usuario rural o autoridad local sin entrenamiento técnico previo |
| **RNF-04** | Modularidad | El firmware desarrollado debe estar estructurado modularmente para facilitar la adición o calibración de nuevos sensores en el futuro |
| **RNF-05** | Bajo Costo | La lista total de materiales del prototipo no debe exceder el presupuesto establecido para garantizar su viabilidad comunitaria |
# 04. Restricciones de Diseño

El diseño técnico de **AQUASENSE** se encuentra sujeto a una serie de restricciones obligatorias establecidas por la guía oficial del reto y por el entorno operativo de despliegue.

---

## Matriz de Restricciones del Proyecto

| Categoría | Restricción | Justificación / Impacto en el Diseño |
| :--- | :--- | :--- |
| **Técnica (Procesamiento)** | **No usar Raspberry Pi** | El enunciado prohíbe explícitamente el uso de computadores monoplaca tipo Raspberry Pi. Se selecciona la plataforma **ESP32 DevKit V1** como sistema embebido de procesamiento Edge. |
| **Técnica (Comunicaciones)** | **Notificación exclusivamente *in situ*** | Se prohíbe la dependencia de redes de comunicación físicas o inalámbricas convencionales para la alerta. El sistema debe resolver la notificación de manera física (pantalla, LEDs y buzzer). |
| **Económica** | **Bajo Costo** | El prototipo debe ser viable para comunidades rurales de Sabana Centro. Se prioriza el uso de sensores comerciales de bajo costo con acondicionamiento de señal adecuado. |
| **Ambiental / Protección** | **Resistencia a humedad e intemperie** | El sensor de nivel estará en contacto cercano con agua y vapor. Se selecciona el sensor **JSN-SR04T** (o HC-SR04 en simulación Wokwi) para la lectura de nivel. |
| **Física / Espacio** | **Escala de Maqueta** | La validación del prototipo se realiza en una estación de laboratorio a escala reducida (recipiente transparente calibrado con vaciado controlado). |
| **Temporal** | **Fecha Límite de Entregables** | La Wiki, video y entregables no tangibles deben estar publicados el **22 de agosto de 2026**. La sustentación presencial es en la **Semana 6 (24 o 27 de agosto de 2026)**. |
| **Regulatoria / Entrega** | **Uso Transparente de IA** | En caso de usar herramientas de Inteligencia Artificial (Gemini, ChatGPT, Claude), es obligatorio incluir una sección dedicada detallando prompts, consultas y protocolos de validación. |

---

## Selección Justificada de Componentes Principales

| Componente | Elección Elegida | Razón Técnica de Selección |
| :--- | :--- | :--- |
| **Microcontrolador** | ESP32 DevKit V1 | Capacidad de procesamiento rápida para fusión de datos y costo accesible. |
| **Sensor de Nivel** | HC-SR04 / JSN-SR04T | Medición ultrasónica precisa de distancia al espejo de agua del reservorio. |
| **Sensor Climático** | BMP180 / BME280 | Sensor I2C para captura precisa de presión barométrica y temperatura ambiente. |
| **Interfaz Local** | LCD 16x2 + Semáforo LED + Buzzer | Visualización directa de métricas, estado de riesgo y avisos sonoros in situ. |

---

# 05. Arquitectura del Sistema

La arquitectura general de **AQUASENSE** se basa en un paradigma de **Procesamiento en el Edge (Edge Computing)**, donde toda la captura, filtrado de señales, cálculo de tasas hidráulicas y fusión de datos multivariable se realizan de forma local e independiente en el microcontrolador ESP32

---

## Diagrama de la Arquitectura por Capas

El flujo de información y control del sistema está estructurado en tres capas funcionales

<img width="718" height="725" alt="image" src="https://github.com/user-attachments/assets/f06cc738-f4f1-452e-ad43-f0584906230b" />

---

## Descripción de Módulos Operativos

1. **Capa de Sensado:** Captura continua de variables físicas del agua (distancia y nivel del espejo de agua) mediante el sensor ultrasónico, y de la atmósfera (temperatura y presión barométrica) mediante el sensor BMP180 a través del bus I2C.
2. **Capa de Procesamiento (Edge):** El ESP32 ejecuta el bucle principal a intervalos fijos de tiempo. Aplica técnicas de acondicionamiento de señal para determinar el porcentaje de volumen disponible en el reservorio, calcula la tasa de descenso del nivel y evalúa la función ponderada para determinar el nivel de riesgo hídrico.
3. **Capa de Actuación In Situ:** Sin depender de redes inalámbricas ni servicios en la nube, el sistema ejecuta la notificación física directa actualizando la pantalla LCD 16x2 (modo paralelo de 4 bits), encendiendo el LED correspondiente del semáforo (Verde, Amarillo o Rojo) y activando los patrones tonales del buzzer en caso de alerta crítica.

# 06. Diseño de Hardware y Esquemáticos

El diseño del hardware de **AQUASENSE** se enfoca en la robustez de las lecturas analógicas y digitales, la protección ante ambientes húmedos y el consumo eficiente del microcontrolador ESP32.

---

## Pinout y Conexiones del ESP32 (Sincronizado con Simulación Wokwi)

A continuación se detalla el mapeo exacto de pines implementado en la tarjeta **ESP32 DevKit V1**:

| Componente | Tipo de Señal | Pin del Componente | Pin del ESP32 | Descripción / Notas |
| :--- | :--- | :--- | :--- | :--- |
| **HC-SR04 / JSN** | Digital Out | TRIG | **GPIO 5** | Pulso de disparo para el sensor ultrasónico. |
| **HC-SR04 / JSN** | Digital In | ECHO | **GPIO 4** | Lectura del tiempo de retorno del eco. |
| **BMP180** | I2C (SDA) | SDA | **GPIO 21** | Línea de datos del bus I2C. |
| **BMP180** | I2C (SCL) | SCL | **GPIO 22** | Línea de reloj del bus I2C. |
| **LCD 16x2** | Digital Out | RS | **GPIO 13** | Seleccionador de Registro (Modo Paralelo 4-bits). |
| **LCD 16x2** | Digital Out | Enable (E) | **GPIO 14** | Activación de lectura de bus LCD. |
| **LCD 16x2** | Bus Datos | D4, D5, D6, D7 | **GPIO 23, 19, 18, 17** | Líneas de datos para el bus de comunicación en modo paralelo de 4 bits. |
| **LED Verde** | Digital Out | Anodo (+) | **GPIO 25** | Indicador de Estado: Normal / Riesgo Bajo. |
| **LED Amarillo** | Digital Out | Anodo (+) | **GPIO 26** | Indicador de Estado: Advertencia / Precaución. |
| **LED Rojo** | Digital Out | Anodo (+) | **GPIO 27** | Indicador de Estado: Crítico / Alerta Máxima. |
| **Buzzer** | Tono Digital | Positivo (+) | **GPIO 16** | Generación de frecuencia audible mediante `tone()`. |

---

## Diagrama de Alimentación e Integración Eléctrica

* **Línea de 5V (VIN):** Suministrada directamente por la fuente USB para alimentar la retroiluminación y lógica de la pantalla LCD 16x2, el sensor ultrasónico HC-SR04 y la sirena/buzzer.
* **Línea de 3.3V:** Generada por el regulador LDO interno del ESP32 para alimentar la electrónica sensible del sensor barométrico (BMP180).
* **Líneas de Tierra (GND):** Bus común de masa unificado entre todos los periféricos y el microcontrolador.
* **Resistencias de Limitación:** Resistencias de $220\,\Omega$ conectadas en serie al ánodo de cada LED para limitar la corriente por pin a menos de $15\,\text{mA}$.

# 07. Arquitectura de Software y Firmware

El firmware de **AQUASENSE** está diseñado bajo una arquitectura modular y determinista sobre el framework de Arduino para ESP32. Se ejecuta de forma local (Edge Computing) garantizando una tasa de refresco constante sin bloqueos por dependencia de red.

---

## Flujo Principal de Ejecución (`loop`)

El hilo principal del programa se estructura mediante un ciclo iterativo no bloqueante que ejecuta cinco etapas secuenciales:

<img width="753" height="121" alt="image" src="https://github.com/user-attachments/assets/2c46ef9e-de24-461b-b2ed-c349108769e5" />

1. **Lectura Ultrasónica:** Envío de pulso de $10\,\mu\text{s}$ al pin `TRIG` (GPIO 5) y temporización del retorno en `ECHO` (GPIO 4) mediante `pulseIn()`.
2. **Cálculo Hidráulico:** Conversión del tiempo de eco a distancia ($\text{cm}$) para determinar el nivel de agua restante y el porcentaje de capacidad del contenedor.
3. **Lectura Atmosférica:** Muestreo de presión barométrica y temperatura mediante el bus I2C (GPIO 21 y 22) leyendo el sensor BMP180 con la librería `Adafruit_BMP085`.
4. **Motor de Decisiones (Lógica IRH):** Comparación de variables contra umbrales predefinidos para clasificar el nivel de riesgo en tres estados: **NORMAL**, **PRECAUCIÓN** o **CRÍTICO**.
5. **Actuación Periférica:** Actualización inmediata de la pantalla LCD 16x2 (GPIOs 13, 14, 23, 19, 18, 17), encendido del LED correspondiente (GPIOs 25, 26, 27) y modulación de tonos en el buzzer (GPIO 16).

---

## Algoritmo de Evaluación de Riesgo y Estados de Alerta

La lógica de control mapea las lecturas físicas en tres estados operativos definidos por la siguiente matriz de reglas:

| Estado de Alerta | Condición de Disparo (Nivel de Agua) | Estado LED | Patron Audible (Buzzer - GPIO 16) | Mensaje LCD (Fila 2) |
| :--- | :--- | :--- | :--- | :--- |
| **NORMAL** | $\text{Nivel} \ge 60\%$ | Verde (GPIO 25) | Silencio (`noTone()`) | `Estado: NORMAL` |
| **PRECAUCIÓN**| $20\% \le \text{Nivel} < 60\%$ | Amarillo (GPIO 26) | Beep intermitente ($1000\,\text{Hz}$) | `Estado: PRECAUCION`|
| **CRÍTICO** | $\text{Nivel} < 20\%$ | Rojo (GPIO 27) | Tono continuo de alta frecuencia ($2000\,\text{Hz}$) | `ALERTA: CRITICO` |

---

## Módulos e Integración de Librerías

El firmware optimiza el espacio en memoria usando las bibliotecas nativas de hardware para el ESP32:

* `<LiquidCrystal.h>`: Manejo del controlador HD44780 en modo paralelo de 4 bits para reducir el tiempo de transmisión gráfica.
* `<Wire.h>`: Gestión de bajo nivel del protocolo I2C a $100\,\text{kHz}$.
* `<Adafruit_BMP085.h>`: Interfaz para calibración interna y lectura simplificada de presión ($\text{Pa}$) y temperatura ($^\circ\text{C}$).

# 08. Conclusiones y Trabajo Futuro

## Conclusiones Técnicas

1. **Eficiencia del Procesamiento en el Edge:** Se demostró que la plataforma **ESP32 DevKit V1** posee la capacidad de cómputo necesaria para ejecutar algoritmos de acondicionamiento de señal, filtrado de datos y toma de decisiones en tiempo real sin requerir una conexión activa a internet ni dependencia de servidores en la nube, garantizando un tiempo de respuesta in situ inferior a 2 segundos.

2. **Fiabilidad de la Interfaz In Situ:** La integración de un sistema de alerta tripartito (pantalla LCD 16x2, semáforo LED de tres estados y patrones tonales piezoeléctricos) resuelve de manera efectiva la restricción de comunicación en zonas rurales de Sabana Centro, entregando información clara y accionable tanto para la comunidad general como para las autoridades locales.

3. **Optimización de Recursos del Microcontrolador:** La arquitectura modular del firmware permite gestionar la adquisición de datos barométricos vía bus I2C y el control visual mediante bus paralelo de 4 bits sin presentar conflictos de sincronización ni bloqueos en el ciclo principal (`loop`).

---

## Trabajo Futuro y Escalamiento

* **Integración de Sensores Climáticos Adicionales:** Incorporar formalmente en el prototipo físico el sensor de radiación UV (**GUVA-S12SD**) y humedad relativa (**DHT22** o **BME280**) para alimentar una ecuación de evapotranspiración más robusta.
* **Módulo de Registro Local (Data Logging):** Añadir una tarjeta MicroSD o memoria EEPROM externa para almacenar históricos de nivel y presión, permitiendo analizar tendencias de consumo e identificar fugas en el reservorio.
* **Alimentación Autónoma Renovable:** Diseñar una etapa de potencia basada en un panel solar fotovoltaico con batería LiFePO4 y circuito de carga TP4056 para garantizar operación ininterrumpida a la intemperie.
* **Red MESH / LoRa de Largo Alcance:** Implementar un protocolo de comunicación de bajo consumo (como LoRaWAN o ESP-NOW) para interconectar múltiples estaciones AQUASENSE en diferentes puntos de la cuenca sin depender de redes celulares ni internet.
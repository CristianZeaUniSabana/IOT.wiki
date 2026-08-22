# AQUASENSE — Sistema IoT de Monitoreo y Alerta Temprana para Riesgo de Escasez Hídrica

> **Asignatura:** Internet de las Cosas (IoT)  
> **Institución:** Universidad de La Sabana — Facultad de Ingeniería  
> **Semestre:** 2026-2  
> **Docente:** Alejandro Beltrán (@afbeltranp)  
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

<img width="607" height="342" alt="image" src="https://github.com/user-attachments/assets/2d2292f6-b216-48f3-a527-f7e2ad1febc6" />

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

El diseño técnico de **AQUASENSE** se encuentra sujeto a una serie de restricciones obligatorias establecidas por la guía oficial del reto y por el entorno operativo de despliegue
---

## Matriz de Restricciones del Proyecto

| Categoría | Restricción | Justificación / Impacto en el Diseño |
| :--- | :--- | :--- |
| **Técnica (Procesamiento)** | **No usar Raspberry Pi** | El enunciado prohíbe explícitamente el uso de computadores monoplaca tipo Raspberry Pi Se selecciona la plataforma **ESP32 DevKit V1** como sistema embebido de procesamiento Edge |
| **Técnica (Comunicaciones)** | **Notificación exclusivamente *in situ*** | Se prohíbe la dependencia de redes de comunicación físicas o inalámbricas convencionales para la alerta El sistema debe resolver la notificación de manera física (pantalla, LEDs y buzzer): 2, 4]. |
| **Económica** | **Bajo Costo** | El prototipo debe ser viable para comunidades rurales de Sabana Centro Se prioriza el uso de sensores comerciales de bajo costo con acondicionamiento de señal adecuado |
| **Ambiental / Protección** | **Resistencia a humedad e intemperie** | El sensor de nivel estará en contacto cercano con agua y vapor Se selecciona el sensor **JSN-SR04T** (versión impermeabilizada del ultrasónico) en lugar del tradicional HC-SR04 |
| **Física / Espacio** | **Escala de Maqueta** | La validación del prototipo se realiza en una estación de laboratorio a escala reducida (recipiente transparente calibrado con válvula de paso para simular salida de agua) |
| **Temporal** | **Fecha Límite de Entregables** | La Wiki, video y entregables no tangibles deben estar publicados el **22 de agosto de 2026** La sustentación presencial es en la **Semana 6 (24 o 27 de agosto de 2026)** |
| **Regulatoria / Entrega** | **Uso Transparente de IA** | En caso de usar herramientas de Inteligencia Artificial (Gemini, ChatGPT, Claude), es obligatorio incluir una sección dedicada detallando prompts, consultas y protocolos de validación |

---

## Selección Justificada de Componentes Principales

| Componente | Elección Elegida | Razón Técnica de Selección |
| :--- | :--- | :--- |
| **Microcontrolador** | ESP32 DevKit V1 | Capacidad de procesamiento rápida para fusión de datos y costo accesible frente a otras opciones. |
| **Sensor de Nivel** | JSN-SR04T (Ultrasónico IP67) | Transductor sellado resistente a humedad/condensación frente al HC-SR04 estándar. |
| **Sensor Climático** | BME280 (I2C) | Integra Temp, Humedad y Presión en un solo módulo con comunicación digital I2C limpia. |
| **Sensor UV** | GUVA-S12SD | Salida analógica directa proporcional al índice UV solar para calcular evaporación potencial. |

# 05. Arquitectura del Sistema

La arquitectura general de **AQUASENSE** se basa en un paradigma de **Procesamiento en el Edge (Edge Computing)**, donde toda la captura, filtrado de señales, cálculo de tasas hidráulicas y fusión de datos multivariable se realizan de forma local e independiente en el microcontrolador ESP32

---

## Diagrama de la Arquitectura por Capas

El flujo de información y control del sistema está estructurado en tres capas funcionales

[gemini-code-1787320904540.md](https://github.com/user-attachments/files/31308568/gemini-code-1787320904540.md)

---

## Descripción de Módulos Operativos

1. **Capa de Sensado:** Captura continua de variables físicas del agua (distancia/nivel) y atmósfera (temperatura, humedad, presión barométrica y radiación ultravioleta)
2. **Capa de Procesamiento (Edge):** El ESP32 ejecuta el bucle principal a intervalos fijos de tiempo. Aplica técnicas de promediado y filtrado para eliminar ruido acústico del sensor ultrasónico y aplica la fórmula de ponderación del IRH
3. **Capa de Actuación In Situ:** Sin depender de redes inalámbricas ni servicios web

# 06. Diseño de Hardware y Esquemáticos

El diseño del hardware de **AQUASENSE** se enfoca en la robustez de las lecturas analógicas y digitales, la protección ante ambientes húmedos y el consumo eficiente del microcontrolador.

---

## 🔌 Pinout y Conexiones del ESP32

A continuación se detalla el mapeo de pines utilizado en la tarjeta **ESP32 DevKit V1**

| Componente | Tipo de Señal | Pin del Componente | Pin del ESP32 | Descripción / Notas |
| :--- | :--- | :--- | :--- | :--- |
| **JSN-SR04T** | Digital Out | TRIG | **GPIO 5** | Pulso de disparo (10 µs) |
| **JSN-SR04T** | Digital In | ECHO | **GPIO 18** | Lectura del tiempo de retorno del eco |
| **BME280** | I2C (SDA) | SDA | **GPIO 21** | Línea de datos del bus I2C (Dirección 0x76 o 0x77) |
| **BME280** | I2C (SCL) | SCL | **GPIO 22** | Línea de reloj del bus I2C |
| **GUVA-S12SD**| Analógica | OUT | **GPIO 34 (ADC1_CH6)** | Salida analógica proporcional al Índice UV |
| **Pantalla LCD 16x2**| I2C (SDA) | SDA | **GPIO 21** | Comparte el bus I2C con el BME280 |
| **Pantalla LCD 16x2**| I2C (SCL) | SCL | **GPIO 22** | Comparte el bus I2C con el BME280 |
| **LED Verde** | Digital Out | Anodo (+) | **GPIO 2** | Indicador de Estado: Normal / Riesgo Bajo |
| **LED Amarillo**| Digital Out | Anodo (+) | **GPIO 4** | Indicador de Estado: Precaución / Riesgo Medio |
| **LED Rojo** | Digital Out | Anodo (+) | **GPIO 15** | Indicador de Estado: Alerta / Crítico |
| **Buzzer** | PWM / Digital | Positivo (+) | **GPIO 19** | Generación de patrones de tono audible |

---

## ⚡ Diagrama de Alimentación e Integración Eléctrica

* **Línea de VCC:** 5V suministrados mediante puerto USB o regulador externo para alimentar el módulo JSN-SR04T, el Buzzer y el Display LCD (requieren 5V para correcto funcionamiento de retroiluminación y ultrasonido)
* **Línea de 3.3V:** Generada por el regulador LDO interno del ESP32 para alimentar los sensores BME280 y GUVA-S12SD
* **Línea de Tierra (GND):** Bus común de tierra unificado entre todos los sensores, actuadores y la tarjeta ESP32
* **Resistencias de Limitación:** Resistencias de $220\,\Omega$ conectadas en serie a cada uno de los LEDs del semáforo para limitar la corriente emitida por los GPIOs del ESP32

---

## Consideraciones del Sensor de Nivel JSN-SR04T

A diferencia del sensor HC-SR04, el módulo **JSN-SR04T** cuenta con un transductor ultrasónico piezoeléctrico hermético (grado de protección IP67) Posee una distancia mínima de medición "zona ciega" de 20 cm, por lo que el sensor debe montarse a una altura superior respecto al nivel máximo que alcanzará el recipiente/maqueta para garantizar mediciones precisas y sin puntos ciegos

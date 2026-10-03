<html><body>
<!--StartFragment--><html><head></head><body><h1>AQUASENSE — Sistema IoT de Monitoreo y Alerta Hídrica (Challenge #2)</h1>
<hr>
<h2>Índice</h2>
<ol>
<li><a href="#1-resumen-general-motivaci%C3%B3n-y-justificaci%C3%B3n">Resumen general, motivación y justificación</a></li>
<li><a href="#2-equipo-y-roles">Equipo y roles</a></li>
<li><a href="#3-requisitos">Requisitos</a></li>
<li><a href="#4-restricciones-de-dise%C3%B1o">Restricciones de diseño</a></li>
<li><a href="#5-arquitectura-del-sistema">Arquitectura del sistema</a></li>
<li><a href="#6-dise%C3%B1o-de-hardware-y-pinout">Diseño de hardware y pinout</a></li>
<li><a href="#7-arquitectura-de-software-y-estructura-del-firmware">Arquitectura de software y estructura del firmware</a></li>
<li><a href="#8-tablero-de-control-web">Tablero de control web</a></li>
<li><a href="#9-madurez-del-prototipo-y-despliegue">Madurez del prototipo y despliegue</a></li>
<li><a href="#10-modelo-de-negocio-y-propuesta-de-valor">Modelo de negocio y propuesta de valor</a></li>
<li><a href="#11-mejoras-respecto-al-challenge-1">Mejoras respecto al Challenge #1</a></li>
<li><a href="#12-conclusiones-retos-y-trabajo-futuro">Conclusiones, retos y trabajo futuro</a></li>
<li><a href="#13-referencias">Referencias</a></li>
</ol>
<hr>
<h2>1. Resumen general, motivación y justificación</h2>
<h3>Resumen</h3>
<p><strong>AQUASENSE</strong> es un prototipo funcional de bajo costo para monitorear la disponibilidad y el riesgo de escasez de agua en puntos críticos de almacenamiento (tanques y reservorios) de la región <strong>Sabana Centro (Cundinamarca)</strong>.</p>
<p>El sistema mide el nivel de agua con un sensor ultrasónico y la radiación UV con un sensor analógico, y fusiona estas señales en el borde (Edge, sobre un <strong>ESP32</strong>) para calcular un <strong>índice de riesgo</strong>, un <strong>estado de alerta</strong> y un <strong>índice de evaporación potencial (IEP)</strong>. La información se entrega por dos vías:</p>
<ul>
<li><strong>In situ:</strong> pantalla LCD 16x2, semáforo de LEDs (verde / amarillo / rojo) y buzzer.</li>
<li><strong>Tablero de control:</strong> servidor web embebido en el propio ESP32, accesible solo desde la red WLAN de la zona, con valor actual, histórico reciente y botón para silenciar la alarma. <strong>No se usa MQTT ni la nube.</strong></li>
</ul>
<h3>Motivación</h3>
<p>La confirmación oficial del inicio anticipado del Fenómeno de El Niño por parte del Gobierno Nacional y el IDEAM ha agravado la vulnerabilidad hídrica de la Sabana de Bogotá y Cundinamarca: menos precipitación en las cuencas altas y mayor evaporación potencial por radiación solar. La CAR ha identificado 20 municipios en riesgo extremo de desabastecimiento hídrico, y los escenarios de riesgo tipificados para la región incluyen el desabastecimiento de agua potable y la caída crítica de niveles en embalses.</p>
<h3>Justificación</h3>
<p>Las redes institucionales cubren puntos estratégicos grandes, pero no todos los puntos críticos locales. Faltan herramientas comunitarias que crucen variables hidráulicas y atmosféricas en tiempo real. AQUASENSE propone una solución local, económica y replicable que complementa a las redes institucionales y permite a autoridades y operadores de acueducto decidir de forma anticipada sobre protección y administración del recurso hídrico.</p>
<h3>Pregunta guía</h3>
<blockquote>
<p><em>¿Cómo diseñar un sistema IoT que mida y analice en tiempo real el nivel y/o caudal del agua, la evaporación potencial y variables meteorológicas (radiación solar, temperatura, humedad y presión atmosférica) en la región Sabana Centro, que combine múltiples señales ambientales críticas mediante lógica de fusión para generar alertas válidas y emita alertas tempranas "in situ" y en un "tablero de control" local a las autoridades locales de manera efectiva?</em></p>
</blockquote>
<h3>Comprensión del reto</h3>

Pregunta | Respuesta del equipo
-- | --
El reto en una frase | Diseño de un sistema IoT de bajo costo para monitorear el nivel del agua y las condiciones ambientales, generando alertas y mostrando los valores en un tablero.
¿Quién usa el sistema? | Autoridades locales y personas encargadas del monitoreo hídrico / acueducto.
¿Qué decisión habilita? | Protección y administración del recurso hídrico.
Criterio de éxito | Se pueden medir y evidenciar las variables y se activa la alarma cuando corresponde.


<hr>
<h2>12. Conclusiones, retos y trabajo futuro</h2>
<h3>12.1 Conclusiones</h3>
<ol>
<li>El ESP32 permite ejecutar la fusión de datos y servir un tablero web local sin nube ni MQTT.</li>
<li>La notificación combinada (LCD, semáforo, buzzer y tablero) cubre tanto a la comunidad como a las autoridades.</li>
<li>La lógica de estados considera nivel bajo y nivel alto como situaciones de riesgo.</li>
</ol>
<h3>12.2 Retos presentados</h3>
<ul>
<li>Integrar la medición con el servidor web sin bloquear la atención de clientes (la lectura con <code>pulseIn</code> puede bloquear hasta 30 ms).</li>
<li>Con el periodo de muestreo actual de 5 s, la latencia de la alarma local puede superar el objetivo de 2 s; hay que reducir el periodo o disparar la alarma desde una tarea de adquisición más rápida.</li>
<li>Adaptar el nivel de 5 V del ECHO al ESP32 (divisor de tensión).</li>
<li>Calibrar el sensor ultrasónico frente a una referencia real.</li>
</ul>
<h3>12.3 Trabajo futuro</h3>
<ul>
<li>Integrar la lectura del <strong>BME280</strong> al firmware y usar temperatura, humedad y presión en la fusión y en el cálculo de la evaporación potencial.</li>
<li>Implementar la tarea de medición en un núcleo independiente (FreeRTOS).</li>
<li>Login HTTP básico y/o lista blanca de IP/MAC; mover las credenciales Wi-Fi fuera del código fuente.</li>
<li>Gráficas con Chart.js, WebSocket y archivos servidos desde LittleFS.</li>
<li>Reconexión automática de Wi-Fi sin bloquear el arranque.</li>
<li>Medición de caudal.</li>
<li>Alimentación autónoma con panel solar y batería; registro histórico persistente.</li>
</ul>
<hr>
<h2>13. Referencias</h2>
<ol>
<li>Ministerio de Ambiente y Desarrollo Sostenible, "Gobierno confirma inicio del fenómeno de El Niño y alerta sobre su alcance," Minambiente, Bogotá, Colombia, 2026.</li>
<li>Caracol Radio, "Fenómeno del Niño: los municipios en Cundinamarca con mayor riesgo de desabastecimiento de agua," Caracol Radio Bogotá, 2026.</li>
<li>Infobae, "Fenómeno de El Niño en Colombia: estos son los 16 escenarios de riesgo que podría vivir Bogotá," Infobae Colombia, 2026.</li>
<li>Gobernación de Cundinamarca, "Plan de Contingencia para el Fenómeno de El Niño," UAEGRD, Bogotá, Colombia, 2026.</li>
</ol></body></html><!--EndFragment-->
</body>
</html># AQUASENSE — Sistema IoT de Monitoreo y Alerta Hídrica (Challenge #2)

---

## Índice

1. [[Resumen general, motivación y justificación](https://github.com/CristianZeaUniSabana/IOT/wiki/Sistema-IoT-de-Monitoreo-y-Alerta-Temprana-para-Riesgo-de-Escasez-H%C3%ADdrica/_edit#1-resumen-general-motivaci%C3%B3n-y-justificaci%C3%B3n)](#1-resumen-general-motivación-y-justificación)
2. [[Equipo y roles](https://github.com/CristianZeaUniSabana/IOT/wiki/Sistema-IoT-de-Monitoreo-y-Alerta-Temprana-para-Riesgo-de-Escasez-H%C3%ADdrica/_edit#2-equipo-y-roles)](#2-equipo-y-roles)
3. [[Requisitos](https://github.com/CristianZeaUniSabana/IOT/wiki/Sistema-IoT-de-Monitoreo-y-Alerta-Temprana-para-Riesgo-de-Escasez-H%C3%ADdrica/_edit#3-requisitos)](#3-requisitos)
4. [[Restricciones de diseño](https://github.com/CristianZeaUniSabana/IOT/wiki/Sistema-IoT-de-Monitoreo-y-Alerta-Temprana-para-Riesgo-de-Escasez-H%C3%ADdrica/_edit#4-restricciones-de-dise%C3%B1o)](#4-restricciones-de-diseño)
5. [[Arquitectura del sistema](https://github.com/CristianZeaUniSabana/IOT/wiki/Sistema-IoT-de-Monitoreo-y-Alerta-Temprana-para-Riesgo-de-Escasez-H%C3%ADdrica/_edit#5-arquitectura-del-sistema)](#5-arquitectura-del-sistema)
6. [[Diseño de hardware y pinout](https://github.com/CristianZeaUniSabana/IOT/wiki/Sistema-IoT-de-Monitoreo-y-Alerta-Temprana-para-Riesgo-de-Escasez-H%C3%ADdrica/_edit#6-dise%C3%B1o-de-hardware-y-pinout)](#6-diseño-de-hardware-y-pinout)
7. [[Arquitectura de software y estructura del firmware](https://github.com/CristianZeaUniSabana/IOT/wiki/Sistema-IoT-de-Monitoreo-y-Alerta-Temprana-para-Riesgo-de-Escasez-H%C3%ADdrica/_edit#7-arquitectura-de-software-y-estructura-del-firmware)](#7-arquitectura-de-software-y-estructura-del-firmware)
8. [[Tablero de control web](https://github.com/CristianZeaUniSabana/IOT/wiki/Sistema-IoT-de-Monitoreo-y-Alerta-Temprana-para-Riesgo-de-Escasez-H%C3%ADdrica/_edit#8-tablero-de-control-web)](#8-tablero-de-control-web)
9. [[Madurez del prototipo y despliegue](https://github.com/CristianZeaUniSabana/IOT/wiki/Sistema-IoT-de-Monitoreo-y-Alerta-Temprana-para-Riesgo-de-Escasez-H%C3%ADdrica/_edit#9-madurez-del-prototipo-y-despliegue)](#9-madurez-del-prototipo-y-despliegue)
10. [[Modelo de negocio y propuesta de valor](https://github.com/CristianZeaUniSabana/IOT/wiki/Sistema-IoT-de-Monitoreo-y-Alerta-Temprana-para-Riesgo-de-Escasez-H%C3%ADdrica/_edit#10-modelo-de-negocio-y-propuesta-de-valor)](#10-modelo-de-negocio-y-propuesta-de-valor)
11. [[Mejoras respecto al Challenge #1](https://github.com/CristianZeaUniSabana/IOT/wiki/Sistema-IoT-de-Monitoreo-y-Alerta-Temprana-para-Riesgo-de-Escasez-H%C3%ADdrica/_edit#11-mejoras-respecto-al-challenge-1)](#11-mejoras-respecto-al-challenge-1)
12. [[Conclusiones, retos y trabajo futuro](https://github.com/CristianZeaUniSabana/IOT/wiki/Sistema-IoT-de-Monitoreo-y-Alerta-Temprana-para-Riesgo-de-Escasez-H%C3%ADdrica/_edit#12-conclusiones-retos-y-trabajo-futuro)](#12-conclusiones-retos-y-trabajo-futuro)
13. [[Referencias](https://github.com/CristianZeaUniSabana/IOT/wiki/Sistema-IoT-de-Monitoreo-y-Alerta-Temprana-para-Riesgo-de-Escasez-H%C3%ADdrica/_edit#13-referencias)](#13-referencias)

---

## 1. Resumen general, motivación y justificación

### Resumen

**AQUASENSE** es un prototipo funcional de bajo costo para monitorear la disponibilidad y el riesgo de escasez de agua en puntos críticos de almacenamiento (tanques y reservorios) de la región **Sabana Centro (Cundinamarca)**.

El sistema mide el nivel de agua con un sensor ultrasónico y la radiación UV con un sensor analógico, y fusiona estas señales en el borde (Edge, sobre un **ESP32**) para calcular un **índice de riesgo**, un **estado de alerta** y un **índice de evaporación potencial (IEP)**. La información se entrega por dos vías:

- **In situ:** pantalla LCD 16x2, semáforo de LEDs (verde / amarillo / rojo) y buzzer.
- **Tablero de control:** servidor web embebido en el propio ESP32, accesible solo desde la red WLAN de la zona, con valor actual, histórico reciente y botón para silenciar la alarma. **No se usa MQTT ni la nube.**

### Motivación

La confirmación oficial del inicio anticipado del Fenómeno de El Niño por parte del Gobierno Nacional y el IDEAM ha agravado la vulnerabilidad hídrica de la Sabana de Bogotá y Cundinamarca: menos precipitación en las cuencas altas y mayor evaporación potencial por radiación solar. La CAR ha identificado 20 municipios en riesgo extremo de desabastecimiento hídrico, y los escenarios de riesgo tipificados para la región incluyen el desabastecimiento de agua potable y la caída crítica de niveles en embalses.

### Justificación

Las redes institucionales cubren puntos estratégicos grandes, pero no todos los puntos críticos locales. Faltan herramientas comunitarias que crucen variables hidráulicas y atmosféricas en tiempo real. AQUASENSE propone una solución local, económica y replicable que complementa a las redes institucionales y permite a autoridades y operadores de acueducto decidir de forma anticipada sobre protección y administración del recurso hídrico.

### Pregunta guía

> *¿Cómo diseñar un sistema IoT que mida y analice en tiempo real el nivel y/o caudal del agua, la evaporación potencial y variables meteorológicas (radiación solar, temperatura, humedad y presión atmosférica) en la región Sabana Centro, que combine múltiples señales ambientales críticas mediante lógica de fusión para generar alertas válidas y emita alertas tempranas "in situ" y en un "tablero de control" local a las autoridades locales de manera efectiva?*

### Comprensión del reto

| Pregunta | Respuesta del equipo |
| :--- | :--- |
| El reto en una frase | Diseño de un sistema IoT de bajo costo para monitorear el nivel del agua y las condiciones ambientales, generando alertas y mostrando los valores en un tablero. |
| ¿Quién usa el sistema? | Autoridades locales y personas encargadas del monitoreo hídrico / acueducto. |
| ¿Qué decisión habilita? | Protección y administración del recurso hídrico. |
| Criterio de éxito | Se pueden medir y evidenciar las variables y se activa la alarma cuando corresponde. |

---

## 2. Equipo y roles

| Integrante | Rol | GitHub |
| :--- | :--- | :--- |
| Ana Sofía Rodríguez Ferro | Construcción y prueba del prototipo | AnaSofia64 |
| Cristian Camilo Zea Quiñones | Construcción de la wiki | CristianZeaUniSabana |
| Juan Esteban Ramírez Hermosa | Arquitectura y parte de la wiki | Juanr123xyz |

---

## 3. Requisitos

### 3.1 Requisitos funcionales

| Código | Categoría | Requisito | Estado |
| :--- | :--- | :--- | :---: |
| **RF-01** | Sensado hidráulico | Medir el nivel del agua con sensor ultrasónico (JSN-SR04T en el prototipo físico; HC-SR04 en simulación). | Implementado |
| **RF-02** | Evaporación | Estimar un índice de evaporación potencial a partir de la pérdida de nivel entre mediciones y la radiación UV. | Implementado |
| **RF-03** | Sensado ambiental | Medir temperatura, humedad y presión con el BME280 (I2C). | Cableado; pendiente en firmware |
| **RF-04** | Radiación | Medir radiación UV con el sensor GUVA-S12SD (ADC). | Implementado |
| **RF-05** | Fusión de datos | Combinar las señales en un índice de riesgo (0–100) y un estado de alerta. | Implementado con nivel y UV; pendiente temperatura, humedad y presión |
| **RF-06** | Visualización in situ | Mostrar nivel, estado y riesgo en LCD 16x2. | Implementado |
| **RF-07** | Semáforo | Indicar el estado con LED verde, amarillo y rojo. | Implementado |
| **RF-08** | Alarma sonora | Patrones de buzzer según gravedad, silenciables desde el tablero. | Implementado |
| **RF-09** | Tablero web | Servidor web embebido con valor actual, histórico reciente y silenciado de alarma. | Implementado |
| **RF-10** | Acceso restringido | Permitir el acceso al tablero solo a dispositivos de la WLAN autorizada. | Implementado (validación por subred); login pendiente |
| **RF-11** | Medición concurrente | Ejecutar la medición en un hilo/ISR distinto al principal. | Pendiente (ver §7.5) |
| **RF-12** | Caudal | Medir caudal. | Por evaluar cuando se disponga del componente |

### 3.2 Requisitos no funcionales

| Código | Categoría | Requisito |
| :--- | :--- | :--- |
| **RNF-01** | Sin nube ni MQTT | El sistema opera dentro de la WLAN local, sin MQTT ni servicios en la nube. |
| **RNF-02** | Tiempo de respuesta | Latencia local (LCD/LED/buzzer) < 2 s y actualización del tablero < 5 s. *Nota: el periodo de muestreo actual es de 5 s; debe reducirse para garantizar el objetivo local (ver §12.2).* |
| **RNF-03** | Claridad | La interfaz debe ser entendible por personal sin entrenamiento técnico. |
| **RNF-04** | Modularidad | Firmware organizado en funciones independientes para calibrar o añadir sensores. |
| **RNF-05** | Bajo costo | Costo aproximado de 30 a 60 USD por unidad. |
| **RNF-06** | Robustez | Manejo de lecturas fuera de rango y de pérdida de WLAN. |

---

## 4. Restricciones de diseño

| Tipo | Restricción | Implicación de diseño |
| :--- | :--- | :--- |
| Técnica · MCU | Microcontrolador de libre elección, **no** Raspberry Pi. | Se usa **ESP32 DevKit V1** porque integra Wi-Fi (servidor web y WLAN) y tiene suficientes pines ADC/GPIO. Firmware en C++ (Arduino IDE). |
| Técnica · Concurrencia | La medición debe correr en una ISR o en un hilo distinto al principal. | Se planea una tarea FreeRTOS de adquisición en un núcleo y el servidor web en el otro, para que el servidor no se bloquee esperando sensores. |
| Técnica · In situ | Alarma física y visualización en el dispositivo. | LCD 16x2, semáforo de LEDs y buzzer. |
| Técnica · Tablero | Servidor web embebido, solo WLAN, valor actual + histórico, sin MQTT. | Servidor HTTP en el ESP32 con histórico circular en RAM y validación de IP del cliente. |
| Económica | Bajo costo. | Se reutilizan componentes de cursos anteriores y se prioriza hardware económico. |
| Producto | Prototipo terminado y listo para instalar. | Carcasa, alimentación y cableado ordenado; no se entrega un montaje suelto en protoboard. |
| Regulatoria / seguridad | Seguridad eléctrica, protección de datos. | Conexiones y componentes eléctricos no expuestos; acceso al tablero restringido. |
| Espacio / montaje | Ocupar el mínimo espacio. | Diseño compacto con sensor ultrasónico sobre el recipiente. |
| Escalabilidad | Replicar a varios puntos. | Solo cambian ubicación, configuración (distancias de calibración) y sensores. |
| Muestreo | No sobrecargar el ESP32. | Periodo de muestreo fijo y histórico acotado. |

---

## 5. Arquitectura del sistema

### 5.1 Diagrama de bloques de hardware

```mermaid
flowchart LR
    subgraph SENS["Sensado"]
        US["JSN-SR04T<br/>Nivel (TRIG/ECHO)"]
        UV["GUVA-S12SD<br/>UV (ADC)"]
        BME["BME280<br/>T / HR / P (I2C)"]
    end
    subgraph PROC["Procesamiento"]
        ESP["ESP32 DevKit V1<br/>Fusión + Servidor web"]
    end
    subgraph ACT["Actuación in situ"]
        LCD["LCD 16x2"]
        LED["LEDs V/A/R"]
        BUZ["Buzzer"]
    end
    subgraph NET["Red local"]
        WLAN["WLAN de la zona"]
        DASH["Tablero web<br/>(PC / celular)"]
    end
    US --> ESP
    UV --> ESP
    BME -. "pendiente en firmware" .-> ESP
    ESP --> LCD
    ESP --> LED
    ESP --> BUZ
    ESP <--> WLAN
    WLAN <--> DASH
    PWR["Alimentación USB / batería"] --> ESP
```

### 5.2 Diagrama de bloques de software

```mermaid
flowchart TD
    A["loop()"] --> B["server.handleClient()"]
    A --> C["actuadores()<br/>LEDs + buzzer"]
    A --> D{"¿Pasaron 5 s?"}
    D -- Sí --> E["realizarMedicion()"]
    E --> F["leerDistancia()"]
    F --> G["calcularNivel()"]
    G --> H["leerUV()"]
    H --> I["calcularRiesgo()"]
    I --> J["calcularEstado()"]
    J --> K["calcularEvaporacion()"]
    K --> L["guardarHistorial()"]
    L --> M["actualizarLCD()"]
    B --> N["paginaPrincipal() / silenciarAlarma()"]
    N --> O{"accesoPermitido()"}
```

### 5.3 Capas

1. **Sensado:** nivel del agua (ultrasonido), radiación UV (ADC) y, en hardware, variables atmosféricas (BME280 por I2C).
2. **Procesamiento (Edge):** el ESP32 convierte lecturas a nivel porcentual, calcula riesgo, estado e IEP, y atiende el servidor web.
3. **Actuación / notificación:** LCD, LEDs y buzzer en sitio; tablero web en la WLAN.

---

## 6. Diseño de hardware y pinout

### 6.1 Tabla de conexiones (ESP32 DevKit V1)

| Componente | Pin del componente | Pin del ESP32 |
| :--- | :--- | :--- |
| **BME280** | SDA | GPIO 21 |
| | SCL | GPIO 22 |
| | VCC | 3.3 V |
| | GND | GND |
| **JSN-SR04T** | TRIG | GPIO 5 |
| | ECHO | GPIO 4 **mediante divisor de tensión** |
| | VCC | 5 V |
| | GND | GND |
| **GUVA-S12SD** | OUT | GPIO 34 (ADC) |
| | VCC | 3.3 V |
| | GND | GND |
| **LCD 16x2 (modo 4 bits)** | RS | GPIO 13 |
| | E | GPIO 14 |
| | D4 | GPIO 23 |
| | D5 | GPIO 19 |
| | D6 | GPIO 18 |
| | D7 | GPIO 17 |
| | RW | GND |
| | VDD | 5 V |
| **LED verde** | Ánodo | GPIO 25 + resistencia |
| **LED amarillo** | Ánodo | GPIO 26 + resistencia |
| **LED rojo** | Ánodo | GPIO 27 + resistencia |
| **Buzzer** | + | GPIO 32 |

### 6.2 Notas eléctricas

- **Divisor en ECHO:** el JSN-SR04T se alimenta a 5 V y su salida ECHO es de 5 V, mientras que los GPIO del ESP32 toleran 3.3 V. El divisor resistivo protege el pin GPIO 4.
- **GUVA-S12SD:** se alimenta a 3.3 V para que la salida analógica no supere el rango del ADC del ESP32. GPIO 34 es solo entrada, adecuado para esta función.
- **BME280:** alimentado a 3.3 V, bus I2C en los pines por defecto del ESP32 (21/22).
- **LCD:** RW a GND (solo escritura), alimentación lógica a 5 V.
- **LEDs:** una resistencia en serie por LED para limitar la corriente.
- **Tierra común** para todos los periféricos y el microcontrolador.
- **Cambio frente al Challenge #1:** el buzzer pasó a **GPIO 32** y se incorporó el sensor UV en **GPIO 34**; la wiki anterior listaba el buzzer en GPIO 16 y el BMP180 como sensor atmosférico, que fue sustituido por el **BME280** (agrega humedad).

---

## 7. Arquitectura de software y estructura del firmware

El firmware está escrito en C++ para Arduino (ESP32) y usa las librerías `WiFi.h`, `WebServer.h` y `LiquidCrystal.h`.

### 7.1 Estructura del archivo

| # | Sección | Contenido |
| :-: | :--- | :--- |
| 1 | Sensor ultrasónico | Definición del sensor usado (HC-SR04 en código/simulación). |
| 2 | WiFi | SSID y contraseña de la WLAN. |
| 3 | Pines | TRIG 5, ECHO 4, UV 34, LEDs 25/26/27, buzzer 32. |
| 4 | LCD | `LiquidCrystal lcd(13, 14, 23, 19, 18, 17)`. |
| 5 | Tanque | `DISTANCIA_VACIO = 30 cm`, `DISTANCIA_LLENO = 10 cm`. |
| 6 | Servidor | `WebServer server(80)`. |
| 7 | Variables | `distancia`, `nivel`, `uvADC`, `uvVoltaje`, `riesgo`, `estado`. |
| 8 | Histórico | `struct Registro` y buffer circular de `MAX_HISTORIAL = 20`. |
| 9 | Evaporación | `nivelAnterior`, `indiceEvaporacion`. |
| 10 | Alarma | `alarmaSilenciada`. |
| 11 | Funciones | Ver tabla 7.2. |

### 7.2 Funciones (módulos)

| Función | Responsabilidad |
| :--- | :--- |
| `leerDistancia()` | Dispara pulso de 10 µs en TRIG, mide ECHO con `pulseIn` (timeout 30 ms) y convierte a cm; retorna −1 si no hay eco. |
| `calcularNivel(d)` | Convierte distancia a porcentaje con la calibración vacío/lleno y limita a 0–100 %. |
| `leerUV()` | Lee ADC (0–4095) y calcula voltaje (0–3.3 V). |
| `calcularRiesgo()` | Suma puntos por nivel y por UV (máx. 100). |
| `calcularEstado()` | Asigna NORMAL / ADVERTENCIA / CRITICO según el nivel. |
| `calcularEvaporacion()` | Calcula el IEP a partir de la pérdida de nivel y el UV. |
| `actuadores()` | Controla LEDs y buzzer según el estado y si la alarma está silenciada. |
| `guardarHistorial()` | Guarda la muestra en el buffer circular. |
| `actualizarLCD()` | Muestra nivel, estado y riesgo. |
| `accesoPermitido()` | Verifica conexión Wi-Fi y que el cliente esté en la misma subred /24. |
| `accesoDenegado()` | Responde HTTP 403. |
| `paginaPrincipal()` | Genera el HTML del tablero. |
| `silenciarAlarma()` | Silencia buzzer (POST `/silenciar`) y redirige a `/`. |
| `realizarMedicion()` | Orquesta todo el ciclo de medición; muestra error en LCD si falla el ultrasonido. |
| `setup()` / `loop()` | Inicialización, conexión Wi-Fi, rutas del servidor y ciclo principal. |

### 7.3 Ciclo principal

`loop()` atiende continuamente al servidor y actualiza los actuadores (para que el patrón intermitente del buzzer no dependa del muestreo) y ejecuta `realizarMedicion()` **cada 5 segundos**.

### 7.4 Lógica de fusión, estados y alarmas

**Nivel de agua (a partir de la calibración del tanque de demostración):**

$$\text{nivel}\,(\%) = \frac{D_{vacío} - d}{D_{vacío} - D_{lleno}} \times 100,\qquad D_{vacío}=30\,\text{cm},\; D_{lleno}=10\,\text{cm}$$

El sensor está a 30 cm del fondo y el tanque de demostración mide 20 cm; con el tanque lleno quedan 10 cm entre el sensor y el agua.

**Estados (se consideran críticos tanto el nivel muy bajo como el muy alto, por riesgo de desabastecimiento y de desborde):**

| Nivel | Estado | Puntos de riesgo por nivel | LED | Buzzer |
| :--- | :--- | :-: | :--- | :--- |
| < 20 % | **CRITICO** | 60 | Rojo | Tono continuo a 1200 Hz |
| 20 – 40 % | **ADVERTENCIA** | 35 | Amarillo | Intermitente a 700 Hz (ciclo de 700 ms) |
| 40 – 60 % | **NORMAL** | 0 | Verde | Silencio |
| 60 – 80 % | **ADVERTENCIA** | 35 | Amarillo | Intermitente a 700 Hz |
| ≥ 80 % | **CRITICO** | 60 | Rojo | Tono continuo a 1200 Hz |

**Aporte de la radiación UV al riesgo (lectura ADC):**

| UV (ADC) | Puntos |
| :--- | :-: |
| < 2000 | 0 |
| 2000 – 2999 | +5 |
| ≥ 3000 | +10 |

El **riesgo** es la suma de ambos aportes, limitado a 100.

**Índice de evaporación potencial (IEP):**

$$IEP = 0.70 \cdot \frac{P}{20}\cdot 100 + 0.30 \cdot \frac{ADC_{UV}}{4095}\cdot 100,\qquad P = \text{pérdida de nivel entre mediciones (\%)}$$

Con `P < 1 %` se considera ruido y se toma 0; con `P > 20 %` se satura en 20. El IEP se limita a 0–100.

**Silenciado:** desde el tablero se silencia el buzzer; los LEDs siguen indicando el estado.

**Manejo de error:** si el ultrasonido no devuelve eco, el LCD muestra "Sensor US ERROR / Revise ECHO/TRIG", se apaga el buzzer y el ciclo no actualiza nivel ni histórico.

### 7.5 Concurrencia (requisito del enunciado)

La versión actual ejecuta la medición dentro de `loop()` cada 5 s, junto con `server.handleClient()`. El enunciado exige que la medición corra en una ISR o hilo distinto.

**Diseño objetivo:** una tarea FreeRTOS (`xTaskCreatePinnedToCore`) en un núcleo dedicada a muestrear sensores y calcular la fusión, y el servidor web y la LCD en el otro núcleo, compartiendo datos mediante variables protegidas (mutex). **Estado: pendiente de implementar.**

---

## 8. Tablero de control web

- **Aloja:** servidor `WebServer` en el puerto 80 del ESP32, dentro de la WLAN.
- **Rutas:**

| Ruta | Método | Función |
| :--- | :--- | :--- |
| `/` | GET | Tablero principal. |
| `/silenciar` | POST | Silenciar alarma y regresar al tablero. |

- **Contenido del tablero:**
  - **Valor actual:** nivel (%), distancia (cm), UV (ADC), riesgo, estado e IEP.
  - **Sensor:** tipo de sensor ultrasónico.
  - **Histórico:** tabla de las últimas 20 muestras (tiempo, nivel, UV, riesgo, IEP), con buffer circular que sobrescribe la más antigua.
  - **Alarma:** estado (activa/silenciada) y botón *Silenciar alarma*.
- **Actualización:** la página se recarga automáticamente cada 10 s (`meta refresh`).
- **Control de acceso:** `accesoPermitido()` exige conexión a la WLAN y que la IP del cliente comparta los 3 primeros octetos con la IP del ESP32 (subred /24). Si no, responde **403 Acceso denegado**.
- **Mejoras planificadas:** login HTTP básico, gráficas con Chart.js, actualización por WebSocket y servir los archivos web desde LittleFS.

---

## 9. Madurez del prototipo y despliegue

| Aspecto | Decisión |
| :--- | :--- |
| Punto crítico | Tanque de demostración a escala que simula un reservorio de campo. |
| Calibración física | Sensor a 30 cm del fondo; tanque de 20 cm; 10 cm de distancia con tanque lleno. |
| Carcasa | Caja que protege el ESP32 y las conexiones del agua, polvo y humedad; el sensor ultrasónico y el sensor UV quedan expuestos sin comprometer la protección. |
| Alimentación | USB; para campo se analiza batería o panel solar. |
| Conectividad | El ESP32 se conecta a la WLAN de la zona; debe ubicarse dentro de su cobertura. |
| Instalación y mantenimiento | Zona de fácil acceso para mantenimiento, con seguridad física contra manipulación no autorizada. |
| Escalabilidad | Replicable cambiando ubicación, calibración (`DISTANCIA_VACIO`, `DISTANCIA_LLENO`) y sensores. |

---

## 10. Modelo de negocio y propuesta de valor

| Elemento | Descripción |
| :--- | :--- |
| **Problema** | En Sabana Centro no hay monitoreo continuo y de bajo costo de puntos críticos de agua, lo que dificulta reaccionar a tiempo ante niveles críticos o evaporación acelerada. |
| **Propuesta de valor** | Sistema IoT de bajo costo que mide nivel de agua y variables ambientales, alerta in situ y en un tablero web local, sin depender de infraestructura costosa. |
| **Complemento a redes institucionales** | Amplía la cobertura a puntos locales no supervisados, sin celular, nube ni MQTT. |
| **Costo aproximado** | Entre 30 y 60 USD por unidad. |
| **Clientes / pagadores** | Acueductos veredales y municipales, alcaldías y CAR, con apoyo comunitario para el mantenimiento básico. |
| **Mensaje clave** | Convertimos cualquier tanque o reservorio en un punto inteligente: mide nivel y clima en tiempo real, avisa localmente y en un tablero web, y permite proteger el recurso antes de que la escasez se vuelva crisis. |

---

## 11. Mejoras respecto al Challenge #1

| Deficiencia / retroalimentación del Ch1 | Acción de mejora | Cómo se evidencia |
| :--- | :--- | :--- |
| El sistema se enfocaba en medir y mostrar datos localmente. | Servidor web embebido y tablero consultable desde la WLAN. | Capturas del tablero y video con acceso desde un dispositivo en la WLAN. |
| No había histórico. | Buffer circular de las últimas 20 mediciones, visible en el tablero. | Tabla del histórico en el tablero. |
| La medición podía interferir con otras funciones. | Separar la lectura de sensores en una tarea/hilo propio (en desarrollo, ver §7.5). | Código y prueba con el servidor activo durante la medición. |
| La alerta necesitaba mejor integración. | Lógica de estados, riesgo e IEP relacionada con los valores medidos; silenciado desde el tablero. | Prueba subiendo/bajando el nivel y viendo la alerta. |
| El montaje físico podía estar más organizado. | Mejor distribución, protección de conexiones y carcasa. | Fotos y video del prototipo terminado. |
| Sensor atmosférico limitado (BMP180). | Se reemplaza por BME280 (temperatura, humedad y presión) y se añade el sensor UV GUVA-S12SD. | Pinout (§6) y lecturas. |

---

## 12. Conclusiones, retos y trabajo futuro

### 12.1 Conclusiones

1. El ESP32 permite ejecutar la fusión de datos y servir un tablero web local sin nube ni MQTT.
2. La notificación combinada (LCD, semáforo, buzzer y tablero) cubre tanto a la comunidad como a las autoridades.
3. La lógica de estados considera nivel bajo y nivel alto como situaciones de riesgo.

### 12.2 Retos presentados

- Integrar la medición con el servidor web sin bloquear la atención de clientes (la lectura con `pulseIn` puede bloquear hasta 30 ms).
- Con el periodo de muestreo actual de 5 s, la latencia de la alarma local puede superar el objetivo de 2 s; hay que reducir el periodo o disparar la alarma desde una tarea de adquisición más rápida.
- Adaptar el nivel de 5 V del ECHO al ESP32 (divisor de tensión).
- Calibrar el sensor ultrasónico frente a una referencia real.

### 12.3 Trabajo futuro

- Integrar la lectura del **BME280** al firmware y usar temperatura, humedad y presión en la fusión y en el cálculo de la evaporación potencial.
- Implementar la tarea de medición en un núcleo independiente (FreeRTOS).
- Login HTTP básico y/o lista blanca de IP/MAC; mover las credenciales Wi-Fi fuera del código fuente.
- Gráficas con Chart.js, WebSocket y archivos servidos desde LittleFS.
- Reconexión automática de Wi-Fi sin bloquear el arranque.
- Medición de caudal.
- Alimentación autónoma con panel solar y batería; registro histórico persistente.

---

## 13. Referencias

1. Ministerio de Ambiente y Desarrollo Sostenible, "Gobierno confirma inicio del fenómeno de El Niño y alerta sobre su alcance," Minambiente, Bogotá, Colombia, 2026.
2. Caracol Radio, "Fenómeno del Niño: los municipios en Cundinamarca con mayor riesgo de desabastecimiento de agua," Caracol Radio Bogotá, 2026.
3. Infobae, "Fenómeno de El Niño en Colombia: estos son los 16 escenarios de riesgo que podría vivir Bogotá," Infobae Colombia, 2026.
4. Gobernación de Cundinamarca, "Plan de Contingencia para el Fenómeno de El Niño," UAEGRD, Bogotá, Colombia, 2026.
# AQUASENSE — Sistema IoT de Monitoreo y Alerta Hídrica (Challenge #3)

## Índice

1. [Resumen general, motivación y justificación](#1-resumen-general-motivación-y-justificación)
2. [Equipo y roles](#2-equipo-y-roles)
3. [Requisitos](#3-requisitos)
4. [Restricciones de diseño](#4-restricciones-de-diseño)
5. [Arquitectura del sistema](#5-arquitectura-del-sistema)
6. [Desarrollo teórico modular](#6-desarrollo-teórico-modular)
7. [Modelo de negocio y propuesta de valor](#7-modelo-de-negocio-y-propuesta-de-valor)
8. [Configuración experimental, resultados y análisis](#8-configuración-experimental-resultados-y-análisis)
9. [Autoevaluación del protocolo de pruebas](#9-autoevaluación-del-protocolo-de-pruebas)
10. [Mejoras respecto al Challenge #2](#10-mejoras-respecto-al-challenge-2)
11. [Conclusiones, retos y trabajo futuro](#11-conclusiones-retos-y-trabajo-futuro)
12. [Referencias](#12-referencias)
13. [Anexos](#13-anexos)
14. [Declaración de uso de herramientas de IA](#14-declaración-de-uso-de-herramientas-de-ia)

---

## 1. Resumen general, motivación y justificación

### Resumen

**AQUASENSE** es un prototipo funcional de bajo costo para monitorear la disponibilidad y el riesgo de escasez de agua en puntos críticos de almacenamiento (tanques y reservorios) de la región **Sabana Centro (Cundinamarca)**.

Un nodo basado en **ESP32** mide el nivel de agua (ultrasonido), la radiación UV (GUVA-S12SD) y las variables atmosféricas (BME280: temperatura, humedad y presión). Con ellas calcula en el borde (Edge) el déficit de presión de vapor (VPD), un **indicador experimental de demanda evaporativa (IEP)**, un **índice de riesgo** y un **estado de alerta**, además de detectar descensos anormales del nivel.

En el Challenge #3 el sistema pasa de un nodo aislado a una arquitectura IoT completa:

- **In situ:** LCD 16x2, semáforo de LEDs y buzzer.
- **Tablero local:** servidor web embebido en el ESP32 (con usuario y contraseña, restringido a la subred de la WLAN), ejecutado en una tarea FreeRTOS independiente de la medición.
- **Comunicación MQTT:** el nodo publica su telemetría en JSON hacia un **Gateway IoT (Raspberry Pi)** con broker **Mosquitto**.
- **Gateway (Raspberry Pi 5):** almacena los datos en **SQLite**, los procesa localmente y los reenvía por MQTT a la plataforma IoT en la nube (**Ubidots**).
- **Módulo de IA:** servicio en Python (Isolation Forest) que se suscribe a la telemetría por MQTT, detecta lecturas anómalas, genera una recomendación operativa y publica su resultado en el tópico `aquasense/nodo1/ia`.

### Abstract (English)

**AQUASENSE** is a low-cost IoT prototype that monitors water storage tanks and the risk of water shortage in the Sabana Centro region (Cundinamarca, Colombia). An ESP32 node measures water level, UV radiation, temperature, humidity and pressure, and fuses these signals at the edge to compute a risk index, an alert state and an experimental evaporative-demand indicator. Alerts are delivered on site (LCD, LEDs, buzzer) and through a password-protected embedded web dashboard. Telemetry is published over MQTT to a Raspberry Pi gateway running Mosquitto and SQLite, which forwards the processed data to a cloud IoT platform (Ubidots). An AI module (an Isolation Forest running as an external Python service over MQTT) flags anomalous readings, issues a rule-based operational recommendation and publishes its verdict to a dedicated topic. The design runs the sensing and the web server in independent FreeRTOS tasks protected by a mutex.

### Motivación

La confirmación oficial del inicio anticipado del Fenómeno de El Niño por parte del Gobierno Nacional y el IDEAM ha agravado la vulnerabilidad hídrica de la Sabana de Bogotá y Cundinamarca: menos precipitación en las cuencas altas y mayor evaporación potencial por radiación solar [1]. La CAR ha identificado 20 municipios en riesgo extremo de desabastecimiento hídrico [2], y los escenarios de riesgo tipificados para la región incluyen el desabastecimiento de agua potable y la caída crítica de niveles en embalses [3]. Se han ordenado planes de contingencia orientados a robustecer el monitoreo hidrometeorológico continuo [4].

### Justificación

Las redes institucionales cubren puntos estratégicos grandes, pero no todos los puntos críticos locales. Faltan herramientas comunitarias que crucen variables hidráulicas y atmosféricas en tiempo real. AQUASENSE propone una solución local, económica y replicable que complementa a las redes institucionales y permite a autoridades y operadores de acueducto decidir de forma anticipada sobre protección y administración del recurso hídrico, tanto desde la zona (tablero local) como desde cualquier lugar de Colombia (plataforma en la nube).

### Pregunta guía

> *¿Cómo diseñar un sistema IoT que mida y analice en tiempo real el nivel y/o caudal del agua, la evaporación potencial y variables meteorológicas (radiación solar, temperatura, humedad y presión atmosférica) en la región Sabana Centro (Cundinamarca), que combine múltiples señales ambientales críticas mediante lógica de fusión para generar alertas válidas y emita alertas tempranas "in situ" y en un "tablero de control" local y global a las autoridades locales de manera efectiva?*

### Comprensión del reto

| Pregunta | Respuesta del equipo |
| :--- | :--- |
| El reto en una frase | Sistema IoT de bajo costo que mide nivel de agua y clima, genera alertas locales y globales y emite alertas y recomendaciones operativas apoyadas en IA. |
| ¿Quién usa el sistema? | Autoridades locales y encargados del monitoreo hídrico / acueducto. |
| ¿Qué decisión habilita? | Protección, racionamiento y administración anticipada del recurso hídrico. |
| Criterio de éxito | Se miden y evidencian las variables, los datos llegan de extremo a extremo (nodo → gateway → nube), se activan las alarmas cuando corresponde y el módulo de IA clasifica las lecturas como normales o anómalas y entrega una recomendación operativa coherente con la situación. |

### Estructura de la documentación

Esta wiki sigue las etapas de diseño, desarrollo, implementación y validación: requisitos y restricciones (§3–4), arquitectura (§5), desarrollo modular con diagramas UML, esquemático y estándares (§6), modelo de negocio (§7), configuración experimental y resultados (§8), autoevaluación del protocolo de pruebas (§9), mejoras frente al Challenge #2 (§10), conclusiones (§11), referencias (§12), anexos con el código (§13) y la declaración de uso de IA (§14).

---

## 2. Equipo y roles

| Integrante | Rol | Actividades y contribuciones en el Challenge #3 | GitHub |
| :--- | :--- | :--- | :--- |
| Ana Sofía Rodríguez Ferro | Corrección del Challenge #2 y firmware del ESP32 | Resolvió los problemas de la entrega anterior y actualizó el código del ESP32 para el Challenge #3 (tareas FreeRTOS, BME280, MQTT). | AnaSofia64 |
| Cristian Camilo Zea Quiñones | Documentación y gateway | Redactó la wiki y configuró la Raspberry Pi 5 y su conexión con el ESP32. | CristianZeaUniSabana |
| Juan Esteban Ramírez Hermosa | Arquitectura, documentación y gateway | Redactó la wiki y configuró la Raspberry Pi 5 y su conexión con el ESP32. | Juanr123xyz |

---

## 3. Requisitos

### 3.1 Requisitos funcionales

| Código | Categoría | Requisito | Estado |
| :--- | :--- | :--- | :---: |
| **RF-01** | Sensado hidráulico | Medir el nivel del agua con sensor ultrasónico. | Implementado |
| **RF-02** | Sensado ambiental | Medir temperatura, humedad y presión con el BME280 (I2C). | Implementado |
| **RF-03** | Radiación | Medir radiación UV con el GUVA-S12SD (ADC). | Implementado |
| **RF-04** | Evaporación | Calcular VPD, constante psicrométrica e indicador de demanda evaporativa (IEP). | Implementado |
| **RF-05** | Fusión de datos | Combinar las señales en un índice de riesgo (0–100) y un estado de alerta. | Implementado |
| **RF-06** | Detección de anomalías | Detectar descensos rápidos del nivel entre mediciones. | Implementado |
| **RF-07** | Visualización in situ | Mostrar variables y estado en LCD 16x2 (4 pantallas rotativas). | Implementado |
| **RF-08** | Alarma física | Semáforo de LEDs y buzzer con patrones según gravedad, silenciable. | Implementado |
| **RF-09** | Tablero local | Servidor web embebido con valor actual, histórico reciente, alertas y control de alarma. | Implementado |
| **RF-10** | Acceso restringido | Login HTTP básico y validación de subred /24. | Implementado |
| **RF-11** | Medición concurrente | Medición en un hilo independiente del servidor web (FreeRTOS + mutex). | Implementado |
| **RF-12** | Comunicación MQTT | Publicar la telemetría en JSON hacia el gateway y recibir comandos (silenciar/activar). | Implementado |
| **RF-13** | Almacenamiento local | Guardar los datos en SQLite en el gateway antes de enviarlos a la nube. | Código incluido (`gateway.py`, anexo B) |
| **RF-14** | Plataforma en la nube | Visualizar variables y alertas en Ubidots, con acceso restringido. | Reenvío programado en `gateway.py`; requiere token de Ubidots |
| **RF-15** | Módulo de IA | Detectar lecturas anómalas con un modelo de IA (Isolation Forest) y generar una recomendación operativa a partir de la telemetría MQTT. | Código incluido (`servicio_ia_mqtt.py`, anexo D) |
| **RF-16** | Caudal | Medir caudal. | No implementado (sin componente) |

### 3.2 Requisitos no funcionales

| Código | Categoría | Requisito |
| :--- | :--- | :--- |
| **RNF-01** | Protocolo | Toda la comunicación nodo ↔ gateway y gateway ↔ nube se realiza por MQTT. |
| **RNF-02** | Tiempo de respuesta | La alarma local reacciona en el mismo ciclo de medición (periodo de 5 s) y el tablero local se actualiza en menos de 10 s (recarga cada 8 s). |
| **RNF-03** | Seguridad | Acceso autenticado al broker (usuario y contraseña), al tablero local y a la plataforma en la nube. |
| **RNF-04** | Robustez | Manejo de lecturas fuera de rango (BME280), fallo del ultrasonido y reconexión de Wi-Fi/MQTT sin bloquear la medición. |
| **RNF-05** | Modularidad | Firmware en funciones independientes; gateway en servicio separado del broker. |
| **RNF-06** | Bajo costo | Costo aproximado del nodo entre 30 y 60 USD. |
| **RNF-07** | Claridad | Interfaz entendible por personal sin entrenamiento técnico. |
| **RNF-08** | Escalabilidad | Varios nodos pueden compartir un gateway usando el tópico `aquasense/<nodo>/...`. |

---

## 4. Restricciones de diseño

| Tipo | Restricción | Implicación de diseño |
| :--- | :--- | :--- |
| Técnica · MCU | Microcontrolador de libre elección; Raspberry Pi como Gateway IoT. | ESP32 DevKit V1 (Wi-Fi integrado, ADC/GPIO suficientes) y Raspberry Pi 5 como gateway. |
| Técnica · Concurrencia | Medición y transmisión en ISR o hilos independientes del hilo principal. | Dos tareas FreeRTOS (medición/MQTT en el núcleo 1, servidor web en el núcleo 0) con mutex. No se usa ISR porque las lecturas ultrasónicas e I2C no deben ejecutarse en una ISR. |
| Técnica · Almacenamiento | Datos en base de datos local antes de la plataforma IoT. | SQLite en el gateway. |
| Técnica · Protocolo | MQTT entre nodo, gateway y nube. | Mosquitto como broker local; Ubidots como plataforma en la nube. |
| Técnica · In situ | Alarma física y visualización en el dispositivo. | LCD 16x2, semáforo de LEDs y buzzer. |
| Técnica · Tablero | Servidor web embebido, WLAN de la zona, acceso restringido. | `WebServer` en el ESP32 con autenticación básica y validación de subred. |
| Técnica · IA | Módulo de IA para predicción, anomalías o recomendación. | Servicio Python externo al ESP32 que consume la telemetría por MQTT, detecta anomalías y publica una recomendación en `aquasense/nodo1/ia` (ver §6.7). |
| Económica | Bajo costo. | Componentes económicos y reutilizados; un solo gateway para varios nodos. |
| Regulatoria / seguridad | Seguridad eléctrica y protección de datos. | Componentes protegidos en carcasa, acceso autenticado en todas las capas, credenciales sustituidas por marcadores de posición en el código publicado. |
| Espacio | Mínimo espacio. | Sensor ultrasónico sobre el recipiente; nodo compacto. |
| Escalabilidad | Replicable a varios puntos. | Solo cambian ubicación, calibración (`DISTANCIA_VACIO`, `DISTANCIA_LLENO`) y nombre del nodo. |
| Temporal | Entrega 16/11/2026 y sustentación 19/11/2026. | Priorizar el flujo completo extremo a extremo; el acceso a la Raspberry Pi 5 fue limitado en el tiempo, por lo que se priorizó la conexión del ESP32 con el broker Mosquitto del gateway. |

---

## 5. Arquitectura del sistema

### 5.1 Diagrama de bloques de hardware

```mermaid
flowchart LR
    subgraph NODO["Nodo IoT"]
        US["HC-SR04<br/>Nivel"]
        UV["GUVA-S12SD<br/>UV ADC"]
        BME["BME280<br/>T / HR / P I2C"]
        ESP["ESP32 DevKit V1"]
        LCD["LCD 16x2"]
        LED["LEDs V/A/R"]
        BUZ["Buzzer"]
    end
    subgraph LOCAL["Red local WLAN"]
        PI["Raspberry Pi 5<br/>Gateway IoT"]
        DASH["Tablero web local<br/>PC / celular"]
        IA["Servicio de IA<br/>Isolation Forest"]
    end
    subgraph NUBE["Nube"]
        UBI["Ubidots"]
    end
    US --> ESP
    UV --> ESP
    BME --> ESP
    ESP --> LCD
    ESP --> LED
    ESP --> BUZ
    ESP <-->|"MQTT"| PI
    ESP <-->|"HTTP"| DASH
    PI <-->|"MQTT"| UBI
    IA <-->|"MQTT"| PI
```

### 5.2 Diagrama de bloques de software

```mermaid
flowchart TD
    subgraph ESP32["Firmware ESP32"]
        T1["TareaMedicion nucleo 1"]
        T2["TareaWeb nucleo 0"]
        MX{{"Mutex de datos"}}
        T1 --- MX
        T2 --- MX
        T1 --> M1["realizarMedicion"]
        M1 --> M2["leerDistancia / leerUV / leerBME280"]
        M2 --> M3["calcular VPD, IEP, riesgo, estado, anomalías"]
        M3 --> M4["actuadores / LCD / historial"]
        T1 --> M5["publicarTelemetria / mantenerMQTT"]
        T2 --> W1["paginaPrincipal / silenciar / activar"]
    end
    subgraph GW["Gateway Raspberry Pi"]
        B["Mosquitto"]
        G["gateway.py"]
        D[("SQLite")]
        A["Servicio IA (Python)"]
        F["Reenvío MQTT a Ubidots"]
        B --> G --> D
        B <--> A
        G --> F
    end
    M5 -->|"aquasense/nodo1/telemetria"| B
    B -->|"aquasense/nodo1/cmd"| M5
```

### 5.3 Flujo de datos extremo a extremo (UML de secuencia)

```mermaid
sequenceDiagram
    participant S as Sensores
    participant E as ESP32
    participant B as Mosquitto (Pi)
    participant G as gateway.py
    participant DB as SQLite
    participant U as Ubidots
    participant IA as Servicio IA
    loop cada 5 s
        E->>S: leer nivel, UV, T, HR, P
        E->>E: fusión: VPD, IEP, riesgo, estado
        E->>B: publish telemetria (JSON)
        B->>G: entrega mensaje
        G->>DB: INSERT lectura
        G->>U: publica variables (MQTT)
    end
    loop por cada mensaje de telemetría
        B->>IA: entrega mensaje (suscripción)
        IA->>IA: valida, aprende (50 muestras) y evalúa con Isolation Forest
        IA->>B: publish aquasense/nodo1/ia
    end
    U-->>G: comando silenciar (planeado)
    G-->>B: publish cmd
    B-->>E: cmd silenciar / activar
```

### 5.4 Capas

1. **Sensado:** nivel, UV y variables atmosféricas.
2. **Procesamiento en el borde (Edge):** el ESP32 calcula nivel, VPD, IEP, riesgo, estado y anomalías.
3. **Actuación / notificación local:** LCD, LEDs, buzzer y tablero web.
4. **Gateway:** broker MQTT, almacenamiento en SQLite, procesamiento local y reenvío a la nube. El servicio de IA se conecta al mismo broker.
5. **Nube:** plataforma Ubidots con tablero global.

---

## 6. Desarrollo teórico modular

### 6.1 Criterios de diseño

- **Separación de responsabilidades:** el nodo mide y alerta aunque no haya red (modo autónomo); el gateway almacena y analiza; la nube visualiza.
- **Concurrencia segura:** la medición, que incluye lecturas bloqueantes (`pulseIn` hasta 30 ms), no debe detener el servidor web ni el buzzer, por eso corre en una tarea propia protegida con mutex.
- **Tolerancia a fallos:** reconexión MQTT cada 5 s sin bucles de espera; JSON con `null` cuando el BME280 no está disponible; estado `ERROR SENSOR` si el ultrasonido no devuelve eco.
- **Seguridad por capas:** broker con usuario y contraseña, tablero con login y subred, plataforma en la nube con acceso restringido.
- **Escalabilidad:** tópicos con el identificador del nodo.

### 6.2 Diseño de hardware y esquemático

#### Tabla de conexiones (ESP32 DevKit V1)

| Componente | Pin del componente | Pin del ESP32 |
| :--- | :--- | :--- |
| **BME280** | SDA / SCL | GPIO 21 / GPIO 22 |
| | VCC / GND | 3.3 V / GND |
| **Sensor ultrasónico** | TRIG | GPIO 5 |
| | ECHO | GPIO 4 **mediante divisor de tensión** |
| | VCC / GND | 5 V / GND |
| **GUVA-S12SD** | OUT | GPIO 34 (ADC) |
| | VCC / GND | 3.3 V / GND |
| **LCD 16x2 (4 bits)** | RS, E | GPIO 13, GPIO 14 |
| | D4, D5, D6, D7 | GPIO 23, 19, 18, 17 |
| | RW / VDD | GND / 5 V |
| **LED verde / amarillo / rojo** | Ánodo (con resistencia) | GPIO 25 / 26 / 27 |
| **Buzzer** | + | GPIO 32 |

#### Notas eléctricas

- **Divisor en ECHO:** el sensor ultrasónico entrega 5 V en ECHO y los GPIO del ESP32 toleran 3.3 V.
- **GUVA-S12SD:** alimentado a 3.3 V para que su salida no supere el rango del ADC; GPIO 34 es solo entrada.
- **BME280:** 3.3 V, I2C por los pines por defecto (21/22). El firmware prueba las direcciones 0x76 y 0x77.
- **LEDs:** una resistencia en serie por LED.
- **Tierra común** para todos los periféricos.

#### Diagrama de conexiones

La tabla de conexiones anterior define el cableado completo del nodo y el diagrama de bloques de la sección 5.1 resume su interconexión con el gateway y la nube.

### 6.3 Firmware del ESP32

#### Tareas FreeRTOS

| Tarea | Núcleo | Prioridad | Pila | Responsabilidad |
| :--- | :-: | :-: | :-: | :--- |
| `TareaMedicion` | 1 | 2 | 10 240 B | Medición cada 5 s, cálculos, actuadores, LCD, historial, publicación y mantenimiento MQTT. |
| `TareaWeb` | 0 | 1 | 8 192 B | Atiende el servidor web, autenticación y rutas. |

Los datos compartidos están protegidos por el mutex `mutexDatos`. La publicación MQTT se hace **fuera** del mutex con una copia consistente de los datos (`DatosMQTT`).

#### Módulos (funciones)

| Función | Responsabilidad |
| :--- | :--- |
| `leerDistancia()` | Pulso de 10 µs en TRIG, `pulseIn` con timeout de 30 ms; retorna −1 si no hay eco. |
| `calcularNivel(d)` | Convierte distancia en porcentaje con la calibración vacío/lleno (0–100 %). |
| `leerUV()` | Lee el ADC (0–4095) y calcula el voltaje. |
| `leerBME280()` | Lee T, HR y P y valida rangos físicos; si no son válidos, los marca como `NaN`. |
| `calcularVariablesAmbientales()` | Calcula VPD y constante psicrométrica. |
| `calcularEvaporacion()` | Calcula el indicador de demanda evaporativa (IEP). |
| `calcularRiesgoYEstado()` | Calcula riesgo (0–100) y estado. |
| `detectarAnomalias()` | Detecta descensos rápidos del nivel. |
| `actualizarActuadores()` | LEDs y buzzer según estado y silenciado. |
| `actualizarLCD()` | Cuatro pantallas rotativas cada 2.5 s. |
| `guardarHistorial()` | Buffer circular de 20 registros. |
| `mantenerMQTT()` | Reconexión cada 5 s sin bucles de espera, `loop()` y suscripción a comandos. |
| `callbackMQTT()` | Procesa los comandos `silenciar` y `activar`. |
| `publicarTelemetria()` | Arma y publica el JSON de telemetría. |
| `autenticarUsuario()` / `accesoPermitido()` | Login HTTP básico y validación de subred /24. |
| `paginaPrincipal()`, `silenciarAlarma()`, `activarAlarma()` | Tablero y control de la alarma. |

#### Fusión de datos

**Nivel de agua** (`D_vacío = 30 cm`, `D_lleno = 10 cm`):

$$\text{nivel}\,(\%) = \frac{D_{vacío} - d}{D_{vacío} - D_{lleno}} \times 100$$

**Déficit de presión de vapor (VPD)** [5]:

$$e_s = 0.6108\, e^{\frac{17.27\,T}{T+237.3}},\qquad e_a = e_s\,\frac{HR}{100},\qquad VPD = e_s - e_a\ \ (\text{kPa})$$

**Constante psicrométrica** [5], con la presión en kPa:

$$\gamma = 0.000665\, P\ \ (\text{kPa/}^\circ\text{C})$$

**Indicador experimental de demanda evaporativa (IEP, 0–100).** Cada término se normaliza a 0–100 y se combina con pesos definidos por el equipo:

$$IEP = 0.55\,VPD_n + 0.20\,UV_n + 0.15\,\gamma_n + 0.10\,P_n$$

con $VPD_n = \min(VPD/3,\,1)\cdot 100$, $UV_n = ADC_{UV}/4095\cdot 100$, $\gamma_n = \min(\gamma/0.08,\,1)\cdot 100$ y $P_n$ la pérdida de nivel entre mediciones (ruido < 1 % se toma como 0 y se satura en 20 %) normalizada. **Este indicador no equivale a la evapotranspiración de referencia ET₀ de FAO-56**; es una medida relativa para alertar.

**Riesgo** (suma limitada a 100):

| Componente | Condición | Puntos |
| :--- | :--- | :-: |
| Nivel | < 20 % o ≥ 80 % | 60 |
| Nivel | 20–40 % o 60–80 % | 35 |
| Nivel | 40–60 % | 0 |
| UV (ADC) | 2000–2999 | +5 |
| UV (ADC) | ≥ 3000 | +10 |
| Temperatura | ≥ 30 °C | +5 |
| Humedad | ≤ 35 % | +5 |
| VPD | ≥ 1.5 kPa | +10 |

**Estados y alarmas** (se considera crítico tanto el nivel muy bajo como el muy alto, por riesgo de desabastecimiento y de desborde):

| Nivel | Estado | LED | Buzzer |
| :--- | :--- | :--- | :--- |
| < 20 % | CRITICO | Rojo | Tono continuo 1200 Hz |
| 20–40 % | ADVERTENCIA | Amarillo | Intermitente 700 Hz (ciclo 700 ms) |
| 40–60 % | NORMAL | Verde | Silencio |
| 60–80 % | ADVERTENCIA | Amarillo | Intermitente 700 Hz |
| ≥ 80 % | CRITICO | Rojo | Tono continuo 1200 Hz |

Además, un estado NORMAL pasa a ADVERTENCIA si el VPD ≥ 1.5 kPa. Si el ultrasonido no devuelve eco, el estado es `ERROR SENSOR` (LED rojo).

**Detección de anomalías:** si el nivel desciende ≥ 10 puntos porcentuales entre dos mediciones consecutivas, se marca `anomalia = true`, se genera la alerta "ANOMALIA: descenso rapido del nivel" y un estado NORMAL pasa a ADVERTENCIA.

#### UML del firmware

**Diagrama de estados del sistema:**

```mermaid
stateDiagram-v2
    [*] --> INICIANDO
    INICIANDO --> NORMAL: nivel 40-60 %
    INICIANDO --> ADVERTENCIA: nivel 20-40 % o 60-80 %
    INICIANDO --> CRITICO: nivel menor a 20 % o 80 % o más
    INICIANDO --> ERROR_SENSOR: sin eco ultrasónico
    NORMAL --> ADVERTENCIA: nivel sale de 40-60 % o VPD alto o anomalía
    ADVERTENCIA --> NORMAL: nivel vuelve a 40-60 % y sin VPD alto
    ADVERTENCIA --> CRITICO: nivel menor a 20 % o 80 % o más
    CRITICO --> ADVERTENCIA: nivel vuelve a 20-40 % o 60-80 %
    NORMAL --> ERROR_SENSOR: sin eco ultrasónico
    ADVERTENCIA --> ERROR_SENSOR: sin eco ultrasónico
    CRITICO --> ERROR_SENSOR: sin eco ultrasónico
    ERROR_SENSOR --> NORMAL: eco recuperado y nivel 40-60 %
```

**Diagrama de clases (estructuras de datos):**

```mermaid
classDiagram
    class Registro {
        +unsigned long tiempo
        +float distancia
        +float nivel
        +int uv
        +float temperatura
        +float humedad
        +float presion
        +float vpd
        +float riesgo
        +float evaporacion
        +bool anomalia
    }
    class DatosMQTT {
        +float nivel
        +float distancia
        +float temperatura
        +float humedad
        +float presion
        +float vpd
        +float riesgo
        +float iep
        +int uv
        +String estado
        +bool anomalia
        +bool usOK
        +bool silenciada
    }
    class TareaMedicion
    class TareaWeb
    TareaMedicion ..> Registro : guardarHistorial
    TareaMedicion ..> DatosMQTT : publicarTelemetria
    TareaWeb ..> Registro : lee copia protegida
```

#### Tablero local

| Ruta | Método | Función |
| :--- | :--- | :--- |
| `/` | GET | Tablero principal (valores actuales, estado, alertas, histórico de 20 muestras). |
| `/silenciar` | POST | Silencia el buzzer. |
| `/activar` | POST | Reactiva la alarma. |

Control de acceso: login HTTP básico (usuario y contraseña definidos fuera del repositorio) y validación de que el cliente esté en la misma subred /24 que el ESP32; de lo contrario responde **403**. La página se recarga automáticamente cada 8 s.

### 6.4 Comunicación MQTT

| Elemento | Valor |
| :--- | :--- |
| Broker | Mosquitto en el gateway, puerto 1883, `allow_anonymous false` y archivo de contraseñas |
| Tópico de telemetría (ESP32 → gateway) | `aquasense/nodo1/telemetria` |
| Tópico de comandos (gateway → ESP32) | `aquasense/nodo1/cmd` con los mensajes `silenciar` o `activar` |
| Tópico de resultado de IA (servicio de IA → broker) | `aquasense/nodo1/ia` (QoS 1, retain) |
| Periodo de publicación | 5 s |
| Reconexión | Cada 5 s, sin bloquear la medición |
| Tamaño de buffer MQTT | 768 B |

**Ejemplo de carga útil:**

```json
{
  "nivel": 52.5,
  "distancia": 19.5,
  "uv": 1820,
  "temperatura": 18.4,
  "humedad": 61.2,
  "presion": 748.3,
  "vpd": 0.81,
  "riesgo": 0,
  "iep": 23.4,
  "estado": "NORMAL",
  "anomalia": false,
  "sensor_us": true,
  "alarma_silenciada": false
}
```

Los valores del ejemplo son ilustrativos. Los campos del BME280 y del IEP se envían como `null` si el sensor no está disponible.

### 6.5 Gateway IoT (Raspberry Pi 5)

| Componente | Descripción |
| :--- | :--- |
| Hardware | Raspberry Pi 5 |
| Sistema operativo | Raspberry Pi OS Lite (64-bit) |
| Broker | Mosquitto en el puerto 1883, con usuario y contraseña (`allow_anonymous false`); el script de instalación crea el usuario `aquasense`, el mismo que usa el ESP32 |
| Servicio | `gateway.py` (Python, `paho-mqtt`): se suscribe a `aquasense/+/telemetria` y a `aquasense/+/ia`, guarda la telemetría en SQLite y reenvía las variables y la recomendación de la IA a Ubidots |
| Base de datos | SQLite (`aquasense.db`), tabla `lecturas` |
| Variables de entorno | `AQUASENSE_MQTT_PASSWORD` (obligatoria), `UBIDOTS_TOKEN` y `UBIDOTS_DEVICE_LABEL` (opcionales) |
| Instalación | Script `setup_gateway.sh` (anexo C) |

Sin `UBIDOTS_TOKEN`, el gateway solo almacena en SQLite. Ningún secreto está escrito en el código del gateway.

**Esquema de la base de datos:**

```sql
CREATE TABLE IF NOT EXISTS lecturas (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    ts TEXT DEFAULT (datetime('now','localtime')),
    nodo TEXT,
    nivel REAL, distancia REAL, uv INTEGER,
    temperatura REAL, humedad REAL, presion REAL,
    vpd REAL, riesgo REAL, iep REAL,
    estado TEXT, anomalia INTEGER, sensor_us INTEGER
);
```

El ESP32 no tiene reloj propio, por lo que la marca de tiempo la asigna el gateway al recibir el mensaje.

### 6.6 Plataforma IoT en la nube (Ubidots)

El reenvío a Ubidots está programado en `gateway.py` (anexo B) y se activa al definir la variable de entorno `UBIDOTS_TOKEN`.

| Elemento | Diseño |
| :--- | :--- |
| Conexión | MQTT desde el gateway a `industrial.api.ubidots.com:1883`, tópico `/v1.6/devices/<etiqueta-del-dispositivo>` (por defecto `aquasense-nodo1`), con el token como usuario |
| Variables | nivel, distancia, uv, temperatura, humedad, presion, vpd, riesgo, iep, `anomalia_local`, `anomalia_ia` y `estado_sistema` |
| `estado_sistema` | Valor = índice de riesgo; contexto = estado del nodo y recomendación de la IA |
| Tablero global | Indicador de nivel, gráficas de VPD y riesgo, y un widget de texto con la recomendación de la IA |
| Alertas | Eventos de Ubidots ante estado CRITICO o anomalía |
| Acceso restringido | Tablero no público; solo usuarios autorizados de la organización |

Los dispositivos y variables se crean automáticamente en Ubidots al recibir el primer mensaje. El tablero y las alertas se configuran en la plataforma.

### 6.7 Módulo de Inteligencia Artificial

**Objetivo:** añadir una segunda capa de análisis, basada en datos, sobre la telemetría que el ESP32 ya publica, sin modificar el firmware ni las alarmas locales, y traducir el resultado en una recomendación operativa para la autoridad local.

| Elemento | Descripción |
| :--- | :--- |
| Ubicación | Servicio Python (`servicio_ia_mqtt.py`, anexo D) que se ejecuta en un PC o en la Raspberry Pi. **No se ejecuta dentro del ESP32.** |
| Entrada | Tópico `aquasense/nodo1/telemetria` (mismo JSON de §6.4). |
| Salida | Tópico `aquasense/nodo1/ia` (QoS 1, retain). El gateway lo reenvía a Ubidots. |
| Variables del modelo | `nivel`, `distancia`, `uv`, `vpd` e `iep`. Si el BME280 no está disponible (`null`), se usan valores neutros (VPD = 0.8 kPa, IEP = 20). |
| Modelo | `IsolationForest` de scikit-learn (200 árboles, `contamination = 0.05`, `random_state = 42`). Aprendizaje no supervisado, porque no se dispone de lecturas etiquetadas. |
| Aprendizaje | Con las primeras 50 muestras válidas (unos 4 min a 5 s por muestra). Las muestras se guardan en `historial_ia.csv`; al reiniciar, el servicio reentrena desde ese archivo. |
| Tendencia | Tasa de cambio del nivel en % por minuto, calculada con las últimas 12 lecturas válidas (cerca de 1 min). |
| Recomendación | Reglas deterministas según el estado de la IA, el nivel, la tendencia, el VPD y el IEP (tabla siguiente). No depende de internet ni de una API externa. |
| Validación de entrada | Descarta lecturas con `sensor_us` distinto de `true`, valores no numéricos o fuera de rango (nivel 0–100, distancia 0–500 cm, UV 0–4095) y responde `LECTURA_INVALIDA`. |
| Estados publicados | `EN_APRENDIZAJE`, `MODELO_LISTO`, `NORMAL`, `ANOMALIA` y `LECTURA_INVALIDA`. |
| Seguridad y robustez | La clave del broker se lee de la variable de entorno `AQUASENSE_MQTT_PASSWORD`; reconexión automática con espera de 1 a 30 s. |
| Dependencias | `paho-mqtt` 2.x, `numpy` y `scikit-learn` (`requirements.txt`). |

**Reglas de recomendación** (se aplica la primera que se cumple):

| Estado | Condición | Recomendación |
| :--- | :--- | :--- |
| ANOMALIA | Tasa de nivel ≤ −5 %/min | Inspeccionar de inmediato la válvula de salida, las tuberías o posibles fugas. |
| ANOMALIA | Nivel ≥ 80 % | Cerrar la válvula de entrada para evitar desbordamiento. |
| ANOMALIA | Nivel ≤ 20 % | Activar el suministro de respaldo e iniciar racionamiento preventivo. |
| ANOMALIA | Otra combinación | Verificar obstrucciones en el sensor HC-SR04 y revisar el consumo de la red. |
| NORMAL | VPD ≥ 1.5 kPa o IEP ≥ 60 | Cubrir o sombrear el reservorio y programar la recarga en horas de menor radiación. |
| NORMAL | Nivel < 40 % | Planificar un reabastecimiento preventivo antes de descender del 20 %. |
| NORMAL | Otro caso | Mantener el monitoreo rutinario. |

**Ejemplo de resultado publicado** (valores ilustrativos):

```json
{
  "estado_ia": "NORMAL",
  "mensaje": "Lectura dentro del patron aprendido.",
  "recomendacion": "Sistema estable (nivel 52.5%, VPD 0.81 kPa). Recomendacion: Mantener monitoreo rutinario sin intervenciones.",
  "tasa_nivel_pct_min": -0.12,
  "muestras_entrenamiento": 50,
  "modelo_listo": true,
  "timestamp_pc": "2026-11-16T10:30:00",
  "variables": { "nivel": 52.5, "distancia": 19.5, "uv": 1820.0, "vpd": 0.81, "iep": 23.4 },
  "anomalia": false,
  "score": 0.08,
  "metodo": "IsolationForest-Multivariable"
}
```

**Justificación:** Isolation Forest es liviano, no necesita datos etiquetados y se ejecuta fuera del microcontrolador, por lo que no afecta la medición ni las alarmas del nodo. Las recomendaciones se basan en reglas para que sean predecibles, fáciles de revisar y no dependan de un servicio externo (RNF-07).

**Limitaciones declaradas:**

- Detecta patrones inusuales respecto de lo aprendido; **no certifica la calidad ni la potabilidad del agua**.
- Las recomendaciones son reglas definidas por el equipo, no texto generado por un modelo de lenguaje, y la "predicción" se limita a la tendencia del nivel; no estima el tiempo hasta el estado crítico.
- `nivel` y `distancia` están relacionados linealmente, por lo que aportan información redundante.
- Las primeras 50 muestras se asumen normales; si incluyen condiciones atípicas, el modelo las aprende como normales.
- Un llenado o vaciado normal del tanque puede marcarse como anomalía si no estuvo en las muestras de aprendizaje.
- Con `contamination = 0.05`, el modelo asume por diseño que alrededor del 5 % de los datos es atípico.
- Si cambia el montaje, el tanque o la versión del servicio (que cambia las variables del modelo), hay que borrar `historial_ia.csv` para reentrenar.
- El resultado de la IA no se muestra en el tablero local ni en la LCD; se consulta por MQTT y en Ubidots.

### 6.8 Estándares de diseño de ingeniería aplicados

| Estándar / referencia | Aplicación |
| :--- | :--- |
| MQTT 3.1.1 (OASIS; ISO/IEC 20922) [7] | Comunicación nodo ↔ gateway ↔ nube y servicio de IA |
| IEEE 802.11 b/g/n | Conectividad Wi-Fi del ESP32 |
| Bus I2C | Comunicación con el BME280 |
| FAO Irrigation and Drainage Paper 56 [5] | Ecuaciones de presión de vapor, VPD y constante psicrométrica |
| UML 2.x | Diagramas de secuencia, estados y clases |
| ISO/IEC/IEEE 29148 | Estructura de requisitos funcionales y no funcionales |

---

## 7. Modelo de negocio y propuesta de valor

| Elemento | Descripción |
| :--- | :--- |
| **Problema** | En Sabana Centro no hay monitoreo continuo y de bajo costo de puntos críticos de agua, lo que dificulta reaccionar a tiempo ante niveles críticos o evaporación acelerada. |
| **Propuesta de valor** | Sistema IoT de bajo costo que mide nivel de agua y clima, alerta en sitio y a distancia, y entrega recomendaciones operativas apoyadas en IA. |
| **Complemento a redes institucionales** | Amplía la cobertura a puntos locales no supervisados. |
| **Costo aproximado** | Nodo: entre 30 y 60 USD por unidad. Gateway: una sola Raspberry Pi 5 puede atender varios nodos, por lo que su costo y el de la plataforma en la nube se reparten entre ellos. |
| **Clientes / pagadores** | Acueductos veredales y municipales, alcaldías y CAR. |
| **Escalabilidad** | Más nodos con tópicos `aquasense/<nodo>/...`. |
| **Mensaje clave** | Convertimos cualquier tanque o reservorio en un punto inteligente que mide nivel y clima, avisa localmente y a distancia, y recomienda acciones antes de que la escasez se vuelva crisis. |

---

## 8. Configuración experimental, resultados y análisis

### 8.1 Configuración experimental

| Elemento | Detalle |
| :--- | :--- |
| Nodo | ESP32 DevKit V1, sensor ultrasónico HC-SR04, GUVA-S12SD, BME280, LCD 16x2, LEDs y buzzer |
| Tanque de demostración | Sensor a 30 cm del fondo, tanque de 20 cm, 10 cm de distancia con tanque lleno |
| Red | Red WLAN de 2.4 GHz compartida por el ESP32, el gateway y el PC. La Raspberry Pi 5 tiene una IP estática (`10.77.207.50`), configurada en el firmware (`MQTT_SERVER`) y en el servicio de IA (`AQUASENSE_MQTT_HOST`). |
| Gateway | Raspberry Pi 5 con Mosquitto, SQLite y los servicios Python |
| Software | Arduino IDE con las librerías WiFi, WebServer, LiquidCrystal, Adafruit BME280, PubSubClient y ArduinoJson; Mosquitto; Python 3 con `paho-mqtt`, `numpy` y `scikit-learn`; SQLite |

### 8.2 Protocolo de pruebas

El protocolo define cómo se verifica cada requisito. Los resultados medidos de cada prueba no se incluyen en esta versión de la wiki.

| ID | Prueba | Procedimiento | Resultado esperado |
| :-: | :--- | :--- | :--- |
| PT-01 | Calibración del nivel | Medir con el tanque a niveles conocidos y comparar con una regla | Error aceptable respecto a la referencia |
| PT-02 | Estados y alarmas | Subir y bajar el nivel hasta cruzar los umbrales | LED y buzzer coinciden con la tabla de estados |
| PT-03 | BME280 | Comparar temperatura y humedad con una referencia | Lecturas en rangos válidos |
| PT-04 | Fallo del ultrasonido | Desconectar ECHO | Estado ERROR SENSOR y LED rojo |
| PT-05 | Concurrencia | Abrir el tablero mientras el nodo mide | El tablero responde sin detener la medición ni el buzzer |
| PT-06 | Acceso al tablero | Entrar sin credenciales y desde otra subred | 401 sin login; 403 fuera de la subred |
| PT-07 | Publicación MQTT | `mosquitto_sub` en el gateway | Un JSON cada 5 s |
| PT-08 | Comandos MQTT | `mosquitto_pub` con `silenciar` / `activar` | La alarma cambia de estado |
| PT-09 | Almacenamiento | Consultar `lecturas` en SQLite | Filas nuevas con los valores publicados |
| PT-10 | Reconexión | Apagar y encender el broker | El nodo sigue midiendo y reconecta solo |
| PT-11 | Ubidots | Revisar el tablero global | Variables actualizadas y acceso restringido |
| PT-12 | Módulo de IA | Tras las 50 muestras de aprendizaje, mantener el nivel estable y luego variarlo bruscamente; observar `aquasense/nodo1/ia` | `NORMAL` con el nivel habitual y `ANOMALIA` con una recomendación coherente ante lecturas fuera del patrón |
| PT-13 | Latencia de alarma local | Medir el tiempo entre el cambio de nivel y la alarma | No mayor a un periodo de medición (5 s) |
| PT-14 | Lecturas inválidas en la IA | Desconectar ECHO con el servicio de IA activo | La IA publica `LECTURA_INVALIDA` y no incorpora la lectura al aprendizaje |

### 8.3 Análisis

Se logró la conexión del ESP32 con el broker Mosquitto de la Raspberry Pi 5, que es la base del flujo nodo → gateway. El resto del análisis es de diseño: se derivan de la configuración del firmware y del servicio de IA, y no son resultados medidos.

| Aspecto | Análisis a partir del diseño |
| :--- | :--- |
| Resolución del nivel | Con `D_vacío = 30 cm` y `D_lleno = 10 cm`, cada centímetro equivale al 5 % del nivel. Con la resolución nominal del HC-SR04 (≈ 0.3 cm, según su hoja de datos), la resolución teórica es de ≈ 1.5 % de nivel. |
| Detección de anomalías local | Un descenso de 10 puntos porcentuales entre mediciones equivale a 2 cm en 5 s; variaciones menores se consideran ruido. |
| Tiempo de respuesta | El nodo mide cada 5 s; el buzzer, los LED y la LCD se actualizan en un ciclo de 50 ms, de modo que la alarma reacciona como máximo un periodo de medición después del cambio de nivel. El tablero local se recarga cada 8 s. |
| Flujo MQTT | Un mensaje cada 5 s (12 por minuto). El JSON de ejemplo ocupa unos 202 B, muy por debajo del búfer MQTT de 768 B. |
| Concurrencia | La medición, que incluye `pulseIn` de hasta 30 ms, corre en el núcleo 1 y el servidor web en el núcleo 0, por lo que una petición web no detiene la medición ni el buzzer. |
| Módulo de IA | Necesita 50 muestras válidas (≈ 4 min) para empezar a clasificar y estima la tendencia del nivel con 12 lecturas (≈ 1 min). |

---

## 9. Autoevaluación del protocolo de pruebas

| Aspecto | Valoración del equipo | Limitaciones |
| :--- | :--- | :--- |
| Cobertura de los requisitos | El protocolo (PT-01 a PT-14) cubre sensado, alarmas, concurrencia, acceso, MQTT, almacenamiento, nube e IA. | No hay prueba para el caudal (RF-16, sin componente) y los resultados medidos no se documentan en esta versión. |
| Calibración frente a una referencia real | La calibración (`DISTANCIA_VACIO` = 30 cm, `DISTANCIA_LLENO` = 10 cm) sale de la geometría del tanque de demostración y PT-01 la contrasta con una regla. | No se documenta el contraste con una referencia, por lo que el error del nivel no está cuantificado. |
| Pruebas de falla (sensor, red, broker) | El firmware contempla estado `ERROR SENSOR`, valores `null` del BME280 y reconexión MQTT sin bloqueo (PT-04, PT-10). | No hay evidencia medida del comportamiento ante cada falla. |
| Pruebas de integración extremo a extremo | Se logró la conexión ESP32 → Mosquitto en la Raspberry Pi 5. | El tramo gateway → SQLite → Ubidots y el servicio de IA no tienen validación documentada. |
| Validación del módulo de IA (detección de anomalías y recomendaciones) | La lógica de recomendación es determinista, lo que facilita revisarla (PT-12, PT-14). | Sin evaluación con datos reales ni métricas de falsos positivos y negativos; el modelo se entrena con solo 50 muestras. |
| Duración de las pruebas y repetibilidad | Cada prueba se puede repetir siguiendo su procedimiento. | No se documenta la duración ni el número de repeticiones. |

---

## 10. Mejoras respecto al Challenge #2

Ana Sofía Rodríguez resolvió los problemas de la entrega anterior y actualizó el código del ESP32. Las mejoras principales son:

| Limitación del Challenge #2 | Mejora en el Challenge #3 |
| :--- | :--- |
| Sistema sin MQTT ni nube. | Telemetría por MQTT, gateway con Mosquitto y SQLite, y plataforma en la nube. |
| Medición dentro de `loop()`, junto al servidor web. | Dos tareas FreeRTOS con mutex: medición/MQTT y servidor web. |
| BME280 cableado pero pendiente en el firmware. | BME280 integrado con validación de rangos; VPD y constante psicrométrica calculados. |
| Índice de evaporación basado solo en pérdida de nivel y UV. | Indicador de demanda evaporativa con VPD, UV, constante psicrométrica y pérdida de nivel. |
| Acceso al tablero solo por subred. | Se añade login HTTP básico. |
| Sin detección de anomalías. | Detección local de descensos rápidos del nivel. |
| Solo se podía silenciar la alarma desde el tablero. | Se puede silenciar y reactivar por MQTT y desde el tablero. |
| Sin análisis de datos. | Módulo de IA con detección de anomalías multivariable (Isolation Forest) y recomendaciones operativas sobre la telemetría MQTT. |
| Reconexión de red pendiente. | Reconexión MQTT sin bucles de espera. |
| Credenciales en el código. | Los servicios Python (gateway e IA) leen las claves de variables de entorno. En el firmware las credenciales están escritas en el código; la copia publicada (anexo A) las lleva reemplazadas por marcadores de posición. |

---

## 11. Conclusiones, retos y trabajo futuro

### 11.1 Conclusiones

1. La separación en dos tareas FreeRTOS permite medir, activar alarmas y atender el tablero sin bloqueos.
2. La arquitectura nodo → broker → SQLite → nube permite el análisis local en el gateway y la visualización global.
3. La integración de VPD y variables atmosféricas enriquece la alerta frente a usar solo el nivel.
4. El módulo de IA, al ejecutarse como servicio externo por MQTT, añade detección de anomalías y recomendaciones sin modificar el firmware ni las alarmas locales.
5. El ESP32 se conectó con el broker Mosquitto de la Raspberry Pi 5, lo que valida la base de la comunicación MQTT. Falta documentar la validación del resto del flujo hacia la nube.

### 11.2 Retos presentados

- Acceso limitado en el tiempo a la Raspberry Pi 5 del laboratorio, que obligó a priorizar la conexión del ESP32 con el broker.
- Conectividad: el ESP32, el gateway y el PC deben compartir la misma red. La Raspberry Pi 5 usa una IP estática, que el firmware y el servicio de IA tienen configurada; por eso el sistema solo funciona en esa red.
- La reconexión MQTT no debe bloquear la medición ni el buzzer.
- El JSON no admite `NaN`; los valores no disponibles del BME280 se envían como `null`.
- Reinicios del ESP32: el registro serie mostró `flash_parts: partition 0 invalid magic number 0x0`, `Failed to verify partition table` y reinicios por watchdog (`TG0WDT_SYS_RESET`). Esto apunta a un problema de tabla de particiones o de configuración de la flash, no a un error del código (anexo E). El procedimiento de corrección es revisar en Arduino IDE la placa `DOIT ESP32 DEVKIT V1`, Flash Mode DIO, 40 MHz, el tamaño real de la flash, un esquema de particiones compatible y una velocidad de carga de 115200; si persiste, borrar la flash antes de cargar el firmware de nuevo.
- Calibración del ultrasonido: la calibración actual sale de la geometría del tanque de demostración y falta contrastarla con mediciones de referencia.
- Credenciales: las claves del firmware están en el código, por lo que deben sustituirse por marcadores en cualquier copia publicada y cambiarse si se expusieron.

### 11.3 Trabajo futuro

- Medición de caudal.
- Alimentación autónoma con panel solar y batería, y registro histórico persistente en el nodo.
- Cifrado TLS en MQTT (broker local y Ubidots) y gestión de credenciales por nodo.
- Gráficas y actualización por WebSocket en el tablero local.
- Mostrar el resultado de la IA en el tablero local y en la LCD.
- Múltiples nodos por gateway.
- Estimar el tiempo hasta el estado crítico y generar recomendaciones con un modelo de lenguaje validado contra los umbrales del sistema.
- Modelos de predicción entrenados con datos históricos reales.
- Calibrar el nivel contra una referencia y documentar los resultados del protocolo de pruebas.

---

## 12. Referencias

1. Ministerio de Ambiente y Desarrollo Sostenible, "Gobierno confirma inicio del fenómeno de El Niño y alerta sobre su alcance," Minambiente, Bogotá, Colombia, Jun. 2026.
2. Caracol Radio, "Fenómeno del Niño: los municipios en Cundinamarca con mayor riesgo de desabastecimiento de agua," Caracol Radio Bogotá, Jun. 16, 2026.
3. Infobae, "Fenómeno de El Niño en Colombia: estos son los 16 escenarios de riesgo que podría vivir Bogotá," Infobae Colombia, Jul. 08, 2026.
4. Gobernación de Cundinamarca, "Plan de Contingencia para el Fenómeno de El Niño," UAEGRD, Bogotá, Colombia, 2026.
5. R. G. Allen, L. S. Pereira, D. Raes y M. Smith, "Crop evapotranspiration: guidelines for computing crop water requirements," FAO Irrigation and Drainage Paper 56, FAO, Roma, 1998.
6. Bosch Sensortec, "BME280 Combined humidity and pressure sensor, datasheet."
7. OASIS, "MQTT Version 3.1.1," OASIS Standard, 2014 (ISO/IEC 20922:2016).
8. Eclipse Foundation, "Eclipse Mosquitto: documentación del broker MQTT."
9. Ubidots, "Documentación de la API MQTT."
10. SQLite Consortium, "SQLite documentation."
11. Espressif Systems, "ESP32 Series Datasheet" y documentación de FreeRTOS en ESP-IDF.
12. F. T. Liu, K. M. Ting y Z.-H. Zhou, "Isolation Forest," en *Proc. 8th IEEE Int. Conf. on Data Mining (ICDM)*, 2008, pp. 413–422.
13. F. Pedregosa *et al.*, "Scikit-learn: Machine Learning in Python," *Journal of Machine Learning Research*, vol. 12, pp. 2825–2830, 2011.

---

## 13. Anexos

| Anexo | Contenido | Archivo |
| :--- | :--- | :--- |
| A | Firmware completo y documentado del ESP32 | `AQUASENSE_ESP32.ino` (en el repositorio, con las credenciales reemplazadas por marcadores) |
| B | Servicio del gateway (MQTT → SQLite → Ubidots) | `gateway.py` (código a continuación) |
| C | Script de instalación del gateway | `setup_gateway.sh` (código a continuación) |
| D | Servicio de IA y dependencias | `servicio_ia_mqtt.py` y `requirements.txt` (código a continuación) |
| E | Diagnóstico del error de arranque del ESP32 | `diagnostico_error.txt` (resumen a continuación) |

> Las contraseñas y tokens (Wi-Fi, MQTT, tablero web, Ubidots) **no** deben aparecer en el código publicado. En el firmware, `WIFI_PASSWORD`, `MQTT_PASS` y `CLAVE_WEB` se reemplazan por marcadores de posición.

### Anexo B. `gateway.py`

```python
"""
AQUASENSE - Gateway IoT (Raspberry Pi)
1. Suscribe a Mosquitto local: aquasense/+/telemetria y aquasense/+/ia
2. Almacena telemetria en SQLite (aquasense.db)
3. Reenvia variables y recomendacion de IA a Ubidots por MQTT
"""

import json
import logging
import os
import sqlite3
import sys
import time
from pathlib import Path
import paho.mqtt.client as mqtt

# Broker local (Mosquitto)
LOCAL_HOST = os.getenv("AQUASENSE_MQTT_HOST", "127.0.0.1")
LOCAL_PORT = int(os.getenv("AQUASENSE_MQTT_PORT", "1883"))
LOCAL_USER = os.getenv("AQUASENSE_MQTT_USER", "aquasense")
LOCAL_PASS = os.getenv("AQUASENSE_MQTT_PASSWORD", "")

# Broker Ubidots (Nube)
UBIDOTS_HOST = "industrial.api.ubidots.com"
UBIDOTS_PORT = 1883
UBIDOTS_TOKEN = os.getenv("UBIDOTS_TOKEN", "")
UBIDOTS_DEVICE = os.getenv("UBIDOTS_DEVICE_LABEL", "aquasense-nodo1")

DB_PATH = Path(__file__).resolve().parent / "aquasense.db"

logging.basicConfig(level=logging.INFO, format="%(asctime)s | %(levelname)s | %(message)s")
log = logging.getLogger("aquasense-gateway")

ubidots_client = None
ultimo_estado_ia = {"anomalia_ia": 0, "recomendacion": "Esperando analisis IA"}


def init_db():
    conn = sqlite3.connect(DB_PATH)
    conn.execute("""
        CREATE TABLE IF NOT EXISTS lecturas (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            ts TEXT DEFAULT (datetime('now','localtime')),
            nodo TEXT,
            nivel REAL, distancia REAL, uv INTEGER,
            temperatura REAL, humedad REAL, presion REAL,
            vpd REAL, riesgo REAL, iep REAL,
            estado TEXT, anomalia INTEGER, sensor_us INTEGER
        )
    """)
    conn.commit()
    conn.close()


def guardar_sqlite(nodo, data):
    conn = sqlite3.connect(DB_PATH)
    conn.execute("""
        INSERT INTO lecturas (
            nodo, nivel, distancia, uv, temperatura, humedad, presion,
            vpd, riesgo, iep, estado, anomalia, sensor_us
        ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
    """, (
        nodo,
        data.get("nivel"), data.get("distancia"), data.get("uv"),
        data.get("temperatura"), data.get("humedad"), data.get("presion"),
        data.get("vpd"), data.get("riesgo"), data.get("iep"),
        data.get("estado"),
        1 if data.get("anomalia") else 0,
        1 if data.get("sensor_us") else 0,
    ))
    conn.commit()
    conn.close()


def publicar_ubidots(data):
    if not UBIDOTS_TOKEN or ubidots_client is None or not ubidots_client.is_connected():
        return

    payload = {}
    for k in ["nivel", "distancia", "uv", "temperatura", "humedad", "presion", "vpd", "riesgo", "iep"]:
        if data.get(k) is not None:
            payload[k] = data[k]

    payload["anomalia_local"] = 1 if data.get("anomalia") else 0
    payload["anomalia_ia"] = ultimo_estado_ia["anomalia_ia"]
    payload["estado_sistema"] = {
        "value": data.get("riesgo", 0),
        "context": {
            "estado": data.get("estado", "DESCONOCIDO"),
            "recomendacion_ia": ultimo_estado_ia["recomendacion"],
        },
    }

    topic = f"/v1.6/devices/{UBIDOTS_DEVICE}"
    ubidots_client.publish(topic, json.dumps(payload, ensure_ascii=False), qos=1)
    log.info("Datos reenviados a Ubidots (%s)", topic)


def on_local_connect(client, userdata, flags, reason_code, properties):
    if reason_code == 0:
        log.info("Gateway conectado a Mosquitto local")
        client.subscribe("aquasense/+/telemetria", qos=1)
        client.subscribe("aquasense/+/ia", qos=1)


def on_local_message(client, userdata, msg):
    global ultimo_estado_ia
    try:
        data = json.loads(msg.payload.decode("utf-8"))
    except Exception:
        return

    partes = msg.topic.split("/")
    nodo = partes[1] if len(partes) >= 3 else "nodo1"

    if msg.topic.endswith("/ia"):
        ultimo_estado_ia = {
            "anomalia_ia": 1 if data.get("anomalia") else 0,
            "recomendacion": data.get("recomendacion", data.get("mensaje", "")),
        }
        return

    if msg.topic.endswith("/telemetria"):
        guardar_sqlite(nodo, data)
        log.info("Registro guardado en SQLite [%s] nivel=%s%%", nodo, data.get("nivel"))
        publicar_ubidots(data)


def main():
    global ubidots_client
    if not LOCAL_PASS:
        log.error("Falta AQUASENSE_MQTT_PASSWORD.")
        return 2

    init_db()

    if UBIDOTS_TOKEN:
        ubidots_client = mqtt.Client(
            callback_api_version=mqtt.CallbackAPIVersion.VERSION2,
            client_id="AQUASENSE_GW_UBIDOTS",
            protocol=mqtt.MQTTv311,
        )
        ubidots_client.username_pw_set(UBIDOTS_TOKEN, "")
        ubidots_client.connect(UBIDOTS_HOST, UBIDOTS_PORT, keepalive=60)
        ubidots_client.loop_start()
        log.info("Cliente MQTT Ubidots iniciado")
    else:
        log.warning("UBIDOTS_TOKEN no definido: solo se guardara en SQLite local.")

    local_client = mqtt.Client(
        callback_api_version=mqtt.CallbackAPIVersion.VERSION2,
        client_id="AQUASENSE_GATEWAY",
        protocol=mqtt.MQTTv311,
    )
    local_client.username_pw_set(LOCAL_USER, LOCAL_PASS)
    local_client.on_connect = on_local_connect
    local_client.on_message = on_local_message

    local_client.connect(LOCAL_HOST, LOCAL_PORT, keepalive=60)
    try:
        local_client.loop_forever()
    except KeyboardInterrupt:
        pass
    finally:
        local_client.disconnect()
        if ubidots_client:
            ubidots_client.loop_stop()
            ubidots_client.disconnect()
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

### Anexo C. `setup_gateway.sh`

```bash
#!/usr/bin/env bash
set -e
sudo apt-get update
sudo apt-get install -y mosquitto mosquitto-clients python3-venv python3-pip sqlite3
sudo mosquitto_passwd -c -b /etc/mosquitto/passwd aquasense "${AQUASENSE_MQTT_PASSWORD:?Define AQUASENSE_MQTT_PASSWORD}"
sudo tee /etc/mosquitto/conf.d/aquasense.conf >/dev/null <<EOF
listener 1883 0.0.0.0
allow_anonymous false
password_file /etc/mosquitto/passwd
EOF
sudo systemctl restart mosquitto
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip paho-mqtt numpy scikit-learn
echo "Gateway listo. Ejecuta: python gateway.py y python servicio_ia_mqtt.py"
```

### Anexo D. `servicio_ia_mqtt.py` y `requirements.txt`

```python
"""
AQUASENSE - Servicio de deteccion de anomalias y recomendaciones mediante IA.
Se ejecuta en un PC/Raspberry Pi, NO dentro del ESP32.

Entrada:  aquasense/nodo1/telemetria
Salida:   aquasense/nodo1/ia
"""

import csv
import json
import logging
import math
import os
import sys
import time
from collections import deque
from pathlib import Path

import numpy as np
import paho.mqtt.client as mqtt
from sklearn.ensemble import IsolationForest

BROKER_HOST = os.getenv("AQUASENSE_MQTT_HOST", "10.77.207.50")
BROKER_PORT = int(os.getenv("AQUASENSE_MQTT_PORT", "1883"))
MQTT_USER = os.getenv("AQUASENSE_MQTT_USER", "aquasense")
MQTT_PASSWORD = os.getenv("AQUASENSE_MQTT_PASSWORD", "")

TOPIC_IN = "aquasense/nodo1/telemetria"
TOPIC_OUT = "aquasense/nodo1/ia"

BASE_DIR = Path(__file__).resolve().parent
CSV_PATH = BASE_DIR / "historial_ia.csv"

FEATURES = ["nivel", "distancia", "uv", "vpd", "iep"]
MIN_SAMPLES = 50
CONTAMINATION = 0.05

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s | %(levelname)s | %(message)s",
)
log = logging.getLogger("aquasense-ia")

client = None
model = None
training_rows = []
recent_levels = deque(maxlen=12)  # Ultimo minuto (12 muestras cada 5 s)


def valid_number(value):
    try:
        if value is None:
            return False
        number = float(value)
        return math.isfinite(number)
    except (TypeError, ValueError):
        return False


def extract_features(payload):
    """Extrae features. Si BME280 no esta disponible (null), usa valores neutros."""
    if not all(valid_number(payload.get(k)) for k in ["nivel", "distancia", "uv"]):
        return None
    nivel = float(payload["nivel"])
    distancia = float(payload["distancia"])
    uv = float(payload["uv"])
    vpd = float(payload["vpd"]) if valid_number(payload.get("vpd")) else 0.8
    iep = float(payload["iep"]) if valid_number(payload.get("iep")) else 20.0
    return [nivel, distancia, uv, vpd, iep]


def load_history():
    rows = []
    if not CSV_PATH.exists():
        return rows
    try:
        with CSV_PATH.open("r", newline="", encoding="utf-8") as file:
            for row in csv.DictReader(file):
                feats = extract_features(row)
                if feats is not None:
                    rows.append(feats)
    except (OSError, csv.Error) as exc:
        log.warning("No se pudo leer el historial previo: %s", exc)
    return rows


def append_history(values, payload):
    new_file = not CSV_PATH.exists()
    with CSV_PATH.open("a", newline="", encoding="utf-8") as file:
        writer = csv.writer(file)
        if new_file:
            writer.writerow(["fecha_pc", *FEATURES, "estado_esp32", "riesgo_esp32"])
        writer.writerow([
            time.strftime("%Y-%m-%d %H:%M:%S"),
            *values,
            payload.get("estado", ""),
            payload.get("riesgo", ""),
        ])


def generar_recomendacion(status, values, tasa_cambio_min):
    """Genera diagnostico y recomendacion operativa segun variables y tendencia."""
    nivel, distancia, uv, vpd, iep = values

    if status == "ANOMALIA":
        if tasa_cambio_min is not None and tasa_cambio_min <= -5.0:
            return (
                f"ANOMALIA CRITICA: Caida acelerada de nivel ({tasa_cambio_min:.1f} %/min). "
                "Recomendacion: Inspeccionar inmediatamente valvula de salida, tuberias o posibles fugas en el tanque."
            )
        if nivel >= 80.0:
            return (
                f"ANOMALIA POR SOBRELLENADO: Nivel en {nivel:.1f}% (distancia {distancia:.1f} cm). "
                "Recomendacion: Cerrar valvula de entrada para evitar desbordamiento."
            )
        if nivel <= 20.0:
            return (
                f"ANOMALIA POR DESABASTECIMIENTO: Nivel critico en {nivel:.1f}%. "
                "Recomendacion: Activar suministro de respaldo e iniciar racionamiento preventivo."
            )
        return (
            "ANOMALIA MULTIVARIABLE: Combinacion atipica de nivel y demanda atmosferica. "
            "Recomendacion: Verificar obstrucciones en el sensor HC-SR04 y revisar consumo de red."
        )

    # Estado NORMAL
    if vpd >= 1.5 or iep >= 60.0:
        return (
            f"Operacion normal con alta demanda evaporativa (VPD={vpd:.2f} kPa, IEP={iep:.0f}/100). "
            "Recomendacion: Cubrir o sombrear el reservorio y programar recarga en horas de menor radiacion."
        )
    if nivel < 40.0:
        return (
            f"Patron estable pero en franja de vigilancia ({nivel:.1f}%). "
            "Recomendacion: Planificar reabastecimiento preventivo antes de descender del 20%."
        )
    return (
        f"Sistema estable (nivel {nivel:.1f}%, VPD {vpd:.2f} kPa). "
        "Recomendacion: Mantener monitoreo rutinario sin intervenciones."
    )


def publish_result(status, message, recomendacion="", values=None, score=None, tasa=None):
    result = {
        "estado_ia": status,
        "mensaje": message,
        "recomendacion": recomendacion,
        "tasa_nivel_pct_min": round(tasa, 2) if tasa is not None else None,
        "muestras_entrenamiento": len(training_rows),
        "modelo_listo": model is not None,
        "timestamp_pc": time.strftime("%Y-%m-%dT%H:%M:%S"),
        "variables": dict(zip(FEATURES, values)) if values else None,
        "anomalia": status == "ANOMALIA",
        "score": round(score, 4) if score is not None else None,
        "metodo": "IsolationForest-Multivariable",
    }
    if client is not None and client.is_connected():
        info = client.publish(TOPIC_OUT, json.dumps(result, ensure_ascii=False), qos=1, retain=True)
        if info.rc != mqtt.MQTT_ERR_SUCCESS:
            log.warning("No se pudo publicar el resultado IA (rc=%s)", info.rc)
    log.info("IA [%s]: %s | %s", status, message, recomendacion)


def on_connect(mqtt_client, userdata, flags, reason_code, properties):
    if reason_code == 0:
        log.info("Conectado al broker MQTT %s:%s", BROKER_HOST, BROKER_PORT)
        mqtt_client.subscribe(TOPIC_IN, qos=1)
        publish_result("EN_APRENDIZAJE", "Esperando telemetria valida del ESP32.")
    else:
        log.error("Conexion MQTT rechazada: %s", reason_code)


def on_disconnect(mqtt_client, userdata, disconnect_flags, reason_code, properties):
    if reason_code != 0:
        log.warning("Conexion MQTT interrumpida; el cliente intentara reconectar.")


def on_message(mqtt_client, userdata, message):
    global model, training_rows
    try:
        payload = json.loads(message.payload.decode("utf-8"))
    except (UnicodeDecodeError, json.JSONDecodeError):
        log.warning("Mensaje MQTT ignorado: JSON invalido.")
        return

    if payload.get("sensor_us") is not True:
        publish_result(
            "LECTURA_INVALIDA",
            "Se descarto una lectura con sensor_us=false.",
            "Revisar cableado TRIG/ECHO del sensor ultrasonico HC-SR04.",
        )
        return

    values = extract_features(payload)
    if values is None:
        publish_result(
            "LECTURA_INVALIDA",
            "La telemetria no contiene nivel, distancia y UV validos.",
            "Verificar formato JSON emitido por el nodo ESP32.",
        )
        return

    if not (0.0 <= values[0] <= 100.0 and 0.0 <= values[1] <= 500.0 and 0 <= values[2] <= 4095):
        publish_result(
            "LECTURA_INVALIDA",
            "Una o mas variables estan fuera de rango fisico.",
            "Comprobar calibracion de tanque (DISTANCIA_VACIO / DISTANCIA_LLENO).",
        )
        return

    now = time.time()
    recent_levels.append((now, values[0]))
    tasa_cambio_min = None
    if len(recent_levels) >= 2:
        dt_min = (recent_levels[-1][0] - recent_levels[0][0]) / 60.0
        if dt_min > 0.05:
            tasa_cambio_min = (recent_levels[-1][1] - recent_levels[0][1]) / dt_min

    try:
        append_history(values, payload)
    except OSError as exc:
        log.error("No se pudo guardar historial CSV: %s", exc)

    if model is None:
        training_rows.append(values)
        if len(training_rows) < MIN_SAMPLES:
            publish_result(
                "EN_APRENDIZAJE",
                f"Recolectando datos: {len(training_rows)}/{MIN_SAMPLES} muestras validas.",
                "Mantener operacion normal para establecer linea base.",
                values,
                tasa=tasa_cambio_min,
            )
            return
        model = IsolationForest(n_estimators=200, contamination=CONTAMINATION, random_state=42)
        model.fit(np.asarray(training_rows, dtype=float))
        publish_result(
            "MODELO_LISTO",
            "Modelo entrenado con las primeras 50 muestras validas.",
            "Monitoreo inteligente activo.",
            values,
            tasa=tasa_cambio_min,
        )
        return

    prediction = int(model.predict(np.asarray([values], dtype=float))[0])
    score = float(model.decision_function(np.asarray([values], dtype=float))[0])
    status = "ANOMALIA" if prediction == -1 else "NORMAL"
    msg = (
        "La lectura se aleja del patron multivariable aprendido."
        if status == "ANOMALIA"
        else "Lectura dentro del patron aprendido."
    )
    rec = generar_recomendacion(status, values, tasa_cambio_min)
    publish_result(status, msg, rec, values, score, tasa_cambio_min)


def main():
    global client, model, training_rows
    if not MQTT_PASSWORD:
        log.error("Falta AQUASENSE_MQTT_PASSWORD. Configura la variable de entorno.")
        return 2

    training_rows = load_history()
    if len(training_rows) >= MIN_SAMPLES:
        model = IsolationForest(n_estimators=200, contamination=CONTAMINATION, random_state=42)
        model.fit(np.asarray(training_rows, dtype=float))
        log.info("Modelo restaurado desde CSV con %d muestras.", len(training_rows))

    client = mqtt.Client(
        callback_api_version=mqtt.CallbackAPIVersion.VERSION2,
        client_id="AQUASENSE_IA_PC",
        protocol=mqtt.MQTTv311,
    )
    client.username_pw_set(MQTT_USER, MQTT_PASSWORD)
    client.on_connect = on_connect
    client.on_disconnect = on_disconnect
    client.on_message = on_message
    client.reconnect_delay_set(min_delay=1, max_delay=30)

    try:
        client.connect(BROKER_HOST, BROKER_PORT, keepalive=60)
        client.loop_forever()
    except KeyboardInterrupt:
        log.info("Servicio detenido por el usuario.")
    finally:
        if client is not None:
            client.disconnect()
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

```text
paho-mqtt>=2.0,<3.0
numpy>=1.24
scikit-learn>=1.3
```

### Anexo E. Diagnóstico del error de arranque

El registro del Monitor Serie muestra `flash_parts: partition 0 invalid magic number 0x0`, `Failed to verify partition table`, `load partition table error` y reinicios posteriores (`TG0WDT_SYS_RESET`). El ESP32 no logra validar la tabla de particiones de la flash: es un problema de arranque, configuración o contenido de la flash, no un error de sintaxis ni algo causado por el servicio de IA.

Comprobaciones sugeridas en Arduino IDE: placa `DOIT ESP32 DEVKIT V1`, Flash Mode `DIO`, Flash Frequency `40 MHz`, Flash Size igual a la capacidad real del módulo, un Partition Scheme compatible con esa capacidad y Upload Speed `115200`. Si persiste, se puede usar `Erase All Flash Before Sketch Upload` (si el IDE lo ofrece), que borra los datos guardados en la flash, y volver a cargar el firmware.

---

## 14. Declaración de uso de herramientas de IA

> Sección obligatoria según el enunciado. Los trabajos que usaron IA y no incluyen esta declaración no serán evaluados.

### 14.1 IA consultada

- Claude (Anthropic), a través de la aplicación de chat.
- Un segundo asistente de IA conversacional, usado para la versión mejorada del servicio de IA y para el código del gateway (SQLite y Ubidots).

### 14.2 Preguntas enviadas

La tabla resume las consultas realizadas; las conversaciones completas se conservan en los historiales de chat de los integrantes.

| # | Uso | Instrucción enviada (resumen) |
| :-: | :--- | :--- |
| 1 | Integración del gateway | "¿Cómo podemos integrar lo que tenemos en una Raspberry Pi?" |
| 2 | Instalación de la Raspberry Pi y Mosquitto | Solicitud de un paso a paso para grabar la SD, conectarse por SSH e instalar y probar Mosquitto |
| 3 | Revisión y ajuste del firmware | "Edita el código y envíamelo", con el firmware del ESP32 con FreeRTOS y MQTT |
| 4 | Diagnóstico de errores | Consultas sobre errores de SSH, de depuración y de reinicio del ESP32, con los registros del Monitor Serie |
| 5 | Simulación del gateway | Consulta sobre el uso de una máquina virtual en lugar de la Raspberry Pi |
| 6 | Redacción de la wiki | Solicitud de ayuda para actualizar la wiki del Challenge #2 al Challenge #3 |
| 7 | Módulo de IA | Solicitud de un servicio de IA que use la telemetría MQTT sin modificar el firmware |
| 8 | Edición final de la wiki | Solicitud de editar el archivo `.md` de la wiki con base en el firmware y el servicio de IA entregados |
| 9 | Mejora del servicio de IA y gateway | Solicitud a un segundo asistente para añadir variables ambientales y recomendaciones a la IA, y generar `gateway.py` y `setup_gateway.sh` con SQLite y Ubidots |

### 14.3 Cómo se validó la respuesta de la IA y cómo se aplicó

| Aporte de la IA | Validación realizada | Aplicación en la solución |
| :--- | :--- | :--- |
| Estructura de tareas FreeRTOS y MQTT en el firmware | El firmware se cargó y ejecutó en el ESP32 (Monitor Serie) y se conectó al broker Mosquitto de la Raspberry Pi 5 | Firmware final (anexo A) |
| Configuración de Mosquitto con autenticación | Configurado en la Raspberry Pi 5 con usuario y contraseña; el ESP32 se conecta con esas credenciales | Gateway (§6.5) |
| Servicio `gateway.py` y esquema SQLite | Pendiente de validación en ejecución con datos reales | Anexo B |
| Ecuaciones de VPD y constante psicrométrica | Contraste con las expresiones de FAO-56 [5] | §6.3 |
| Servicio `servicio_ia_mqtt.py` (Isolation Forest y recomendaciones) | Se verificó que use los campos del JSON que publica el firmware (`nivel`, `distancia`, `uv`, `vpd`, `iep`, `sensor_us`); pendiente de validación con datos reales | Anexo D, §6.7 |
| Diagnóstico del error de arranque del ESP32 | Contraste del diagnóstico con el registro del Monitor Serie | §11.2, anexo E |
| Redacción de la documentación | Revisión del contenido por los integrantes que redactaron la wiki | Esta wiki |

# Integrantes  
- Esteban Forero
- Joel Alba
- Sebastían Gómez

# Resumen General

El presente informe expone una solución aproximada a un ecosistema IoT para la detección de los indencios forestales que ocurren en los cerros orientales de Bogotá, mediante un sistema de alarma. En este sentido, el objetivo del proyecto consistió en diseñar un prototipo funcional que abarcara distintos componentes como sensores, un sistema de procesamiento de información y actuadores, con el fin de brindar un monitoreo periodico de factores producto o característicos del fuego, como el humo y flamas, de modo que al detectar la presencia o un aumento en dichos indicadores, se activara una alarma que avisará el fenómeno y contribuyera a una evacuación de la zona. En la fase experimental se utilizaron elementos como un Arduino UNO, un display LCD 16x2 I2C, una bocina, sensores (temperatura, gas y flama), LEDs, entre otros. Finalmente, se cumplió con el propósito del laboratorio, al presentar una mecanismo funcional y aplicable a un entorno real.

# Motivación

Los incendios forestales son un factor altamente riesgoso en Chía, Cundinamarca. Según [1] existen 5011.10 ha de coberturas vegetales que se encuentran en alta susceptibilidad con respecto a los incendios forestales. En este sentido, el diseño de una solución que permita una automatización en la detección de incendios forestales, puede ser una gran oportunidad de impacto en el municipio, logrando causar una evacuación y acción apagaindendios inmediante, para conservar la biodiversidad del territorio e incluso las vidas de las comunidades que estén cercanas a dichas zonas vegetales, junto con sus respectivos hogares.

# Justificación

La generación de un sistema de detección de alarma, que tenga la capacidad de capturar fenómenos relacionados al fuego (como la temperatura, el humo y la flama), puede ser crucial para salvaguardar las comunidades cercanas a coberturas vegetales y reducir el tiempo de proceder del equipo de bomberos, para extinguir el fuego. De este modo, la solución planteada en este informe es pertinente debido a que posee un sistema de adquisición de información a través de sensores, un apartado de procesamiento donde se tomarán desiciones a partir de los datos captados, y finalmente unos dispositivos actuadores, que brindarán información tanto del estado continuo de la cobertura vegetal, como alerta de peligro frente a un incendio forestal. Asimismo, la inclusión
de un servidor web resulta efectivo para la visualización de variables en tiempo real, ajuste de umbrales (temperatura y gas) y desactivación de alarmas de forma remota. De este modo, la aplicación de la propuesta planteada tiene el potencial para solucionar y controlar la detección de incendios forestales de forma remota a nivel municipal.

# Estructura de la Documentación

| **Sección**                          | **Subsección**                                      |
|--------------------------------------|----------------------------------------------------|
| 1. [Solución Propuesta](#solución-propuesta) | 1.1. [Restricciones de Diseño](#restricciones-de-diseño) |
|                                      | 1.2. [Arquitectura Propuesta](#arquitectura-propuesta)   |
|                                      | 1.3. [Desarrollo Teórico Modular](#desarrollo-teórico-modular) |
| 2. [Configuración Experimental, Resultados y Análisis](#configuración-experimental-resultados-y-análisis) | 2.1. [Configuración Experimental](#configuración-experimental) |
|                                      | 2.2. [Resultados y Análisis](#resultados-y-análisis) |
|                                      | 2.3. [Autoevaluación del Protocolo de Pruebas](#autoevaluación-del-protocolo-de-pruebas) |
| 3. [Conclusiones y Retos](#conclusiones-y-retos) | 3.1. [Conclusiones](#conclusiones) |
|                                      | 3.2. [Retos](#retos) |
| 4. [Referencias](#referencias)       | |
| 5. [Anexos](#anexos)                 | |
| 6. [Video](#video)                   | |

# 1. Solución Propuesta

## 1.1 Restricciones de Diseño 

Existen muchas limitaciones al idear soluciones en un mundo donde los factors que nos rodean cambian constantemente. Dado esto, la implementación de un sistema de detección de alarmas forestales puede enfrentar ciertas limitaciones, resumidas a continuación:

- Económica: En la actualidad existen un sin fin de microcontroladores que cuentan con una gran variedad de funcionalidades. No obstante, el factor monetario es característico en la selección de dicho dispositivo. En este sentido, la ESP32 presenta un balance adecuado entre los requerimientos del sistema y el factor monetario, debido a su bajo precio a comparación de microcontroladores de alta gama.

- Escalabilidad: La solución propuesta se enfoca en el funcionamiento del prototipo en un árbol. Sin embargo, la implementación de cada dispositivo para cada árbol puede resultar ser un factor complejo y no ventajoso. Por tanto, el número de dispositivos y su ubicación debe ser estratégica para capturar de manera precisa los factores medidos.

- Velocidad: Dado que la ESP32 no es un microcontrolador de alta gama, posee ciertas limitaciones en cuanto al número de solicitudes que puede recibir. Por tanto, se tuvó que seleccionar un tiempo preciso para que se enviará la información.

### Establecimiento de Umbrales para la Detección de Gases

El sensor MQ-2 es ampliamente utilizado en sistemas de detección de incendios y monitoreo ambiental debido a su sensibilidad a gases inflamables y humo. En diversos proyectos de detección de incendios forestales basados en IoT, se han utilizado umbrales de referencia cercanos a **400 unidades en la lectura analógica**, como punto de partida para la detección de gases. 

Sin embargo, es fundamental destacar que este valor debe **ajustarse durante la fase de testeo en el ambiente específico** donde se instalará el sensor, ya que **factores ambientales como la temperatura, la humedad y la concentración base de gases** afectan su comportamiento. Por esta razón, se recomienda realizar una **calibración en campo** para determinar un umbral preciso y confiable, reduciendo así los falsos positivos y asegurando una respuesta adecuada del sistema [2].
## 1.2. Arquitectura Propuesta

En lo que concierne a la arquitectura planteada, a continuación se exponen los distintos módulos que generalizan la propuesta:

- **Módulo de Sensores**: Compuesto por sensores de temperatura (DS180b120), gas(MQ-2) y llama, encargados de monitorear las condiciones ambientales, donde el sensor de flama transimitrá información en forma de señal digital, el sensor de gas señales análogas y el sensor de temperatura transmitirá datos usando el protocolo OneWire.

- **Módulo de Procesamiento**: Consiste en la etapa de recepción, procesamiento y toma de desiciones a partir de los datos adquiridos. En este sentido, el Hardware del modulo corresponderá a una ESP32 (WROOM-32), que recibirá señales tanto digitales como análogas en sus distintos puertos. Del mismo modo, dicho dispositivo contendrá un programa que actuará constantemente, enviando información al display LCD por I2C o enviando señales digitales para activar el piezo buzzer y el LED RGB. Finalmente, dicho componente simulará un servidor web, de manera que constantemente estará respondiendo solicitudes del módulo de monitoreo, encontrando información de las variables y tipo de riesgo de incendio forestal del entorno (bajo, moderado, alto).

- **Módulo de Monitoreo**: Este apartado corresponderá a los distintos dispositivos conectados a la WLAN de la alcaldia, que tendrán la posibilidad de observar los factores de los bosques forestales y el riesgo frente a incendios en tiempo real mediante una página web. De igual manera, dichos aparatos tendrán la potestad de controlar remotamente factores como el umbral de gas, cambio de temperatura repentino y la desactivación de alarmas.
- **Módulo de Monitoreo**: Este módulo es el encargado de mostrar señales tanto visuales como auditivas, con respecto a la detección de incendios forestales. De esta manera, el display LCD mostrará los valores de temperatura y gas del ambiente, el LED RGB indicará uno de los 3 estados de la alarma y el piezzo buzzer sonará frente a la detección absoluta de un incendio forestal.



![Diagrama de arquitectura del sistema IoT](https://github.com/Joel-109/Challenge_2_IoT/blob/main/Diagrama_de_Bloques_Challenge2_IoT.png?raw=true)

## 1.3 Desarrollo Teórico Modular
### 1.3 Desarrollo Teórico Modular

En esta sección, se describe el desarrollo teórico modular del sistema IoT para la detección de incendios forestales, con un enfoque en el flujo del programa y su representación en el diagrama de flujo UML. Este diseño modular organiza el sistema en tareas paralelas que interactúan de manera coordinada para garantizar la monitorización y control en tiempo real. A continuación, se detalla cómo el flujo del programa está estructurado y cómo las tareas se relacionan entre sí.

---

#### Arquitectura Modular y Flujo del Programa

El sistema utiliza una arquitectura modular basada en un microcontrolador ESP32, diseñado para ejecutar múltiples tareas en paralelo. Estas tareas incluyen la lectura de sensores, la actualización del display, la gestión de alarmas y el control remoto vía web. El diagrama UML representa este flujo, mostrando la inicialización del hardware, la creación de tareas y su operación continua. Las tareas se comunican mediante señales (como `SENSOR_VALS_SIGNAL` y `RISK_SIGNAL`) y usan mutexes (como `CONFIG` y `VALUE_HISTORY`) para sincronizar el acceso a datos compartidos.

![Diagrama UML](https://github.com/Joel-109/Challenge_2_IoT/blob/main/Diagrama_UML.jpeg?raw=true)

Este diagrama de flujo muestra cómo las tareas operan simultáneamente, cada una con un propósito específico, y cómo el programa fluye a través de señales y sincronización para mantener la coherencia de los datos.

---

#### Flujo Detallado del Programa

El flujo del programa se divide en etapas clave, desde la inicialización hasta la ejecución continua de las tareas. A continuación, se explica cada etapa:

**1. Inicialización del Sistema**

- **Configuración del Hardware:**  
  Se inicializan los pines GPIO para sensores (temperatura, gas, llama), actuadores (LEDs, buzzer), el display LCD, el módulo Wi-Fi y el servidor web.

- **Creación de Tareas:**  
  Se lanzan tareas asíncronas que se ejecutan en paralelo en los núcleos del ESP32, cada una dedicada a una función específica.

**Flujo:**  
- Encendido → Configuración del hardware → Creación de tareas → Ejecución paralela de tareas.

---

**2. Sensor Reader Task: Recolección de Datos**

- **Bucle Continuo:**  
  - Lee los sensores cada 100 ms.
  - Empaqueta los datos en un objeto `SensorValues`.
  - Envía los datos a través de `SENSOR_VALS_SIGNAL`.
  - Espera 100 ms antes de repetir.

- **Rol en el Flujo:**  
  Actúa como la fuente de datos del sistema, iniciando el flujo al proporcionar lecturas frescas para las demás tareas.

**Flujo:**  
- Leer sensores → Empaquetar datos → Enviar `SENSOR_VALS_SIGNAL` → Esperar 100 ms → Repetir.

---

**3. Display Task: Procesamiento y Visualización**

- **Bucle Continuo:**  
  - Espera `SENSOR_VALS_SIGNAL`.
  - Bloquea el mutex `CONFIG` para leer la configuración (e.g., umbrales).
  - Actualiza el display LCD con los valores de sensores.
  - Calcula el nivel de riesgo (Bajo, Moderado, Alto) y lo envía vía `RISK_SIGNAL`.
  - Gestiona el historial de datos bloqueando `VALUE_HISTORY` cuando es necesario.

- **Rol en el Flujo:**  
  Procesa los datos recibidos, los muestra al usuario y pasa el nivel de riesgo a la siguiente tarea.

**Flujo:**  
- Esperar `SENSOR_VALS_SIGNAL` → Bloquear `CONFIG` → Actualizar LCD → Calcular riesgo → Enviar `RISK_SIGNAL` → Gestionar historial → Repetir.

---

**4. Alarms Task: Respuesta Inmediata**

- **Bucle Continuo:**  
  - Espera `RISK_SIGNAL`.
  - Ajusta los actuadores (LED RGB y buzzer) según el nivel de riesgo:
    - Bajo: LED verde, buzzer apagado.
    - Moderado: LED azul, buzzer apagado.
    - Alto: LED rojo, buzzer encendido.

- **Rol en el Flujo:**  
  Finaliza el flujo de respuesta local, proporcionando alertas inmediatas basadas en el riesgo calculado.

**Flujo:**  
- Esperar `RISK_SIGNAL` → Configurar LEDs y buzzer → Repetir.

---

**5. Web Tasks: Interacción Remota**

- **Bucle Continuo:**  
  - Escucha solicitudes HTTP.
  - Procesa rutas como:
    - `GET /values/now`: Usa `SENSOR_VALS_SIGNAL` y `RISK_SIGNAL` para datos en tiempo real.
    - `GET /values/history`: Bloquea `VALUE_HISTORY` para enviar el historial.
    - `POST /config`: Bloquea `CONFIG` para actualizar la configuración.

- **Rol en el Flujo:**  
  Extiende el flujo del programa al ámbito remoto, permitiendo monitoreo y control desde un cliente web.

**Flujo:**  
- Esperar solicitud HTTP → Procesar solicitud (usar señales/mutexes) → Enviar respuesta → Repetir.

---

#### Relación con el Diagrama de Flujo

El "Desarrollo Teórico Modular" está íntimamente ligado al diagrama de flujo UML, que visualiza cómo:
- **El programa inicia** con la configuración y creación de tareas.
- **Las tareas fluyen en paralelo**, cada una con un bucle continuo.
- **Las señales conectan las tareas**, permitiendo que los datos fluyan de la lectura de sensores al procesamiento, las alarmas y la interfaz web.
- **Los mutexes aseguran la integridad**, controlando el acceso a recursos compartidos en este flujo.

Por ejemplo, el flujo secuencial típico sería:  
- Sensor Reader Task genera datos → Display Task los procesa y calcula riesgo → Alarms Task activa alertas → Web Tasks responden a solicitudes remotas.


# 2. Configuración Experimental, Resultados y Análisis

## 2.1 Cofiguración Experimental

A continuación, se detallan las conexiones físicas de los sensores, actuadores y periféricos utilizados en la arquitectura del sistema IoT de detección de incendios, basados en el microcontrolador *ESP32*.

### Microcontrolador Central: ESP32

La ESP32 se encarga de recibir las lecturas de los sensores, procesar la información, determinar el nivel de riesgo y activar los actuadores correspondientes. La comunicación con la pantalla LCD se realiza mediante el protocolo *I2C*, mientras que los sensores y actuadores restantes se conectan a través de pines GPIO. Además, en otro hilo funciona como servidor web para mostrar la información en tiempo real.

---

### Conexiones de Sensores

| Sensor               | Descripción                         | Pin de datos ESP32 |
|----------------------|-------------------------------------|---------------------|
| MQ-2                 | Sensor de gases y humo              | GPIO 34             |
| Sensor de flama      | Detecta presencia de fuego          | GPIO 19             |
| DS18B20              | Sensor de temperatura digital       | GPIO 15             |

---

### Conexiones de Pantalla LCD I2C (16x2)

| Componente       | Función            | Pin ESP32 |
|------------------|--------------------|-----------|
| SDA              | Datos I2C          | GPIO 23   |
| SCL              | Reloj I2C          | GPIO 18   |
| Dirección I2C    | Comunicación       | 0x27      |

---

### Conexiones de Actuadores

| Actuador               | Descripción                    | Pin ESP32 |
|------------------------|--------------------------------|-----------|
| LED RGB (Rojo)         | Canal rojo del LED             | GPIO 12   |
| LED RGB (Verde)        | Canal verde del LED            | GPIO 13   |
| LED RGB (Azul)         | Canal azul del LED             | GPIO 14   |
| Buzzer piezoeléctrico  | Alarma sonora                  | GPIO 27   |

---

### Vista en Simulación Wokwi

Este sistema puede ser simulado en [Wokwi](https://wokwi.com/) usando la arquitectura antes descrita. Para acceder al circuito funcional completo:

**[Enlace al circuito en Wokwi](https://wokwi.com/projects/406970337403875329)**

![Circuito](https://github.com/Joel-109/Challenge_2_IoT/blob/main/Circuito.jpeg?raw=true)

## 2.2 Resultados y Análisis

En esta sección, se presentan los resultados obtenidos durante las pruebas del prototipo funcional de un sistema IoT diseñado para la detección en tiempo real de incendios forestales en los cerros orientales de Bogotá. A continuación, se ofrece un análisis detallado de estos resultados, destacando la eficiencia del sistema, la detección adaptable de temperatura y las ventajas en seguridad logradas gracias al uso de Rust y las herramientas de sincronización de Embassy.

### Resultados

A continuación, se detallan los principales hallazgos de las pruebas experimentales, enfocados en el rendimiento de los sensores, la capacidad de respuesta del sistema y la funcionalidad del tablero de control:

1. Rendimiento de los Sensores

- Sensor de Temperatura (DS18B20):  
  El sensor mostró una precisión de ±0.5°C en un rango de -10°C a +85°C, según su datasheet [3]. Detectó incrementos de temperatura de 5°C en pocos segundos, lo que lo hace ideal para identificar riesgos de incendio de manera temprana.

- Sensor de Gas (MQ-2):  
  Se estableció un umbral de 600 unidades (ajustado desde 1500 tras pruebas iniciales) para detectar gases inflamables y humo, optimizando su sensibilidad.

2. Capacidad de Respuesta del Sistema

- Las alarmas (buzzer y LED RGB) se activaron en un promedio de 0.8 segundos tras detectar condiciones de riesgo alto o moderado, asegurando una respuesta oportuna en caso de emergencia.

3. Funcionalidad del Tablero de Control

El tablero de control, alojado en el servidor web de la ESP32, ofreció las siguientes características:

- Visualización en Tiempo Real:  
  Los valores actuales de temperatura, gas y llamas se actualizaron con un retraso menor a 100 ms mediante la ruta /values/now.

- Histórico Reciente:  
  Las últimas 10 lecturas se presentaron en la ruta /values/history, separadas por "|".

- Control Remoto:  
  A través de la ruta /config (método POST), se ajustaron umbrales y se desactivaron alarmas, con los cambios reflejados de manera efectiva en la ESP32.

4. Detección Adaptable de Temperatura

- Nuestro método permite ajustar el intervalo del delta de temperatura y otras variables en tiempo real desde el tablero de control. Esto se logra enviando comandos a través de /config, modificando dinámicamente el umbral de detección sin necesidad de reprogramar el dispositivo, lo que asegura flexibilidad ante condiciones ambientales cambiantes.

### Análisis

A continuación, se evalúan los resultados, destacando la eficiencia del sistema, la detección adaptable de temperatura y las ventajas de seguridad obtenidas con Rust y Embassy en comparación con alternativas como FreeRTOS.

1. Eficiencia y Rendimiento del Sistema

La implementación en Rust con Embassy permitió un manejo asíncrono eficiente, minimizando la latencia y optimizando el uso de recursos. Comparado con FreeRTOS, Rust con Embassy ofrece tiempos de interrupción más bajos (1.450 µs frente a 2.962 µs) y un menor uso de memoria estática (872 bytes frente a 5480 bytes), según un estudio de 2022 realizado por Tweede Golf (https://tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown). Esto se traduce en un menor consumo energético, permitiendo que el dispositivo permanezca operativo durante más tiempo.

2. Detección Adaptable de Temperatura con Nuestro Método

Nuestro enfoque de detección adaptable de temperatura, implementado mediante un ring buffer, permite un control preciso de los datos y la selección del punto en el tiempo desde el cual se mide el delta de temperatura. Esto proporcionó mayor flexibilidad durante la calibración de los sensores, adaptándose eficazmente a las necesidades del entorno.

3. Seguridad Gracias a Rust y Embassy

El uso de Rust junto con las herramientas de sincronización de Embassy, como mutexes y signals, garantizó un alto nivel de seguridad en el sistema. Por ejemplo[4]:

- Mutex<CriticalSectionRawMutex, Config>:  
  Protege el acceso concurrente a la configuración del sistema (almacenada en CONFIG), evitando condiciones de carrera cuando múltiples tareas intentan leer o modificar umbrales simultáneamente.

- Signal<CriticalSectionRawMutex, SensorValues>:  
  Facilita una comunicación segura entre tareas asíncronas, como la lectura de sensores y la actualización del servidor web, asegurando que los datos sean consistentes y confiables.

Estas herramientas eliminan riesgos comunes en sistemas embebidos, como accesos concurrentes no sincronizados, mejorando la integridad del sistema en comparación con FreeRTOS, cuya seguridad depende más de la disciplina del programador si no se implementan herramientas adicionales.

4. Escalabilidad y Mejoras Futuras

- Consumo de Memoria:  
  Con 72 KB utilizados, optimizar el almacenamiento será clave para escalar el sistema.

- Calibración Dinámica:  
  Implementar ajustes automáticos de umbrales basados en patrones ambientales podría mejorar la precisión.

- Eficiencia Energética:  
  Incorporar modos de bajo consumo aumentaría la autonomía del dispositivo en áreas remotas.

# 3. Conclusiones y Retos

## 3.1 Conclusiones

En cuanto a las conclusiones, se evidenció un correcto funcionamiento de los 4 módulos planteados, donde los sensores lograron captar de manera efectiva las variables planteadas, tales como temperatura, gases y flamas. Del mismo modo, el procesamiento de los datos capturados resultó efectivo para la recepción y procesamiento de los datos recibidos por los distintos módulos, permitiendo identificar el estado de aleta, con comparaciones internas señaladas en el código. El módulo de monitoreo cumplió su proposito de poder acceder a las variables capturadas por el sistema embebido, a pesar de presentar ciertas latencias en la adquisición de la información. También, dicho módulo permitió desactivar correctamente la alarma y modificar los umbrales de las variables de manera eficaz. Finalmente, el apartado de actuadores resultó adecuado para la alerta de un sistema forestal, dando una señal visual (LED RGB en rojo) y una señal auditiva (sonido del buzzer), además de brindar constantemente información de la temperatura y gases del ambiente.

## 3.2 Retos

En lo referente a los retos que se tuvieron que enfrentar a lo largo del laboratorio, se encuentran:

- Divisor de Voltaje: Varios dispositivos requieren 5V para operar de manera correcta, de manera que el sensor de humo MQ-2 brindaba una salida de 5V que la ESP32 era incapaz de leer de manera correcta, debido a su bajo nivel de recepción en sus puertos. En este sentido, se tuvo que crear un divisor de voltaje, que permitiera dar un voltaje soportable para la ESP32.
- Cantidad de Solicitudes: Debido a que la ESP32 es un sistema embebido de gama media, presentó ciertos problemas de congestión al recibir una gran cantidad de solicitudes. Por tanto, se optó por hacer las solicitudes de información cada cierta cantidad de tiempo, con el fin de no saturar la ESP32 y dar a su vez al dispositivo, la capacidad de procesar de mejor manera los datos.
- Manejo de Memoria: Debido a los distintos "hilos" de ejecución, el acceso a lectura y escritura en la memoria causo ciertos problemas. Por tanto, se emplearon Mutex's, encargados de generar una especie de bloqueo en la memoria, mientras que un elemento estaba ejerciendo una operación con dicho espacio. 


[1] Secretaría de Planeación, "ERB Incendios Forestales," Alcaldía de Chía, Cundinamarca, Colombia, 2022. [Online]. Available: https://pot.chia-cundinamarca.gov.co/documentos2022/ERB%20Incendios%20forestales_PUB.pdf. [Accessed: 15-Feb-2025].

[2] Silva, I. M., Silva, A. A., Pereira, R. M., & da Silva, I. J. (2019). Acquisition and calibration interface for gas sensors.
Disponible en: https://www.researchgate.net/publication/330597436_Acquisition_and_Calibration_Interface_for_Gas_Sensors

[3] DS18B20 Datasheet (https://www.analog.com/en/products/ds18b20.html)

[4] Async Rust vs RTOS Showdown (https://tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown)

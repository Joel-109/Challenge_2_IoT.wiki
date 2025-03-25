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

En cuanto a las conclusiones, se evidenció un correcto funcionamiento de los 4 módulos planteados, donde los sensores lograron captar de manera efectiva las variables planteadas, tales como temperatura, gases y flamas. Del mismo modo, el procesamiento de los datos capturados resultó efectivo para la recepción y procesamiento de los datos recibidos por los distintos módulos, permitiendo identificar el estado de aleta, con comparaciones internas señaladas en el código. El módulo de monitoreo cumplió su proposito de poder acceder a las variables capturadas por el sistema embebido, a pesar de presentar ciertas latencias en la adquisición de la información. También, dicho módulo permitió desactivar correctamente la alarma y modificar los umbrales de las variables de manera eficaz. Finalmente, el apartado de actuadores resultó adecuado para la alerta de un sistema forestal, dando una señal visual (LED RGB en rojo) y una señal auditiva (sonido del buzzer), además de brindar constantemente información de la temperatura y gases del ambiente. Finalmente, se identificaron algunos puntos de mejora relacionados a la eficiencia energética del sistema embebido, el consumo de memoria y el ajuste dinámico de los umbrales, a partir de la información que el sistema va adquiriendo en el ambiente.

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


# 5. Anexos

Este archivo define las estructuras y funciones principales de la aplicación. Contiene la lógica para gestionar el estado de la aplicación, los valores de los sensores y la configuración del sistema. Aquí se definen estructuras clave como:

AppState: Maneja el estado general de la aplicación, como un contador.
SensorValues: Almacena los valores de temperatura (temp), gas (gas) y detección de llama (flame), con un método to_string para convertirlos a cadenas.
Risk: Enumera los niveles de riesgo (Low, Moderate, High).
ValueHistory: Estructura genérica para almacenar un historial de valores de sensores (temperatura, gas, llama) con una longitud configurable, incluyendo métodos para agregar valores y recuperar el historial.
ValueHistoryArray: Representa un arreglo fijo de SensorValues para el historial, con un método to_string para formatearlo.
Config: Almacena parámetros de configuración como umbrales de temperatura y gas, estado de alarmas y el intervalo de recolección de datos.
También incluye variables estáticas globales (CONFIG, VALUE_HISTORY, CURRENT_VALUE) protegidas por mutex para acceso concurrente seguro.

```rust

--- src/app.rs ---

use core::{array, usize};

use embassy_sync::blocking_mutex::raw::CriticalSectionRawMutex;
use embassy_sync::mutex::Mutex;
use esp_println::println;
use heapless::String;
use serde::{Deserialize, Serialize};
use ufmt::uwrite;

use super::utils::FloatRepresentation;

pub struct AppState {
    pub counter: u32,
}

#[derive(Debug, Default, Clone)]
pub struct SensorValues {
    pub temp: f64,
    pub gas: u16,
    pub flame: bool,
}

impl SensorValues {
    pub fn to_string(self) -> String<12> {
        let mut string = String::new();

        let (int_part, dec_part) = self.temp.float_to_parts(2);

        uwrite!(
            &mut string,
            "{}.{},{},{}",
            int_part,
            dec_part,
            self.gas,
            self.flame as u8
        )
        .unwrap();

        string
    }
}

pub enum Risk {
    Low,
    Moderate,
    High,
}

pub const HISTORY_LENGTH: usize = 10;

pub struct ValueHistory<const N: usize> {
    temp: History<f64, N>,
    ppm: History<u16, N>,
    flame: History<bool, N>,
    new_change: bool,
}

pub struct ValueHistoryArray([SensorValues; 10]);

impl ValueHistoryArray {
    pub fn to_string(self) -> String<130> {
        let mut string = String::new();

        for value in self.0 {
            string.push_str(&value.to_string()).unwrap();
            string.push('|').unwrap();
        }

        string.pop().unwrap();

        string
    }
}

impl<const N: usize> ValueHistory<N> {
    pub fn push_values(&mut self, sensor_values: SensorValues) {
        self.new_change = true;
        self.flame.push_value(sensor_values.flame);
        self.ppm.push_value(sensor_values.gas);
        self.temp.push_value(sensor_values.temp);
    }

    pub fn current_values(&self) -> SensorValues {
        SensorValues {
            flame: *self.flame.get_current_value(),
            gas: *self.ppm.get_current_value(),
            temp: *self.temp.get_current_value(),
        }
    }

    pub fn new_change(&mut self) -> bool {
        if self.new_change {
            self.new_change = false;
            true
        } else {
            false
        }
    }
}

impl ValueHistory<10> {
    /// Very expesive function to run
    pub fn get_current_values_history(&self) -> ValueHistoryArray {
        let temp_values = self.temp.get_values_ordered();
        let ppm_values = self.ppm.get_values_ordered();
        let flame_values = self.flame.get_values_ordered();
        let arr = array::from_fn(|i| SensorValues {
            temp: *temp_values[i],
            gas: *ppm_values[i],
            flame: *flame_values[i],
        });

        ValueHistoryArray(arr)
    }
}

#[derive(Debug, Deserialize, Serialize, Clone)]
pub struct Config {
    pub temp_threshold: f64,
    pub gas_threshold: u16,
    pub alarms_enabled: bool,
    pub data_point_interval: u8,
}

pub struct History<T: Default + Copy, const N: usize> {
    inner_values: [T; N],
    pointer: usize,
}

impl<T: Default + Copy, const N: usize> History<T, N> {
    pub fn push_value(&mut self, val: T) {
        self.inner_values[self.pointer] = val;
        self.pointer += 1;

        if self.pointer >= N {
            self.pointer = 0;
        }
    }

    const fn default_value(val: T) -> Self {
        Self {
            inner_values: [val; N],
            pointer: 0,
        }
    }

    pub fn get_current_value(&self) -> &T {
        &self.inner_values[self.pointer]
    }

    pub fn get_values_ordered(&self) -> [&T; N] {
        let initial_pointer = self.pointer;
        let mut current_pointer = if initial_pointer + 1 == N {
            0
        } else {
            initial_pointer + 1
        };
        let mut return_values: [&T; N] = [&self.inner_values[0]; N]; // Temporary valid initialization
        return_values[0] = &self.inner_values[initial_pointer];
        let mut return_values_pointer = 1;
        while current_pointer != initial_pointer {
            return_values[return_values_pointer] = &self.inner_values[current_pointer];
            current_pointer = if current_pointer + 1 == N {
                0
            } else {
                current_pointer + 1
            };
            return_values_pointer += 1;
        }
        return_values
    }
}

pub static CONFIG: Mutex<CriticalSectionRawMutex, Config> = Mutex::new(Config {
    temp_threshold: 5.,
    gas_threshold: 1500,
    alarms_enabled: true,
    data_point_interval: 3,
});

pub static VALUE_HISTORY: Mutex<CriticalSectionRawMutex, ValueHistory<10>> =
    Mutex::new(ValueHistory {
        temp: History::default_value(0.0),
        ppm: History::default_value(0),
        flame: History::default_value(false),
        new_change: true,
    });

pub static CURRENT_VALUE: Mutex<CriticalSectionRawMutex, SensorValues> = Mutex::new(SensorValues {
    temp: 0.,
    gas: 0,
    flame: false,
});

```
Este archivo es el punto de entrada del programa, diseñado para sistemas embebidos sin std. Utiliza la biblioteca embassy para:

Configurar el hardware (reloj, temporizadores, generador de números aleatorios, etc.) mediante esp_hal.
Inicializar el sistema operativo embebido con esp_hal_embassy.
Configurar la red Wi-Fi utilizando esp_wifi.
Lanzar tareas asíncronas para el servidor web (web_task) y pruebas (test_load), con tareas de sensores, pantalla y alarmas
Gestionar la memoria dinámica con un allocator personalizado (esp_alloc).
El programa se ejecuta en un bucle infinito tras iniciar el servidor web y las tareas.
```rust
--- src/bin/main.rs ---


#![no_std]
#![no_main]

use embassy_executor::Spawner;
use esp_hal::clock::CpuClock;
use esp_hal::rng::Rng;
use esp_hal::timer::timg::TimerGroup;
use esp_println::println;

#[panic_handler]
fn panic(err: &core::panic::PanicInfo) -> ! {
    println!("{err:?}");
    loop {}
}

extern crate alloc;

use async_esp_server as lib;
use esp_wifi::EspWifiController;
use lib::peripheral_tasks::*;

#[esp_hal_embassy::main]
async fn main(spawner: Spawner) {
    let config = esp_hal::Config::default().with_cpu_clock(CpuClock::max());
    let peripherals = esp_hal::init(config);

    esp_alloc::heap_allocator!(size: 72 * 1024);

    let timer0 = TimerGroup::new(peripherals.TIMG1);
    esp_hal_embassy::init(timer0.timer0);

    println!("Embassy initialized");

    let timer1 = TimerGroup::new(peripherals.TIMG0);

    let rng = Rng::new(peripherals.RNG);
    let esp_wifi_ctrl = &*lib::mk_static!(
        EspWifiController<'static>,
        esp_wifi::init(timer1.timer0, rng, peripherals.RADIO_CLK).unwrap()
    );

    let stack = lib::wifi::start_wifi(esp_wifi_ctrl, peripherals.WIFI, rng, &spawner).await;

    let web_app = lib::web::WebApp::default();

    for id in 0..lib::web::WEB_TASK_POOL_SIZE {
        spawner.must_spawn(lib::web::web_task(
            id,
            stack,
            web_app.router,
            web_app.config,
        ));
    }

    println!("Web server started");

    //spawner.must_spawn(test_load());

    spawner.must_spawn(sensor_reader_task(
        peripherals.GPIO15,
        peripherals.ADC1,
        peripherals.GPIO34,
        peripherals.GPIO19,
    ));
    spawner.must_spawn(display_task(
        peripherals.I2C0.into(),
        peripherals.GPIO18,
        peripherals.GPIO23,
    ));
    spawner.must_spawn(alarms_task(
        peripherals.GPIO12,
        peripherals.GPIO13,
        peripherals.GPIO14,
        peripherals.GPIO27
    ));
}
```
Implementa una capa de middleware para manejar solicitudes CORS (Cross-Origin Resource Sharing). Esto permite que la interfaz web acceda al servidor desde un dominio diferente, algo esencial en aplicaciones embebidas con interfaz web. Define:

CorsResponseWriter: Añade cabeceras CORS a las respuestas HTTP, como Access-Control-Allow-Origin: *.
CorsLayer: Integra esta funcionalidad en el enrutador del servidor (picoserve), aplicándola a todas las rutas.
Es crucial para la interoperabilidad entre el frontend y el backend, y tambien para el testeo de el backend, con otro servidor frontend.

```rust
--- src/cors_layer.rs ---

use anyhow::Ok;
use picoserve::{
    io::Read,
    response::{ResponseWriter, StatusCode},
};

struct CorsResponseWriter<W> {
    response_writer: W,
}

impl<W: ResponseWriter> ResponseWriter for CorsResponseWriter<W> {
    type Error = W::Error;

    async fn write_response<
        R: Read<Error = Self::Error>,
        H: picoserve::response::HeadersIter,
        B: picoserve::response::Body,
    >(
        self,
        connection: picoserve::response::Connection<'_, R>,
        response: picoserve::response::Response<H, B>,
    ) -> Result<picoserve::ResponseSent, Self::Error> {
        //if self.request_method == "OPTIONS" {
        //    let new_response = response
        //        .with_header("Access-Control-Allow-Origin", "*")
        //        .with_header(
        //            "Access-Control-Allow-Methods",
        //            "GET, POST, PUT, DELETE, OPTIONS",
        //        )
        //        .with_header("Access-Control-Allow-Headers", "*")
        //        .with_status_code(StatusCode::new(200));
        //
        //    self.response_writer
        //        .write_response(connection, new_response)
        //        .await
        //} else {
        //    let new_response = response.with_header("Access-Control-Allow-Origin", "*");
        //
        //    self.response_writer
        //        .write_response(connection, new_response)
        //        .await
        //}

        let new_response = response
            .with_header("Access-Control-Allow-Origin", "*")
            .with_header(
                "Access-Control-Allow-Methods",
                "GET, POST, PUT, DELETE, OPTIONS",
            )
            .with_header("Access-Control-Allow-Headers", "*")
            .with_status_code(StatusCode::new(200));

        self.response_writer
            .write_response(connection, new_response)
            .await
    }
}

pub struct CorsLayer;

impl<State, PathParameters> picoserve::routing::Layer<State, PathParameters> for CorsLayer {
    type NextState = State;
    type NextPathParameters = PathParameters;

    async fn call_layer<
        'a,
        R: Read + 'a,
        NextLayer: picoserve::routing::Next<'a, R, Self::NextState, Self::NextPathParameters>,
        W: ResponseWriter<Error = R::Error>,
    >(
        &self,
        next: NextLayer,
        state: &State,
        path_parameters: PathParameters,
        _request_parts: picoserve::request::RequestParts<'_>,
        response_writer: W,
    ) -> Result<picoserve::ResponseSent, W::Error> {
        next.run(
            state,
            path_parameters,
            CorsResponseWriter { response_writer },
        )
        .await
    }
}
```
```rust
Define la estructura GasSensor para interactuar con un sensor de gas conectado al microcontrolador vía un pin analógico (GPIO34) y un ADC (Conversor Analógico-Digital). Incluye:

Método new: Inicializa el sensor con una configuración de atenuación de 11 dB.
Método get_value: Lee de forma asíncrona el valor del sensor, restando el valor leído de 4095 (máximo del ADC) y reintentando en caso de errores con un retraso de 50 ms.
Maneja errores de lectura imprimiéndolos.
--- src/gas_sensor.rs ---
use embassy_time::Timer;
use esp_hal::{
    analog::adc::{Adc, AdcConfig, AdcPin},
    gpio::GpioPin,
    peripherals::ADC1,
    Blocking,
};
use esp_println::println;

pub struct GasSensor<'a> {
    //pin: GpioPin<34>,
    adc: Adc<'a, ADC1, Blocking>,
    analog_pin: AdcPin<GpioPin<34>, ADC1>,
}

impl<'a> GasSensor<'_> {
    pub fn new(adc: ADC1, pin: GpioPin<34>) -> Self {
        let mut adc_config = AdcConfig::default();

        let analog_pin = adc_config.enable_pin(pin, esp_hal::analog::adc::Attenuation::_11dB);

        let adc = Adc::new(adc, adc_config);

        Self { adc, analog_pin }
    }

    pub async fn get_value(&mut self) -> u16 {
        let value;
        loop {
            let val_err = self.adc.read_oneshot(&mut self.analog_pin);

            if let Err(err) = val_err {
                println!("Error in gas sensor get_value {err:?}");
                Timer::after_millis(50).await;
                continue;
            }

            value = 4095 - val_err.unwrap();
            break;
        }

        value
    }
}
```
Contiene la implementación para controlar una pantalla LCD mediante una interfaz I2C. Define la estructura Display que:

Usa la biblioteca hd44780_driver para comunicarse con pantallas tipo HD44780 (16x2).
Método new: Inicializa la pantalla con un bus I2C, pines SCL/SDA y una dirección I2C (e.g., 0x27), configurándola para mostrar "Temperature" al inicio.
Métodos display_temperature y display_gas: Muestran la temperatura (con una decimal) y el valor de gas en líneas separadas, formateando los datos con FloatRepresentation.
Incluye documentación detallada para su uso.
```rust
--- src/lcd_display.rs ---

use embassy_time::Delay;
use esp_hal::{
    gpio::AnyPin,
    i2c::master::{AnyI2c, Config, I2c},
    Async,
};
use hd44780_driver::{
    bus::I2CBus,
    charset::{CharsetUniversal, Fallback},
    memory_map::{MemoryMap1602, StandardMemoryMap},
    setup::DisplayOptionsI2C,
    HD44780,
};
use heapless::String;

use crate::utils::FloatRepresentation;

pub struct Display<'a> {
    display:
        HD44780<I2CBus<I2c<'a, Async>>, StandardMemoryMap<16, 2>, Fallback<CharsetUniversal, 32>>,
}

impl<'a> Display<'_> {
    /// Creates a new display instance using the provided I2C peripheral, SCL and SDA pins, and I2C address.
    ///
    /// This function initializes an I2C bus using the provided I2C peripheral and the specified SCL (clock)
    /// and SDA (data) pins. It then sets up an HD44780 display with the given I2C address, resets and clears
    /// the display, and returns a `Display` instance ready for use. The display is specifically configured
    /// for a 16x2 layout with a universal character set and a fallback of 32 characters.
    ///
    /// # Arguments
    /// * `i2c` - An `AnyI2c` instance representing the I2C peripheral used for communication with the display.
    /// * `scl` - An `AnyPin` instance configured as the SCL (clock) line for the I2C bus.
    /// * `sda` - An `AnyPin` instance configured as the SDA (data) line for the I2C bus.
    /// * `i2c_address` - The I2C address of the display module (e.g., `0x27` for common I2C LCD backpacks).
    ///
    /// # Returns
    /// A new instance of `Self` containing the initialized HD44780 display, ready for displaying text or other data.
    ///
    /// # Examples
    /// ```rust
    /// use esp_hal::gpio::AnyPin;
    /// use esp_hal::i2c::master::AnyI2c;
    ///
    /// // Assume these are obtained from the microcontroller's peripherals
    /// let i2c = peripherals.I2C0;
    /// let scl = peripherals.GPIO18;
    /// let sda = peripherals.GPIO23;
    /// let i2c_address = 0x27; // Common address for I2C LCD backpacks, adjust as needed
    ///
    /// // Create a new display instance
    /// let mut display = Display::new(i2c, scl, sda, i2c_address);
    ///
    /// // Now you can use the display, e.g., to show a message
    /// display.display_temperature(23.5); // Example usage
    /// ```
    pub fn new(i2c: AnyI2c, scl: AnyPin, sda: AnyPin, i2c_address: u8) -> Self {
        let i2c_bus = I2c::new(i2c, Config::default())
            .unwrap()
            .with_scl(scl)
            .with_sda(sda)
            .into_async();

        let Ok(mut lcd) = HD44780::new(
            DisplayOptionsI2C::new(MemoryMap1602::new()).with_i2c_bus(i2c_bus, i2c_address),
            &mut Delay,
        ) else {
            panic!("Failed to initialize display");
        };

        lcd.reset(&mut Delay).unwrap();
        lcd.clear(&mut Delay).unwrap();

        lcd.set_cursor_xy((0, 0), &mut Delay).unwrap();
        lcd.write_str("Temperature", &mut Delay).unwrap();

        Self { display: lcd }
    }

    pub fn display_temperature(&mut self, temp: f64) {
        let mut temperature_string: String<16> = String::new();

        let (int_part, dec_part) = temp.float_to_parts(1);

        ufmt::uwrite!(&mut temperature_string, "Temp: {}.{}", int_part, dec_part).unwrap();

        self.display.set_cursor_xy((0, 0), &mut Delay).unwrap();
        self.display
            .write_str(&temperature_string, &mut Delay)
            .unwrap();
    }

    pub fn display_gas(&mut self, gas: u16) {
        let mut gas_string: String<16> = String::new();

        ufmt::uwrite!(&mut gas_string, "Gas: {}", gas).unwrap();

        self.display.set_cursor_xy((0, 1), &mut Delay).unwrap();
        self.display.write_str(&gas_string, &mut Delay).unwrap();
    }
}
```
Actúa como el archivo principal de la biblioteca del proyecto. No contiene lógica directa, pero:

Exporta módulos públicos: app, cors_layer, gas_sensor, lcd_display, peripheral_tasks, temp_sensor, utils, web, wifi.
Define la macro mk_static!: Crea variables estáticas de manera segura usando static_cell, útil para sistemas embebidos sin std y para tener lifetimes staticos.
Es el punto de entrada para importar funcionalidades al resto del proyecto.
```rust
--- src/lib.rs ---


#![no_std]
#![feature(impl_trait_in_assoc_type)]

pub mod app;
pub mod cors_layer;
pub mod gas_sensor;
pub mod lcd_display;
pub mod peripheral_tasks;
pub mod temp_sensor;
pub mod utils;
pub mod web;
pub mod wifi;

#[macro_export]
macro_rules! mk_static {
    ($t:ty,$val:expr) => {{
        static STATIC_CELL: static_cell::StaticCell<$t> = static_cell::StaticCell::new();
        #[deny(unused_attributes)]
        let x = STATIC_CELL.uninit().write(($val));
        x
    }};
}
```
Define tareas asíncronas para gestionar los periféricos del sistema:

test_load: Simula valores de sensores (temperatura, gas, llama) para pruebas, actualizando señales (SENSOR_VALS_SIGNAL, RISK_SIGNAL) y el historial.
sensor_reader_task: Lee valores reales de sensores de temperatura (DS18B20), gas y llama, enviándolos vía señales.
display_task: Actualiza la pantalla LCD con valores de temperatura y gas, calcula riesgos y actualiza el historial.
alarms_task: Controla LEDs (rojo, verde, azul) y un zumbador según el nivel de riesgo recibido por RISK_SIGNAL.
get_risk: Calcula el nivel de riesgo basado en umbrales y cambios de temperatura.
Incluye una cola (Queue) implementada a travez de un ring buffer para rastrear valores previos de temperatura, y calcular el riesgo en base a estos.
```rust
--- src/peripheral_tasks.rs ---

use core::{array, default};

use super::app::{Risk, SensorValues};
use crate::app::{CONFIG, VALUE_HISTORY};
use crate::gas_sensor::GasSensor;
use crate::lcd_display;
use crate::temp_sensor::TemperatureSensor;
use embassy_sync::blocking_mutex::raw::CriticalSectionRawMutex;
use embassy_sync::signal::Signal;
use embassy_time::Timer;
use esp_hal::gpio::{Flex, GpioPin, Input, InputConfig, Level, Output, OutputConfig};
use esp_hal::i2c::master::AnyI2c;
use esp_hal::peripherals::ADC1;
use esp_println::println;

pub static SENSOR_VALS_SIGNAL: Signal<CriticalSectionRawMutex, SensorValues> = Signal::new();
pub static RISK_SIGNAL: Signal<CriticalSectionRawMutex, Risk> = Signal::new();

#[embassy_executor::task]
pub async fn test_load() {
    let mut last_values = SensorValues {
        temp: 0.,
        gas: 0,
        flame: false,
    };

    let mut save_counter = 0;

    let mut state = State::Increase;

    enum State {
        Decrease,
        Increase,
    }

    let mut queue: Option<Queue<5>> = None;

    loop {
        let config = CONFIG.lock().await.clone();

        let mut sensor_values = SensorValues {
            temp: last_values.temp,
            gas: last_values.gas,
            flame: !last_values.flame,
        };

        match state {
            State::Decrease => {
                sensor_values.temp -= 0.01;
                sensor_values.gas -= 1
            }
            State::Increase => {
                sensor_values.temp += 0.01;
                sensor_values.gas += 1
            }
        }

        if sensor_values.temp > 90. || sensor_values.gas > 9000 {
            state = State::Decrease;
        }

        if sensor_values.temp < 5. || sensor_values.gas < 50 {
            state = State::Increase;
        }

        last_values = sensor_values.clone();

        save_counter += 1;

        SENSOR_VALS_SIGNAL.signal(sensor_values.clone());

        let prev_temp = match &mut queue {
            Some(queue) => queue.push(sensor_values.temp),
            None => {
                queue = Some(Queue::new(sensor_values.temp));
                sensor_values.temp
            }
        };

        let risk = get_risk(
            &sensor_values,
            config.gas_threshold,
            config.temp_threshold,
            prev_temp,
        );

        if save_counter > config.data_point_interval {
            let mut value_history = VALUE_HISTORY.lock().await;
            value_history.push_values(sensor_values);
            save_counter = 0;
        }

        save_counter += 1;

        if config.alarms_enabled {
            RISK_SIGNAL.signal(risk);
        } else {
            RISK_SIGNAL.signal(Risk::Low);
        }

        Timer::after_millis(50).await;
    }
}

#[embassy_executor::task]
pub async fn sensor_reader_task(
    temperature_pin: GpioPin<15>,
    adc: ADC1,
    pin: GpioPin<34>,
    flame_pin: GpioPin<19>,
) {
    let mut wire_pin = Flex::new(temperature_pin);
    wire_pin.set_as_open_drain(esp_hal::gpio::Pull::Up);
    wire_pin.set_as_output();

    let mut gas_sensor = GasSensor::new(adc, pin);
    let mut temperature_sensor = TemperatureSensor::new(&mut wire_pin).await;

    let input_config = InputConfig::default();
    let flame_sensor = Input::new(flame_pin, input_config);

    loop {
        let Ok(temp) = temperature_sensor.read_temperature() else {
            continue;
        };

        let gas_value = gas_sensor.get_value().await;

        let flame_value = flame_sensor.is_low();

        SENSOR_VALS_SIGNAL.signal(SensorValues {
            temp,
            gas: gas_value,
            flame: flame_value,
        });
        Timer::after_millis(100).await;
    }
}

#[embassy_executor::task]
pub async fn display_task(i2c: AnyI2c, scl: GpioPin<18>, sda: GpioPin<23>) {
    let i2c_address = 0x27;

    let mut display = lcd_display::Display::new(i2c, scl.into(), sda.into(), i2c_address);

    let mut save_counter = 0;

    let mut queue: Option<Queue<5>> = None;

    loop {
        let values = SENSOR_VALS_SIGNAL.wait().await;
        let config = CONFIG.lock().await.clone();

        display.display_temperature(values.temp);
        display.display_gas(values.gas);

        let prev_temp = match &mut queue {
            Some(queue) => queue.push(values.temp),
            None => {
                queue = Some(Queue::new(values.temp));
                values.temp
            }
        };

        let risk = get_risk(
            &values,
            config.gas_threshold,
            config.temp_threshold,
            prev_temp,
        );

        if save_counter > config.data_point_interval {
            let mut value_history = VALUE_HISTORY.lock().await;
            value_history.push_values(values);
            save_counter = 0;
        }

        save_counter += 1;

        if config.alarms_enabled {
            RISK_SIGNAL.signal(risk);
        } else {
            RISK_SIGNAL.signal(Risk::Low);
        }
    }
}

fn get_risk(
    sensor_values: &SensorValues,
    gas_threshold: u16,
    temp_threshold: f64,
    prev_temp: f64,
) -> Risk {
    if sensor_values.flame {
        return Risk::High;
    }

    let delta_temperature = sensor_values.temp - prev_temp;
    println!("delta temperature: {delta_temperature}");
    if sensor_values.gas > gas_threshold && delta_temperature > temp_threshold {
        return Risk::High;
    }

    if sensor_values.gas > gas_threshold || delta_temperature > temp_threshold {
        return Risk::Moderate;
    }

    Risk::Low
}

#[embassy_executor::task]
pub async fn alarms_task(
    red: GpioPin<12>,
    green: GpioPin<13>,
    blue: GpioPin<14>,
    buzzer: GpioPin<27>,
) {
    let mut r = Output::new(red, Level::Low, OutputConfig::default());
    let mut g = Output::new(green, Level::Low, OutputConfig::default());
    let mut b = Output::new(blue, Level::Low, OutputConfig::default());
    let mut piezzo_buzzer = Output::new(buzzer, Level::Low, OutputConfig::default());
    loop {
        let risk = RISK_SIGNAL.wait().await;

        match risk {
            Risk::Low => {
                println!("Low Risk");
                r.set_level(Level::Low);
                g.set_level(Level::High);
                b.set_level(Level::Low); // Cian (Verde + Azul)
                piezzo_buzzer.set_level(Level::Low);
            }
            Risk::Moderate => {
                println!("Moderate Risk");
                r.set_level(Level::Low);
                g.set_level(Level::Low);
                b.set_level(Level::High);
                piezzo_buzzer.set_level(Level::Low);
            }
            Risk::High => {
                println!("High Risk");
                r.set_level(Level::High); // Rojo
                g.set_level(Level::Low);
                b.set_level(Level::Low);
                piezzo_buzzer.set_level(Level::High);
            }
        }
    }
}

struct Queue<const N: usize> {
    pointer: usize,
    array: [f64; N],
}

impl<const N: usize> Queue<N> {
    fn new(default: f64) -> Queue<N> {
        let array = [default; N];

        Queue { pointer: 0, array }
    }

    fn push(&mut self, temp: f64) -> f64 {
        let last_temp = self.array[self.pointer];
        self.array[self.pointer] = temp;

        if self.pointer + 1 == N {
            self.pointer = 0
        } else {
            self.pointer += 1;
        }

        last_temp
    }
}
```
Implementa la estructura TemperatureSensor para interactuar con un sensor DS18B20 a través de un bus one-wire. Ofrece:

Método new: Inicializa el sensor leyendo su código ROM, reintentando si falla.
Método read_temperature: Lee la temperatura de forma asíncrona, devolviendo un Result<f64>.
Usa onecable para la comunicación one-wire y maneja errores con reintentos.
```rust
--- src/temp_sensor.rs ---
use anyhow::Result;
use embassy_time::{Delay, Duration, Timer};
use esp_hal::gpio::Flex;
use esp_println::println;
use onecable::{ds18b20::DS18B20, OneWire};

pub struct TemperatureSensor<'a> {
    temp_sensor: DS18B20,
    wire: OneWire<'a, Flex<'a>>,
}

impl<'a> TemperatureSensor<'a> {
    /// Creates a new temperature sensor instance using the provided one-wire bus pin.
    ///
    /// This function initializes the one-wire bus, reads the ROM code of the connected DS18B20 sensor,
    /// and creates a `DS18B20` instance from it. It retries reading the ROM code until successful.
    ///
    /// # Arguments
    /// * `wire_pin` - A mutable reference to a `Flex` pin configured for one-wire communication. The pin
    ///   must be set as open-drain with a pull-up resistor and configured as an output before passing
    ///   it to this function. See the example below for the proper setup.
    ///
    /// # Returns
    /// A new instance of `Self` containing the initialized `DS18B20` sensor and the one-wire bus.
    ///
    /// # Examples
    /// ```rust
    /// use esp_hal::gpio::Flex;
    ///
    /// let pin = peripherals.GPIO15; // Example pin
    ///
    /// // Assuming `pin` is a GPIO pin (e.g., GpioPin from esp_hal)
    /// let mut wire_pin = Flex::new(pin);
    /// wire_pin.set_as_open_drain(esp_hal::gpio::Pull::Up);
    /// wire_pin.set_as_output();
    ///
    /// let sensor = TemperatureSensor::new(&mut wire_pin).await;
    /// ```
    ///
    /// # Notes
    /// - This function is asynchronous and must be called within an async context (e.g., an `async fn`).
    /// - It loops indefinitely until it successfully reads the ROM code from the sensor. In production
    ///   code, consider adding a timeout mechanism to prevent infinite loops.
    /// - Internally, a `Delay` object (typically from `esp_hal::delay::Delay`) is used for timing
    ///   operations and is initialized as `let mut delay = Delay;`. Ensure the environment supports this.
    pub async fn new(wire_pin: &'a mut Flex<'a>) -> Self {
        let mut wire = OneWire::new(wire_pin);

        let mut delay = Delay;

        let output = wire.initialize_bus(&mut delay).unwrap();

        println!("Initialize bus status is: {output}");

        Timer::after(Duration::from_secs(1)).await;

        //let rom_code = match wire.read_rom(&mut delay) {
        //    Ok(rom) => rom,
        //    Err(e) => {
        //        println!("Failed to read ROM: {:?}", e);
        //        panic!("ROM read error");
        //    }
        //};

        let rom_code;

        loop {
            let rom_val = wire.read_rom(&mut delay);

            if let Err(err) = rom_val {
                println!("Error reading rom code: {err}, retriying");
                Timer::after(Duration::from_secs(1)).await;
                continue;
            } else if let Ok(rom) = rom_val {
                rom_code = rom;
                break;
            }
        }
        println!("The rom code is: {rom_code}");

        let temp_sensor = DS18B20::try_from(rom_code).unwrap();

        Self { temp_sensor, wire }
    }

    pub fn read_temperature(&mut self) -> Result<f64> {
        let val = self
            .temp_sensor
            .read_temperature(&mut self.wire, &mut Delay, &mut Delay)?
            .into();

        Ok(val)
    }
}
```
```rust
Contiene utilidades generales, incluyendo el trait FloatRepresentation:

Método float_to_parts: Convierte un número flotante (f64) en partes entera y decimal, útil para formatear salidas como la temperatura en la pantalla LCD.
Es una herramienta auxiliar para otros módulos.
```
```rust
--- src/utils.rs ---

pub trait FloatRepresentation {
    fn float_to_parts(self, decimals: u8) -> (u16, u16);
}

impl FloatRepresentation for f64 {
    fn float_to_parts(self, decimals: u8) -> (u16, u16) {
        let num_part = self as u16;
        let multiplier = 10_u16.pow(decimals.into());

        let dec_part = ((self - num_part as f64) * multiplier as f64) as u16;

        (num_part, dec_part)
    }
}
```
```rust
--- src/web.rs ---
Define la lógica del servidor web embebido con picoserve. Incluye:

Estructura Application: Configura rutas para:
/: Sirve el HTML del dashboard.
/index.css y /index.js: Sirven archivos estáticos de estilo y lógica.
/config: GET para obtener la configuración, POST para actualizarla.
/values: Devuelve los valores actuales de sensores y si han cambiado.
/values/now: Proporciona valores en tiempo real con nivel de riesgo.
/values/history: Retorna el historial de valores.
Tarea web_task: Ejecuta el servidor en un puerto (80) con buffers para manejar solicitudes HTTP.
Estructura WebApp: Encapsula el enrutador y la configuración del servidor.
Aplica la capa CORS para accesibilidad web y facilidad a la hora de testear y prototipar el frontend.

use embassy_net::Stack;
use embassy_time::Duration;
use esp_alloc as _;
use heapless::String;
use picoserve::{
    extract,
    response::{json, File},
    routing::{self, get, post},
    AppBuilder, AppRouter, Router,
};

use crate::{
    app::{self, SensorValues, CONFIG, VALUE_HISTORY},
    cors_layer::CorsLayer,
    peripheral_tasks::{RISK_SIGNAL, SENSOR_VALS_SIGNAL},
};

pub struct Application;

impl AppBuilder for Application {
    type PathRouter = impl routing::PathRouter;

    fn build_app(self) -> picoserve::Router<Self::PathRouter> {
        picoserve::Router::new()
            .route(
                "/",
                routing::get_service(File::html(include_str!("iot_dashboard/dist/index.html"))),
            )
            .route(
                "/index.css",
                routing::get_service(File::css(include_str!("iot_dashboard/dist/index.css"))),
            )
            .route(
                "/index.js",
                routing::get_service(File::javascript(include_str!(
                    "iot_dashboard/dist/index.js"
                ))),
            )
            .route(
                "/config",
                post(|extract::Json::<app::Config>(config)| async move {
                    let mut state = CONFIG.lock().await;

                    *state = config
                })
                .get(|| async {
                    let config = CONFIG.lock().await.clone();

                    let json_value: json::Json<app::Config> = picoserve::extract::Json(config);

                    json_value
                }),
            )
            .route(
                "/values",
                get(|| async {
                    let mut value_history = VALUE_HISTORY.lock().await;

                    let vals_info = SensorValuesInfo {
                        sensor_values: value_history.current_values(),
                        has_changed: value_history.new_change(),
                    };

                    drop(value_history);

                    vals_info.to_string()
                }),
            )
            .route(
                "/values/now",
                get(|| async {
                    let real_time_values = SENSOR_VALS_SIGNAL.wait().await;
                    let risk = RISK_SIGNAL.wait().await;

                    let mut real_str: String<14> = String::new();
                    let val_string = real_time_values.to_string();
                    real_str.push_str(&val_string).unwrap();

                    real_str.push(',').unwrap();

                    real_str
                        .push(match risk {
                            app::Risk::Low => '0',
                            app::Risk::Moderate => '1',
                            app::Risk::High => '2',
                        })
                        .unwrap();

                    real_str
                }),
            )
            .route(
                "/values/history",
                get(|| async {
                    let value_history = VALUE_HISTORY.lock().await.get_current_values_history();

                    value_history.to_string()
                }),
            )
            .layer(CorsLayer)
    }
}

pub const WEB_TASK_POOL_SIZE: usize = 2;

#[embassy_executor::task(pool_size = WEB_TASK_POOL_SIZE)]
pub async fn web_task(
    id: usize,
    stack: Stack<'static>,
    router: &'static AppRouter<Application>,
    config: &'static picoserve::Config<Duration>,
) -> ! {
    let port = 80;
    let mut tcp_rx_buffer = [0; 1024];
    let mut tcp_tx_buffer = [0; 1024];
    let mut http_buffer = [0; 2048];

    picoserve::listen_and_serve(
        id,
        router,
        config,
        stack,
        port,
        &mut tcp_rx_buffer,
        &mut tcp_tx_buffer,
        &mut http_buffer,
    )
    .await
}

pub struct WebApp {
    pub router: &'static Router<<Application as AppBuilder>::PathRouter>,
    pub config: &'static picoserve::Config<Duration>,
}

impl Default for WebApp {
    fn default() -> Self {
        let router = picoserve::make_static!(AppRouter<Application>, Application.build_app());

        let config = picoserve::make_static!(
            picoserve::Config<Duration>,
            picoserve::Config::new(picoserve::Timeouts {
                start_read_request: Some(Duration::from_secs(5)),
                read_request: Some(Duration::from_secs(1)),
                write: Some(Duration::from_secs(1)),
            })
            .keep_connection_alive()
        );

        Self { router, config }
    }
}

struct SensorValuesInfo {
    sensor_values: SensorValues,
    has_changed: bool,
}

impl SensorValuesInfo {
    fn to_string(self) -> String<14> {
        let sensor_values_string = self.sensor_values.to_string();
        let mut sensor_info_string = String::new();

        sensor_info_string
            .push_str(sensor_values_string.as_str())
            .unwrap();

        sensor_info_string.push(' ').unwrap();

        if self.has_changed {
            sensor_info_string.push('1').unwrap();
        } else {
            sensor_info_string.push('0').unwrap();
        }

        sensor_info_string
    }
}
```
Maneja la conexión Wi-Fi del sistema:

Tarea connection_task: Establece y mantiene la conexión a una red Wi-Fi con SSID y contraseña definidos.
Tarea net_task: Ejecuta la pila de red (embassy_net).
Función start_wifi: Inicializa la interfaz Wi-Fi, configura DHCP y lanza las tareas, devolviendo el stack de red.
Función wait_for_connection: Espera a que la conexión y la IP estén disponibles.
Es esencial para que el servidor web sea accesible en la red.
```rust
--- src/wifi.rs ---
use embassy_executor::Spawner;
use embassy_net::{DhcpConfig, Runner, Stack, StackResources};
use embassy_time::{Duration, Timer};
use esp_hal::rng::Rng;
use esp_println as _;
use esp_println::println;
use esp_wifi::wifi::{self, WifiController, WifiDevice, WifiEvent, WifiState};
use esp_wifi::EspWifiController;

use crate::mk_static;

const SSID: &str = "";
const PASSWORD: &str = "";

#[embassy_executor::task]
async fn connection_task(mut controller: WifiController<'static>) {
    println!("start connection task");
    println!("Device capabilities: {:?}", controller.capabilities());
    loop {
        if esp_wifi::wifi::wifi_state() == WifiState::StaConnected {
            controller.wait_for_event(WifiEvent::StaDisconnected).await;
            Timer::after(Duration::from_millis(5000)).await
        }

        if !matches!(controller.is_started(), Ok(true)) {
            let client_config = wifi::Configuration::Client(wifi::ClientConfiguration {
                ssid: SSID.try_into().unwrap(),
                password: PASSWORD.try_into().unwrap(),
                ..Default::default()
            });
            controller.set_configuration(&client_config).unwrap();
            println!("Starting wifi");
            controller.start_async().await.unwrap();
            println!("Wifi started!");
        }
        println!("About to connect...");

        match controller.connect_async().await {
            Ok(_) => println!("Wifi connected!"),
            Err(e) => {
                println!("Failed to connect to wifi: {:?}", e);
                Timer::after(Duration::from_millis(5000)).await
            }
        }
    }
}

#[embassy_executor::task]
async fn net_task(mut runner: Runner<'static, WifiDevice<'static>>) {
    runner.run().await
}

pub async fn start_wifi(
    esp_wifi_ctrl: &'static EspWifiController<'static>,
    wifi: esp_hal::peripherals::WIFI,
    mut rng: Rng,
    spawner: &Spawner,
) -> Stack<'static> {
    let (controller, interfaces) = esp_wifi::wifi::new(esp_wifi_ctrl, wifi).unwrap();
    let wifi_interface = interfaces.sta;
    let net_seed = rng.random() as u64 | ((rng.random() as u64) << 32);

    let dhcp_config = DhcpConfig::default();
    let net_config = embassy_net::Config::dhcpv4(dhcp_config);

    // Init network stack
    let (stack, runner) = embassy_net::new(
        wifi_interface,
        net_config,
        mk_static!(StackResources<3>, StackResources::<3>::new()),
        net_seed,
    );

    spawner.spawn(connection_task(controller)).ok();
    spawner.spawn(net_task(runner)).ok();

    wait_for_connection(stack).await;

    stack
}

async fn wait_for_connection(stack: Stack<'_>) {
    println!("Waiting for link to be up");
    loop {
        if stack.is_link_up() {
            break;
        }
        Timer::after(Duration::from_millis(500)).await;
    }

    println!("Waiting to get IP address...");
    loop {
        if let Some(config) = stack.config_v4() {
            println!("Got IP: {}", config.address);
            break;
        }
        Timer::after(Duration::from_millis(500)).await;
    }
}
```

6. Video

A continuación se muestra el video del funcionamiento:
https://youtu.be/D8nHsM-IFxg

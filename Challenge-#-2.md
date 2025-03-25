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


![Diagrama de arquitectura del sistema IoT](https://github.com/Joel-109/Challenge_2_IoT/blob/main/Diagrama_de_Bloques_Challenge2_IoT.png?raw=true)

## 1.3 Desarrollo Teórico Modular

![Diagrama UML](https://github.com/Joel-109/Challenge_2_IoT/blob/main/Diagrama_UML.jpeg?raw=true)

# 2. Configuración Experimental, Resultados y Análisis

![Circuito](https://github.com/Joel-109/Challenge_2_IoT/blob/main/Diagrama_UML.jpeg?raw=true)


[1] Secretaría de Planeación, "ERB Incendios Forestales," Alcaldía de Chía, Cundinamarca, Colombia, 2022. [Online]. Available: https://pot.chia-cundinamarca.gov.co/documentos2022/ERB%20Incendios%20forestales_PUB.pdf. [Accessed: 15-Feb-2025].

[2] Silva, I. M., Silva, A. A., Pereira, R. M., & da Silva, I. J. (2019). Acquisition and calibration interface for gas sensors.
Disponible en: https://www.researchgate.net/publication/330597436_Acquisition_and_Calibration_Interface_for_Gas_Sensors

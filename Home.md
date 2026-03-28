# IoT Connectivity — PM2.5 Monitoring Network (Sabana Centro)
 
---
 
## 1. Resumen del Componente de Conectividad
 
**Pregunta Guía:** ¿Cómo diseñar el componente de conectividad de un sistema IoT distribuido que permita transmitir en tiempo real las mediciones de calidad del aire (PM2.5, gases contaminantes y variables meteorológicas) desde múltiples nodos de monitoreo en la región Sabana Centro (Cundinamarca) hacia una plataforma central, incorporando el protocolo MQTT dentro de un ecosistema IoT completo para alertar oportunamente a las autoridades locales?
 
### 1.1. Resumen
 
Este apartado presenta el diseño del componente de conectividad que extiende el prototipo desarrollado en el corte 1 hacia una red de sensores inalámbricos (WSN, por sus siglas en inglés). Mientras que el prototipo anterior demostró la viabilidad técnica de medir variables ambientales de forma local mediante un nodo ESP32 con sensores PMS5003, MQ-135 y BME280, el presente diseño aborda la capa de red necesaria para que múltiples nodos distribuidos en puntos críticos de la región Sabana Centro puedan comunicarse, centralizar sus datos y emitir alertas de forma coordinada.
 
El componente de conectividad se fundamenta en el protocolo MQTT, estándar ligero de mensajería orientado a dispositivos IoT con recursos limitados, y se articula dentro de un ecosistema IoT completo que comprende la capa de percepción, la capa de red, una plataforma de gestión de datos y la capa de aplicación hacia los usuarios finales. La validación del diseño se realizó mediante una simulación en Cisco Packet Tracer.
 
### 1.2. Justificación: por qué una red de nodos y no un solo dispositivo
 
El prototipo del corte 1 resolvió de manera efectiva el problema de monitoreo local: un único nodo capaz de medir, procesar y generar alertas físicas in situ. Sin embargo, esta solución presenta una limitación estructural: la calidad del aire es un fenómeno espacialmente heterogéneo. Un contaminante generado en un punto industrial de Chía puede no ser detectado por un nodo ubicado en Cajicá, y viceversa. La región Sabana Centro comprende múltiples municipios con fuentes de contaminación distintas, patrones meteorológicos variables y poblaciones vulnerables dispersas geográficamente.
 
Por esto, escalar el sistema a una red de nodos distribuidos —cada uno replicando la arquitectura del prototipo del corte 1— permite cubrir el territorio de forma representativa, correlacionar mediciones entre puntos para identificar fuentes y trayectorias de contaminación, y garantizar que las alertas emitidas a las autoridades locales estén respaldadas por información de múltiples puntos de monitoreo simultáneos, reduciendo significativamente la tasa de falsas alarmas. Adicionalmente, la interconexión de los nodos habilita funciones que un dispositivo aislado no puede ofrecer: almacenamiento histórico, visualización de tendencias, comparación entre estaciones y notificaciones remotas; todas ellas identificadas como trabajo futuro en el corte 1.
 
### 1.3. Descripción del proceso monitoreado
 
El proceso monitoreado corresponde a la calidad del aire en varios puntos críticos de la región Sabana Centro del departamento de Cundinamarca, con énfasis en el municipio de Chía como nodo de referencia para el diseño de la red. Esta región presenta una combinación de fuentes de contaminación industriales, agrícolas y de tráfico vehicular que, sumadas a las condiciones meteorológicas propias de la sabana bogotana —alta humedad relativa, inversiones térmicas frecuentes y vientos de baja velocidad— favorecen la acumulación de contaminantes en la capa baja de la atmósfera [1].
 
Las variables ambientales medidas por cada nodo de la red son las mismas definidas en el corte 1: concentración de material particulado fino (PM2.5), cuyo valor es corregido mediante la ecuación de compensación higroscópica de Barkjohn et al. [3]; presencia de gases contaminantes mediante el sensor MQ-135; y variables meteorológicas de temperatura, humedad relativa y presión atmosférica mediante el sensor BME280.
 
Los umbrales de alerta del sistema se mantienen alineados con la Resolución 2254 de 2017 del Ministerio de Ambiente y Desarrollo Sostenible [1] y con el Índice Bogotano de Calidad del Aire y Riesgo en Salud (IBOCA), establecido por la Resolución 02840 de 2023 [2]. De acuerdo con el IBOCA, el sistema activa una alerta cuando la concentración de PM2.5 supera los 35,5 µg/m³, valor correspondiente al inicio del nivel Naranja (Alerta Fase 1), primer umbral con efectos documentados en salud para grupos vulnerables. El desempeño del sensor PMS5003 para PM10 no se utiliza como variable de decisión, dado que estudios previos reportan para esta variable un coeficiente de determinación R² = 0,630 respecto a instrumentos de referencia, lo que lo limita a un uso meramente orientativo [4].
 
---

### 1.4. Restricciones de Diseño

Las restricciones de diseño definen los límites técnicos y temporales dentro de los cuales debe desarrollarse el sistema IoT de monitoreo ambiental.

#### Restricciones Técnicas

El sistema debe cumplir las siguientes restricciones técnicas:

* El diseño debe incorporar el **protocolo MQTT** dentro del flujo de datos del sistema IoT.
* El dispositivo IoT debe poder funcionar **como mínimo un año sin necesidad de recargar su batería**.
* Los usuarios finales deben poder **recibir alertas** cuando se detecten niveles de toxicidad peligrosos.
* La tecnología de comunicación debe ser capaz de **enviar al menos 1000 bytes de información** por transmisión.
* La distancia entre cada dispositivo IoT debe estar **entre 200 m y 1 km**.

#### Restricciones Temporales

* El diseño, la simulación y el análisis del sistema deben estar listos **dentro de un plazo de dos semanas**.

---

### 1.5. Criterios de Diseño

Los criterios de diseño definen las prioridades que guían las decisiones de arquitectura y selección de tecnologías.

* El principal criterio de diseño es el **bajo coste del dispositivo IoT** y del ecosistema tecnológico que lo rodea.
* Se debe priorizar la **eficiencia energética** para prolongar al máximo la autonomía del dispositivo.
* El sistema debe ser **escalable**, permitiendo agregar nuevos dispositivos IoT sin modificar la arquitectura principal.
* Se debe priorizar el uso de **tecnologías abiertas y ampliamente soportadas** para facilitar el mantenimiento y la integración del sistema.

---

## 2. Tipo de Red Seleccionada

Para resolver el problema de conectividad de múltiples nodos distribuidos en una zona urbana y periurbana como el municipio de Chía —cuya zona urbana abarca aproximadamente 20 km²— se analizaron diferentes alternativas tanto a nivel de topología de red como de tecnologías de comunicación disponibles para IoT de bajo consumo.

El primer aspecto evaluado fue la topología de la red. Inicialmente se consideró una topología de malla; sin embargo, esta fue descartada debido a que implicaría que los nodos IoT debieran permanecer activos para reenviar los paquetes de otros nodos, lo cual incrementaría significativamente el consumo energético. Dado que los nodos están diseñados para operar con batería y se busca maximizar su autonomía, se concluyó que era necesario minimizar el número de saltos entre cada nodo y el gateway. Por esta razón, se propuso utilizar una topología de estrella, en la cual cada nodo transmite directamente su información al gateway sin depender de otros nodos para la retransmisión de paquetes [6].

Una vez definida la topología base, se procedió a evaluar las tecnologías disponibles que permitieran implementar esta arquitectura considerando alcance, consumo energético, costos y capacidad de transmisión. Dado el tamaño del área de cobertura, se buscaba una solución de tipo WAN, por lo que se analizaron las siguientes alternativas:

* **SigFox** fue descartado debido a sus limitaciones en la tasa de transferencia, el tamaño de los mensajes que pueden transmitirse y las restricciones en el número de transmisiones diarias permitidas.
* **Narrowband IoT (NB-IoT)** no presenta limitaciones relevantes en cuanto a capacidad de transmisión, tiene bajo consumo energético y ofrece buena calidad de conexión. No obstante, el hecho de depender de un proveedor de servicios y pagar una suscripción por cada dispositivo generaba incertidumbre respecto a la rentabilidad del sistema al escalar el número de nodos, por lo que, aunque no se descartó completamente, se continuó evaluando otras alternativas.
* **LoRaWAN** es una tecnología diseñada específicamente para redes IoT de largo alcance y bajo consumo energético. Su alcance en zonas urbanas (entre 2 y 7 km) [5] resulta suficiente para cubrir el área de interés. Desde el punto de vista económico, solo requiere una inversión inicial en los gateways encargados de recibir la información de los nodos y en el servidor de red encargado de gestionar la red LoRaWAN. Al momento de escalar el sistema, la expansión se limita principalmente a la instalación de nuevos gateways en zonas donde sea necesario mejorar la cobertura.

No obstante, LoRaWAN presenta algunas consideraciones importantes: en zonas urbanas el alcance puede verse limitado por interferencias y obstáculos, lo que puede generar pérdida de paquetes, reducción en la tasa de transmisión o inestabilidad en la conexión. Por esta razón, en zonas donde se presenten problemas de cobertura será necesario desplegar más de un gateway para que los nodos tengan múltiples opciones de transmisión y aumentar la confiabilidad del sistema.

Considerando todos estos factores, se optó por utilizar la tecnología **LoRaWAN**. Debido a que los nodos se conectan directamente a los gateways, y los gateways a su vez se conectan al servidor de red encargado de gestionar los paquetes y publicar la información al bróker MQTT, la topología resultante corresponde a una **topología estrella de estrellas** [7].

---

## 3. Incorporación de MQTT

Dentro del desafío propuesto, MQTT permite resolver de forma directa las dos principales restricciones del sistema: el consumo energético de los nodos y la arquitectura distribuida con múltiples dispositivos publicando información simultáneamente.

En primer lugar, los nodos operan con batería y deben minimizar el consumo energético al máximo. MQTT fue diseñado precisamente para dispositivos con recursos limitados, ya que su overhead de protocolo es muy bajo en comparación con alternativas como HTTP [8]. Además, utiliza un modelo de conexión persistente, lo que evita el costo energético asociado a establecer una nueva conexión cada vez que se envía información [9].

En segundo lugar, la arquitectura de la red implica que múltiples nodos publican datos simultáneamente y que estos datos pueden ser consumidos por múltiples aplicaciones o servicios. El modelo **publish/subscribe** de MQTT permite gestionar este escenario de forma natural y desacoplada, ya que los nodos publican información en topics sin necesidad de conocer quién va a consumir esos datos ni mantener conexiones directas con cada destinatario [9]. Esto simplifica la arquitectura del sistema y mejora su escalabilidad.

En este diseño, se plantea que el servidor de red reciba los paquetes provenientes de los nodos LoRaWAN y los publique en el bróker MQTT utilizando una estructura jerárquica de topics como la siguiente:

```
sabana/chia/nodo01/datos
sabana/chia/nodo01/alertas
```

En esta estructura, el topic `datos` agrupa en un único payload en formato JSON las lecturas de PM2.5, gases contaminantes y variables meteorológicas del nodo, mientras que el topic `alertas` publica el estado de alerta cuando se superan los umbrales definidos por la normativa de calidad del aire.

La organización jerárquica de los topics permite que la plataforma IoT pueda suscribirse de forma selectiva, por ejemplo, a `sabana/+/+/datos` para recibir todas las mediciones o a `sabana/+/+/alertas` para recibir únicamente las alertas generadas por cualquier nodo de la red.

---

## 4. Ecosistema IoT Completo 

Para describir el ecosistema IoT y el flujo de datos del sistema, es conveniente analizar el proceso de abajo hacia arriba, comenzando desde el punto físico donde se mide la calidad del aire hasta la visualización de la información por parte del usuario final.

El primer nivel corresponde a los **dispositivos IoT de monitoreo**, los cuales se encargan de medir las variables físicas relacionadas con la calidad del aire, como la concentración de material particulado, la concentración de gases contaminantes, la presión atmosférica, la humedad relativa y la temperatura. Dentro de estos dispositivos también se implementa la lógica de análisis local para la generación de alertas cuando las mediciones superan los umbrales establecidos. Por lo tanto, cada nodo genera dos tipos de información: las mediciones ambientales y el estado de alerta calculado localmente.

La información generada por cada nodo es transmitida mediante la tecnología LoRa utilizando el protocolo LoRaWAN hacia los **gateways**, que actúan como puente entre la red LoRaWAN y la red IP. Cada gateway recibe los paquetes de todos los nodos que se encuentran dentro de su rango de cobertura y retransmite estos paquetes a través de Internet utilizando TCP/IP hacia el **servidor de red LoRaWAN**.

El servidor de red se encarga de recibir los paquetes provenientes de los gateways, gestionar la red LoRaWAN, eliminar paquetes duplicados cuando un mismo mensaje es recibido por múltiples gateways y, finalmente, publicar la información en el **bróker MQTT** en el topic correspondiente. El bróker MQTT se encarga entonces de distribuir los mensajes a todos los clientes que estén suscritos a dichos topics.

En el diseño propuesto, el principal suscriptor de los topics MQTT será el servidor que aloja la **plataforma IoT**, en la cual se podrá visualizar la información histórica, actual y resumida de la calidad del aire en cada uno de los puntos donde se encuentren instalados los dispositivos de medición. Esta plataforma será accesible públicamente a través de Internet mediante el protocolo HTTPS, de modo que pueda ser consultada tanto por las autoridades locales como por la comunidad en general. En este diseño se asume que los gateways estarán ubicados en zonas donde exista conexión a Internet, por ejemplo mediante WiFi.

Dentro de este flujo de datos se identifican varios actores importantes en la capa de conectividad, para los cuales es necesario seleccionar tecnologías específicas que cumplan los roles definidos en la arquitectura del sistema. A continuación, se describen y justifican las tecnologías escogidas para cada uno de estos componentes.

### Dispositivo Gateway: Raspberry Pi 

La Raspberry Pi fue seleccionada como dispositivo gateway por su amplio ecosistema de soporte para despliegues LoRaWAN autoalojados y su compatibilidad nativa con HATs de concentrador LoRa (como el RAK2287 o el RAK5146), lo que permite construir un gateway completo sin recurrir a hardware propietario de mayor costo, alineándose con el criterio principal de diseño de bajo costo. Desde el punto de vista del software, ejecuta Ubuntu Server LTS de forma nativa, garantizando compatibilidad directa con el chirpstack-gateway-bridge, componente encargado de recibir los paquetes del concentrador LoRa y reenviarlos al servidor de red ChirpStack vía MQTT, eliminando la necesidad de middleware adicional. Dado que el gateway opera desde un punto fijo con acceso a la red eléctrica, su consumo (~3–5 W) no representa una restricción, a diferencia de los nodos WSN donde la eficiencia energética es crítica. 

### Servidor de red: ChirpStack 

Se seleccionó ChirpStack principalmente porque, al ser open source y autoalojado, elimina los costos recurrentes de suscripción que afectarían la escalabilidad de la red cuando se desplieguen nuevos nodos [5]. Además, se consideró que su integración nativa con MQTT permitiría que los paquetes LoRaWAN lleguen directamente al broker sin middleware adicional, y su arquitectura modular facilita el mantenimiento independiente de cada componente. La alternativa más cercana era The Things Network (TTN), que aunque es gratuita y más sencilla de configurar al ser cloud, impone un límite de 30 uplinks por minuto por gateway que podría convertirse en un problema al escalar la red. The Things Stack CE también fue considerado, pero ChirpStack ofrece mayor control sobre la infraestructura al ser completamente autoalojable [5]. 

### Broker MQTT: Mosquitto 

Mosquitto es la opción más coherente con el criterio de bajo costo y simplicidad. Su baja huella en memoria le permite ejecutarse en el mismo servidor que aloja ChirpStack y ThingsBoard sin requerir instancias adicionales, y su instalación vía Docker es directa. El volumen de mensajes real del sistema —una red de entre 5 y 20 nodos transmitiendo cada 15 a 60 minutos— está muy por debajo de su capacidad, por lo que no se justifica recurrir a soluciones más complejas. Otra alternativa fue EMQX, que ofrece clustering para millones de conexiones y reglas SQL avanzadas, capacidades que simplemente exceden las necesidades del proyecto e introducen una complejidad de configuración innecesaria. NanoMQ es igualmente ligero, pero su comunidad y documentación son considerablemente más limitadas que las de Mosquitto. 

### Plataforma IoT: Grafana + InfluxDB 

Grafana con InfluxDB es la opción más coherente porque los datos del sistema son por naturaleza series temporales puras, exactamente el caso de uso para el que ambas herramientas fueron diseñadas. Su integración mediante Telegraf —que se suscribe directamente a los topics de Mosquitto y escribe en InfluxDB sin código adicional— mantiene la arquitectura simple. Adicionalmente, dado que la plataforma será consultada tanto por autoridades como por la comunidad, la calidad visual de sus dashboards es un factor relevante; desde la versión 8, su motor de alertas permite definir reglas por umbral y enviar notificaciones vía correo o webhook, cubriendo completamente el requerimiento de alertar cuando se superan los umbrales de PM2.5 o gas [6]. ThingsBoard CE fue la principal alternativa, pero sus capacidades diferenciales —gestión de activos, aprovisionamiento de dispositivos, control OTA— no tienen aplicación en este proyecto. Asumir esa complejidad operativa sin aprovecharla contradice directamente el criterio de bajo costo y simplicidad. 

### Proveedor Cloud: Oracle Cloud 

En cuanto a los posibles proveedores para montar el servidor en la nube, se escogió Oracle, el cual ofrece el free tier más generoso del mercado para cargas de trabajo pequeñas. AWS EC2 y Google Cloud tienen free tiers, pero son instancias muy limitadas (t2.micro / e2-micro con 1 GB RAM) y el almacenamiento y la transferencia de datos empiezan a generar costos rápidamente. 

### Sistema Operativo: Ubuntu Server (LTS) 

Es el estándar para este tipo de despliegue. Toda la documentación oficial de ChirpStack, Mosquitto, InfluxDB y Grafana tiene instrucciones específicas para Ubuntu, los paquetes Docker están optimizados para él, y el soporte LTS garantiza actualizaciones de seguridad hasta 2029 sin necesidad de migrar el servidor. No hay razón técnica para considerar otra alternativa en este contexto.


---

## 5. Diseño Detallado del Componente de Conectividad

En esta sección se presentan los diagramas que describen el funcionamiento detallado del componente de conectividad del sistema IoT de monitoreo de calidad del aire, incluyendo la topología de red, el flujo completo de datos desde una medición hasta la visualización y la arquitectura integrada de hardware y software.

---

### 5.1 Diagrama de la Topología de Red (Topología WSN)

![Capa de Conectividad IoT-Topología de Red drawio](https://github.com/user-attachments/assets/376e0f4f-3886-42ad-8191-bbefee0e5382)

>_**Descripción:**_
>_Este diagrama muestra la topología de la red de sensores inalámbricos (WSN), donde múltiples nodos IoT con sensores ambientales se comunican mediante LoRaWAN hacia un gateway central. El gateway conecta la red de sensores con la infraestructura IP, permitiendo el envío de datos hacia los servicios en la nube para su procesamiento y almacenamiento._

---

### 5.2 Diagrama del Ciclo Completo de una Lectura y Generación de Alerta

![Capa de Conectividad IoT - Ecosistema IoT drawio](https://github.com/user-attachments/assets/fc87f4ab-7944-4f90-87db-6563b0691874)

>_**Descripción:**_
>_Este diagrama representa el flujo completo del sistema, desde la captura de datos por los sensores, el procesamiento en el nodo IoT, la transmisión por LoRaWAN, el procesamiento en la nube, el almacenamiento en la base de datos y la visualización en dashboards. También muestra la generación de alertas cuando los valores medidos superan umbrales definidos._

---

### 5.3 Diagrama de Software y Hardware

![Diagrama de Software y Hardware - Final](https://github.com/user-attachments/assets/b45dc7b7-9534-4a3c-9d9c-9f05cef9a975)

> _**Descripción:**_
> _Este diagrama muestra la arquitectura integrada del sistema, incluyendo los sensores y el microcontrolador ESP32, la comunicación mediante LoRaWAN hacia el gateway Raspberry Pi, el procesamiento de datos mediante ChirpStack y MQTT, el almacenamiento en InfluxDB y la visualización en Grafana accesible mediante HTTPS por los usuarios finales._

---

 
## 6. Estándares de Diseño de Ingeniería Aplicados
 
El diseño del componente de conectividad integra un conjunto de estándares técnicos y normativos que regulan cada capa del ecosistema IoT propuesto. Su aplicación garantiza interoperabilidad entre componentes, comportamiento predecible de la red y cumplimiento de los requisitos ambientales que motivan el sistema.
 
---
 
## 6.1. LoRa Alliance — LoRaWAN Specification 
 
La comunicación entre los nodos de monitoreo y los gateways se rige por la especificación **LoRaWAN v1.1** [10], publicada por la LoRa Alliance, que define la pila de protocolo MAC sobre la capa física LoRa (modulación CSS — *Chirp Spread Spectrum*).
 
Los nodos operan en **Clase A**, la única que maximiza la vida útil de la batería: el dispositivo abre dos ventanas de recepción breves (RX1 y RX2) únicamente tras cada transmisión, permaneciendo en bajo consumo el resto del tiempo. Dado que los nodos no requieren recibir comandos de forma inmediata, esta clase es suficiente y óptima.
 
El mecanismo de **Adaptive Data Rate (ADR)** permite al servidor de red ajustar dinámicamente el Spreading Factor de cada nodo según la calidad del enlace, equilibrando alcance y consumo. Para un payload típico del sistema (≈ 50 bytes) con SF9, el *time on air* es de aproximadamente 329 ms, muy por debajo del límite impuesto por el duty cycle del 1 % en la banda ISM aplicable a Colombia, considerando que el sistema transmite cada 15 a 60 minutos.
 
Finalmente, el estándar especifica autenticación y cifrado **AES-128** mediante activación OTAA, con claves NwkSKey y AppSKey gestionadas por ChirpStack, garantizando que los paquetes transmitidos por radio no puedan ser leídos ni falsificados por terceros.
 
---
 
## 6.2. IEEE 802.3 / IEEE 802.11 — Enlace Gateway–Servidor de Red
 
Una vez que el gateway (Raspberry Pi con HAT concentrador LoRa) recibe los paquetes de los nodos, los reenvía al servidor de red ChirpStack a través de una red IP convencional. Dependiendo del punto de instalación del gateway, este enlace puede realizarse mediante:
 
- **IEEE 802.3-2022** [11]: estándar para redes cableadas de área local, que ofrece mayor estabilidad y menor latencia. Es preferible cuando el gateway está instalado en una ubicación con infraestructura de red cableada disponible (edificios municipales, instituciones educativas).
- **IEEE 802.11-2020** [12]: estándar para redes inalámbricas de área local. En el documento se indica que los gateways se ubicarán en zonas con acceso a Internet vía WiFi, por lo que la variante **IEEE 802.11n (2,4 GHz / 5 GHz)** o superior es la aplicable en la mayoría de despliegues.
 
En cualquier caso, el protocolo de transporte subyacente **TCP** para la comunicación entre este componente y el servidor de red ChirpStack mediante MQTT interno.
 
---
 
## 6.3. TCP/IP — Pila de Protocolos de Internet
 
Toda la comunicación entre el gateway y el servidor en la nube, así como entre el servidor de red y el broker MQTT, y entre el broker y los clientes suscriptores (Telegraf, Grafana), se realiza sobre la pila de protocolos **TCP/IP**. Los estándares relevantes aplicados son:
 
**IPv4 (RFC 791)** [13]. La comunicación entre dispositivos en la red IP se realiza mediante IPv4. El servidor en Oracle Cloud Free Tier dispone de una dirección IP pública estática que es el punto de entrada del sistema desde los gateways.
 
**TCP (RFC 793)** [14]. MQTT opera sobre TCP, aprovechando su mecanismo de control de flujo y retransmisión para garantizar la entrega confiable de los mensajes publicados por el servidor de red al broker, y desde el broker hacia los suscriptores. Esto es crítico para los mensajes de alerta, que no deben perderse en tránsito.
 
**TLS 1.3 (RFC 8446)** [15]. Para asegurar la confidencialidad e integridad de los mensajes MQTT en tránsito, se aplica TLS sobre TCP (puerto 8883 para MQTT seguro). Esto impide la interceptación o modificación de los datos de calidad del aire durante su transmisión por Internet.
 
**DNS (RFC 1035)** [16]. Los gateways y clientes se conectan al servidor de red y al broker mediante nombres de dominio en lugar de direcciones IP directas, lo que facilita el mantenimiento y la reconfiguración del sistema sin modificar el firmware de los nodos.
 
---
 
## 6.4. MQTT v3.1.1 / v5.0 — Estándar OASIS
 
El protocolo de mensajería del sistema es **MQTT**, estandarizado por OASIS. La versión de referencia para el diseño es **MQTT v3.1.1** (OASIS Standard, 2014), ampliamente compatible con ChirpStack, Mosquitto, Telegraf y los clientes de Grafana. Se contemplan, adicionalmente, características de **MQTT v5.0** (OASIS Standard, 2019) que aportan valor al sistema:
 
**Modelo publish/subscribe y desacoplamiento.** Conforme al estándar, los nodos no publican directamente; es el servidor de red ChirpStack quien actúa como cliente MQTT publisher, publicando en los topics definidos. Los suscriptores (Telegraf → InfluxDB, motor de alertas de Grafana) se conectan al broker de forma independiente. Este desacoplamiento cumple con el principio de independencia entre productores y consumidores de datos definido por el estándar OASIS.
 
**Niveles de Calidad de Servicio (QoS).** El estándar define tres niveles:
- **QoS 0 (*at most once*):** se aplica a los mensajes de medición periódica (topic `.../datos`), donde una lectura perdida ocasionalmente es aceptable dado que la siguiente transmisión llegará en el siguiente ciclo.
- **QoS 1 (*at least once*):** se aplica a los mensajes de alerta (topic `.../alertas`), donde la entrega es crítica y se acepta el posible duplicado.
- **QoS 2 (*exactly once*):** no se aplica en este diseño dado que la lógica de negocio tolera duplicados en alertas y el overhead no se justifica.
 
**Retained messages.** Se aplica en el topic `.../datos` de cada nodo, de modo que un nuevo suscriptor reciba inmediatamente el último estado conocido del nodo al suscribirse, sin esperar a la próxima transmisión.
 
**Will message (LWT).** El servidor de red ChirpStack configura un LWT en el topic `.../status` de cada gateway, permitiendo que el sistema detecte la caída de un gateway sin necesidad de un mecanismo de heartbeat adicional.
 
**Estructura jerárquica de topics.** La especificación MQTT establece el uso de `/` como separador de niveles y define los wildcards `+` y `#`. El sistema implementa la jerarquía `sabana/{municipio}/{nodo_id}/{tipo}`, que permite suscripciones selectivas conformes al estándar:
- `sabana/#` → todos los mensajes de la red.
- `sabana/chia/+/datos` → todas las mediciones del municipio de Chía.
- `sabana/+/+/alertas` → todas las alertas de cualquier nodo en cualquier municipio.
 
**Autenticación y autorización.** Mosquitto implementa autenticación por usuario/contraseña conforme al estándar MQTT v3.1.1, con plugins ACL para restringir permisos por topic: únicamente ChirpStack tiene permisos de publicación; Telegraf y Grafana tienen permisos de suscripción exclusivamente.
 
---
 
## 6.5. Normativa Ambiental — Resolución 2254 de 2017 e IBOCA (Resolución 02840 de 2023)
 
Los estándares ambientales colombianos condicionan directamente el comportamiento del componente de alertas:
 
**Resolución 2254 de 2017** del Ministerio de Ambiente y Desarrollo Sostenible establece los niveles máximos permisibles de contaminantes en el aire ambiente para Colombia [1], incluyendo PM2.5 como contaminante prioritario. Sus valores son referencia para la configuración de umbrales en el motor de alertas de Grafana.
 
**Resolución 02840 de 2023 — IBOCA** adopta una escala de índices de calidad del aire con categorías de riesgo en salud [2]. El sistema activa la publicación de un mensaje en el topic `.../alertas` cuando la concentración corregida de PM2.5 supera los **35,5 µg/m³**, umbral correspondiente al inicio del nivel Naranja (Alerta Fase 1). Esta integración norma-protocolo se implementa en dos niveles:
 
- **Nivel local (nodo ESP32):** el firmware evalúa el umbral sobre la medición corregida con la ecuación de Barkjohn et al. y publica el campo `"alerta": true` en el payload JSON.
- **Nivel plataforma (Grafana):** el motor de alertas define reglas sobre los datos en InfluxDB para generar notificaciones hacia las autoridades locales cuando el promedio móvil de 24 horas supera los umbrales establecidos por la normativa.
 
La doble evaluación —local y en plataforma— garantiza que ante una interrupción temporal de la conectividad, el nodo active alertas físicas locales (LED, buzzer), mientras la plataforma gestiona las notificaciones institucionales con base en promedios temporales conformes a la metodología normativa.
 
 
---
 
## 7. Validación en Cisco Packet Tracer 
 
## 7.1. Descripción del Escenario Simulado
 
La validación del componente de conectividad se realizó mediante una simulación en Cisco Packet Tracer, organizando la topología en tres zonas funcionales interconectadas a través de un switch central que representa el nodo de tránsito de Internet.
 
### Zona 1 — Sabana Centro / Dispositivos IoT
 
Esta zona representa la red de campo donde se ubican los nodos de monitoreo. Se configuraron tres microcontroladores ESP32 como dispositivos IoT, denominados **MCU_Chia**, **MCU_Cajica** y **MCU_Zipaquira**, cada uno representando el nodo de monitoreo de calidad del aire de su respectivo municipio. Si bien en el despliegue real se contemplan múltiples nodos por municipio, un MCU por ciudad es suficiente para validar el flujo de datos en simulación.
 
Como gateway de la zona se configuró un dispositivo HomeGateway denominado **GW_LoRa**, que en el sistema real correspondería a una Raspberry Pi con HAT concentrador LoRa. Al igual que con los MCU, aunque en el despliegue real se contemplan múltiples gateways para garantizar cobertura en toda la región Sabana Centro, en la simulación se utiliza uno único con fines de validación del flujo. GW_LoRa se conecta al switch central, el cual representa el nodo de Internet.
 
### Zona 2 — Cloud / Zona Servidor
 
Esta zona representa la infraestructura de servidor en la nube, que en el diseño real aloja ChirpStack, Mosquitto, InfluxDB y Grafana sobre Ubuntu Server en Oracle Cloud. Para la simulación se configuró un router denominado **Router_Core** conectado al switch central, y un servidor denominado **Broker_MQTT** conectado a Router_Core. Este servidor actúa como broker Mosquitto, punto central de distribución de mensajes MQTT del sistema.
 
### Zona 3 — Zona Usuarios / Autoridades
 
Esta zona representa el extremo de consumo de la información, donde las autoridades locales y la comunidad pueden consultar el estado de calidad del aire. Se configuró un router denominado **Router1** conectado al switch central, y un equipo PC denominado **PC_Monitor** conectado a Router1. Este equipo ejecuta un cliente MQTT que se suscribe a los topics publicados por los MCU, simulando la visualización de datos que en el sistema real realizaría Grafana.

__Imagen de simulación:__
<img width="1061" height="670" alt="image" src="https://github.com/user-attachments/assets/c405f05f-c455-4d3b-ac16-ddc66e76168e" />

 >_**Descripción:**_
>_en la imagen muestra la vista "logical" de packet tracer de las simulación, donde cada zona esta encerada en un rectángulo marcado con su respectivo nombre. Se ve marcado cada uno de los dispositivos y sus diferentes conexiones que utilizar entre sí los dispositivos. _

---
 
## 7.2. Pasos de Implementación
 
El proceso de configuración de la simulación siguió el siguiente orden:
 
1. Se construyó la topología física en Packet Tracer, ubicando los dispositivos en sus zonas correspondientes e interconectándolos mediante el switch central.
2. Se configuró el direccionamiento IP de todos los dispositivos para garantizar conectividad extremo a extremo entre las tres zonas.
3. Se activó el servicio de broker MQTT en el servidor **Broker_MQTT**.
4. Se programaron los tres MCU con el código IoT, configurando en cada uno la dirección IP del broker, el topic de publicación correspondiente a su municipio y la cadena de datos de calidad del aire simulada.
5. Se configuró el cliente MQTT en **PC_Monitor**, suscribiéndolo a los topics publicados por los nodos.
6. Se activaron los MCU y se verificó la recepción de mensajes en el cliente MQTT de PC_Monitor.
 
---
 
## 7.3. Pruebas de Conectividad y Resultados
 
Se realizaron las siguientes pruebas para validar el flujo de datos completo desde los nodos hasta el usuario final:
 
**Prueba de conectividad IP:** se verificó conectividad extremo a extremo entre los MCU, el Broker_MQTT y el PC_Monitor, confirmando que el switch central enruta correctamente el tráfico entre las tres zonas.
 
**Prueba de publicación MQTT:** una vez activado el broker y los MCU, cada microcontrolador publicó en su topic respectivo. Se verificó que los mensajes llegaron al broker sin pérdida.
 
**Prueba de suscripción y visualización:** el cliente MQTT de PC_Monitor, suscrito a los topics de los tres nodos, recibió correctamente los mensajes publicados por MCU_Chia, MCU_Cajica y MCU_Zipaquira, mostrando los datos de calidad del aire en tiempo real.
 
En todos los casos el flujo de datos se completó satisfactoriamente desde los dispositivos IoT hasta el cliente de visualización, validando la arquitectura publish/subscribe definida en el diseño.
 
---
 
## 7.4. Limitaciones de la Simulación
 
La validación en Packet Tracer permitió confirmar el flujo lógico de datos, pero presenta limitaciones inherentes a la herramienta que deben considerarse al interpretar los resultados:
 
- **Abstracción de LoRaWAN:** Packet Tracer no soporta el protocolo LoRaWAN de forma nativa. La comunicación entre los MCU y el GW_LoRa se simuló mediante conectividad IP convencional, sin modelar las restricciones reales de la capa física LoRa (duty cycle, SF, time on air, pérdidas de propagación).
- **Gateway simplificado:** el HomeGateway utilizado como GW_LoRa no replica el comportamiento del chirpstack-gateway-bridge ni del servidor de red ChirpStack. En la simulación, los MCU publican directamente en el broker sin pasar por la lógica de gestión LoRaWAN.
- **Broker único:** la simulación valida el flujo con un único broker y un único gateway, mientras que el diseño real contempla redundancia en ambos componentes.
- **Datos simulados:** los payloads publicados por los MCU son cadenas de datos estáticas configuradas en el código de simulación, sin replicar el cálculo de corrección higroscópica de Barkjohn et al. ni la lógica de umbrales IBOCA.
 
A pesar de estas limitaciones, la simulación cumple su objetivo principal: demostrar que el flujo de datos desde los nodos IoT hasta el usuario final es técnicamente viable con la arquitectura y los protocolos seleccionados.
 
---
 
## 8. Análisis de Resultados
 
## 8.1. Cumplimiento de Requisitos
 
El objetivo principal de la validación en Cisco Packet Tracer era demostrar que el flujo de datos se realiza efectivamente desde los nodos IoT hasta el usuario final. Este requisito se cumplió satisfactoriamente: los tres MCU (MCU_Chia, MCU_Cajica y MCU_Zipaquira) publicaron sus mensajes en el broker Broker_MQTT, y el cliente MQTT de PC_Monitor recibió correctamente los datos de los tres nodos de forma simultánea, confirmando el funcionamiento del modelo publish/subscribe sobre la arquitectura de red diseñada.
 
A continuación se evalúa el cumplimiento de los requisitos específicos del sistema:
 
**Distancia y cobertura.** En la simulación, la cobertura geográfica no es una restricción modelable dado que Packet Tracer abstrae la comunicación LoRaWAN mediante conectividad IP. No obstante, el diseño sustenta técnicamente este requisito: LoRaWAN en zona urbana alcanza entre 2 y 7 km por gateway, lo cual es suficiente para cubrir el área urbana de cada municipio de Sabana Centro. La topología estrella adoptada garantiza que cada nodo transmite directamente al gateway sin depender de otros nodos, minimizando puntos de fallo.
 
**Payload.** El payload definido para el sistema (≈ 50 bytes en formato JSON con las lecturas de PM2.5, gases y variables meteorológicas) se encuentra dentro del límite de 115 bytes establecido por LoRaWAN para SF9, y fue transmitido correctamente en la simulación sin fragmentación ni pérdida.
 
**Consumo energético.** Este parámetro no es directamente evaluable en Packet Tracer. Sin embargo, el diseño lo aborda mediante la selección de Clase A en LoRaWAN, la frecuencia de transmisión de 15 a 60 minutos y el uso de MQTT con conexión persistente, que evita el costo de establecer una nueva conexión en cada ciclo de medición.
 
**Alertas.** La lógica de alertas fue validada a nivel de flujo: los MCU publican en el topic `.../alertas` cuando se supera el umbral de 35,5 µg/m³ de PM2.5, y PC_Monitor recibe estos mensajes correctamente. La validación de los umbrales normativos (Resolución 2254/2017 e IBOCA) se realizó a nivel de diseño, dado que los payloads en la simulación contienen datos estáticos y no ejecutan la corrección higroscópica de Barkjohn et al.
 
---
 
## 8.2. Comparación: Diseño Esperado vs. Comportamiento en Simulación
 
| Aspecto | Diseño esperado | Comportamiento en simulación |
|---|---|---|
| Protocolo de campo | LoRaWAN sobre modulación CSS | Conectividad IP (abstracción por limitación del simulador) |
| Gateway | Raspberry Pi + HAT LoRa + ChirpStack | HomeGateway (GW_LoRa) con conectividad IP directa |
| Servidor de red | ChirpStack (gestión LoRaWAN, deduplicación, OTAA) | No simulado; los MCU publican directamente en el broker |
| Broker MQTT | Mosquitto sobre Ubuntu Server en Oracle Cloud | Servidor genérico Packet Tracer (Broker_MQTT) |
| Plataforma IoT | InfluxDB + Grafana (dashboards, alertas, histórico) | Cliente MQTT en PC_Monitor (visualización básica de topics) |
| Topics MQTT | Jerarquía `sabana/{municipio}/{nodo_id}/{tipo}` | Topics configurados por nodo en el código de simulación |
| QoS | QoS 0 para datos, QoS 1 para alertas | QoS básico soportado por Packet Tracer |
| Seguridad | TLS 1.3 (puerto 8883), autenticación ACL | No modelada en la simulación |
 
A pesar de las abstracciones necesarias, el comportamiento en simulación es consistente con el diseño esperado en lo que respecta al flujo lógico de datos: los nodos publican, el broker distribuye y el cliente recibe, que es precisamente el comportamiento que la validación buscaba confirmar.
 
---
 
## 8.3. Limitaciones Identificadas y Trabajo Futuro
 
Las principales limitaciones identificadas en esta etapa del proyecto son:
 
**Ausencia de validación física de LoRaWAN.** La simulación no permite evaluar el comportamiento real de la capa física LoRa: atenuación por obstáculos urbanos, interferencias, pérdida de paquetes y efecto del Spreading Factor sobre el alcance y el consumo. Como trabajo futuro, se propone implementar un prototipo de red con al menos dos nodos ESP32 con módulos LoRa y una Raspberry Pi como gateway para validar estos parámetros en campo.
 
**Cobertura de un único gateway.** En la simulación se utilizó un solo GW_LoRa. El despliegue real requiere múltiples gateways para garantizar cobertura en toda la región Sabana Centro. La planificación de su ubicación debe realizarse mediante herramientas de simulación de cobertura RF como TTN Mapper o Radio Mobile.
 
**Plataforma IoT no validada.** Los componentes InfluxDB, Grafana y el motor de alertas no fueron incluidos en la simulación. Como trabajo futuro se propone desplegar el stack completo en una instancia Oracle Cloud Free Tier y conectarlo al broker Mosquitto para validar la cadena completa de almacenamiento, visualización y notificación.
 
**Seguridad no modelada.** La simulación no incorpora TLS ni autenticación MQTT. En el despliegue real, la configuración de certificados y listas de control de acceso en Mosquitto es un requisito previo a cualquier puesta en producción del sistema.
 
**Escalabilidad pendiente de prueba.** El diseño contempla entre 5 y 20 nodos distribuidos en múltiples municipios. La simulación valida el flujo con 3 nodos; la respuesta del sistema ante un mayor número de publicaciones simultáneas, posibles colisiones en el canal LoRa y la carga sobre el broker deben evaluarse en etapas posteriores.

---
 
## 9. Contribuciones del Equipo
 
| Integrante | Rol | Actividades |
|---|---|---|
| Brayan Presiga Sepúlveda | Investigación y documentación | Desarrollo e investigación de la wiki en sus principales apartados; investigación del ecosistema IoT y arquitectura WSN; selección y justificación del software de plataforma IoT; investigación y comparación de protocolos de red y criterios de selección tecnológica. |
| Julián Santiago Aguirre Lara | Simulación y producción audiovisual | Diseño e implementación de la simulación en Cisco Packet Tracer; investigación de las limitaciones del simulador y definición de las representaciones abstractas adoptadas; edición y producción del video de presentación; contribución a la documentación de la wiki. |
 
 
---
 
## 10. Referencias
 
[1] Ministerio de Ambiente y Desarrollo Sostenible, "Resolución 2254 de 2017: Por la cual se adopta la norma de calidad del aire ambiente y se dictan otras disposiciones," Bogotá, Colombia, 2017. [En línea]. Disponible en: https://www.alcaldiabogota.gov.co/sisjur/normas/Norma1.jsp?i=82634
 
[2] Secretaría Distrital de Ambiente y Secretaría Distrital de Salud, "Resolución 02840 de 2023: Por la cual se establece el Índice Bogotano de Calidad del Aire y Riesgo en Salud — IBOCA," Bogotá, Colombia, 2023. [En línea]. Disponible en: http://rmcab.ambientebogota.gov.co/Pagesfiles/Resoluci%c3%b3n%202840%20de%202023%20IBOCA.pdf
 
[3] K. K. Barkjohn, B. Gantt y A. L. Clements, "Developing and applying an improved PM2.5 correction equation for PurpleAir sensors: out of the box and in the field," *Atmospheric Measurement Techniques*, vol. 14, n.° 8, pp. 4617–4637, 2021. doi: 10.5194/amt-14-4617-2021
 
[4] K. Kaur y F. J. Kelly, "Performance evaluation of the PMS5003 sensor for PM2.5 and PM10 in a roadside environment," *Atmospheric Environment*, vol. 295, p. 119527, 2023. doi: 10.1016/j.atmosenv.2022.119527
 
[5] I.-M. Dobra, V.-A. Dobra, A.-A. Dobra, G. Harja, S. Folea, y V.-D. Gavra, "Long-range network of air quality index sensors in an urban area," *Sensors (Basel)*, vol. 23, núm. 21, p. 9001, 2023.
 
[6] C. A. Sarmiento Sánchez, "Diseño de un nodo sensor Edge IoT para el monitoreo de contaminantes atmosféricos," *Revista de Investigación en Tecnologías de la Información*, vol. 13, núm. 30, pp. 25–40, 2025.
 
[7] iot-en, "What is A WSN wireless Sensor Network? - IOTROUTER", IOTRouter Technology CO., LTD, 25-abr-2025. [En línea]. Disponible en: https://en.iotrouter.com/es/what-is-awsn-wireless-sensor-network/. [Consultado: 26-mar-2026].
 
[8] "IBM Maximo Monitor," Ibm.com, 27-feb-2026. [En línea]. Disponible en: https://www.ibm.com/docs/es/masv-and-l/maximo-monitor/cd?topic=referencecommunicating-applications-mqtt. [Consultado: 26-mar-2026].
 
[9] F. T. Escalona, "Servidor MQTT ¿Cómo funciona en entornos IoT e industriales?", Overtel.com, 12-feb-2026.

[10] LoRa Alliance, "LoRaWAN Specification v1.1," LoRa Alliance, Inc., Oct. 2017.
    [En línea]. Disponible en: https://lora-alliance.org/resource_hub/lorawanr-specification-v11/
 
[11] IEEE, "IEEE Standard for Ethernet," IEEE Std 802.3-2022, IEEE, New York, NY, USA, 2022.
    doi: 10.1109/IEEESTD.2022.9844436
 
[12] IEEE, "IEEE Standard for Information Technology — Telecommunications and Information
    Exchange Between Systems — Local and Metropolitan Area Networks — Specific Requirements
    Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY)
    Specifications," IEEE Std 802.11-2020, IEEE, New York, NY, USA, 2021.
    doi: 10.1109/IEEESTD.2021.9363693
 
[13] J. Postel, "Internet Protocol," RFC 791, IETF, Sep. 1981.
    [En línea]. Disponible en: https://www.rfc-editor.org/rfc/rfc791
 
[14] J. Postel, "Transmission Control Protocol," RFC 793, IETF, Sep. 1981.
    [En línea]. Disponible en: https://www.rfc-editor.org/rfc/rfc793
 
[15] E. Rescorla, "The Transport Layer Security (TLS) Protocol Version 1.3," RFC 8446,
    IETF, Aug. 2018. doi: 10.17487/RFC8446
    [En línea]. Disponible en: https://www.rfc-editor.org/rfc/rfc8446
 
[16] P. Mockapetris, "Domain names — implementation and specification," RFC 1035,
    IETF, Nov. 1987.
    [En línea]. Disponible en: https://www.rfc-editor.org/rfc/rfc1035

---
## 11. Apartado AI
 
En esta sección están los enlaces a las conversaciones de NotebookLM, Perplexity y ChatGPT que usamos para el desarrollo del proyecto, con sus explicaciones de cómo validamos la información:
 
1. __https://notebooklm.google.com/notebook/ee3b1f09-acb1-4286-ad10-f13fafb31a46__
   * Investigación general teniendo en cuenta los archivos de referencias y actividades propuestas.
 
2. __https://www.perplexity.ai/search/que-distancia-deberia-haber-en-l9Rgf0f_RdKHwJCBcvV6wQ?login-new=false&login-source=requestAccessLoginGate#2__
   * investigación sobre las tecnologías de conectividad, tipologías y protocolos.
 
3. __https://chatgpt.com/share/69c72dd9-d170-83e9-bfe8-0248b9d55e6c__
   * investigación inicial sobre entendimiento de requerimientos e investigación sobre protocolos Iot de comunicación.
 
4. __https://chatgpt.com/share/69c72dea-9f48-83e9-9a89-790973fb304d__
   * Corrección de errores en el proceso de configuración de la simulación en packet tracer.
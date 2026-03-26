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
 
> [Descripción breve de qué hace la capa de red, por qué se necesita y cómo extiende el prototipo del corte 1 hacia un sistema distribuido (WSN). Justificación de por qué se necesita una red de nodos y no un solo dispositivo. Descripción del proceso monitoreado (calidad del aire, PM2.5, Sabana Centro / Chía)]
 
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

## 4. Ecosistema IoT Completo (lo que se va a usar)

Para describir el ecosistema IoT y el flujo de datos del sistema, es conveniente analizar el proceso de abajo hacia arriba, comenzando desde el punto físico donde se mide la calidad del aire hasta la visualización de la información por parte del usuario final.

El primer nivel corresponde a los **dispositivos IoT de monitoreo**, los cuales se encargan de medir las variables físicas relacionadas con la calidad del aire, como la concentración de material particulado, la concentración de gases contaminantes, la presión atmosférica, la humedad relativa y la temperatura. Dentro de estos dispositivos también se implementa la lógica de análisis local para la generación de alertas cuando las mediciones superan los umbrales establecidos. Por lo tanto, cada nodo genera dos tipos de información: las mediciones ambientales y el estado de alerta calculado localmente.

La información generada por cada nodo es transmitida mediante la tecnología LoRa utilizando el protocolo LoRaWAN hacia los **gateways**, que actúan como puente entre la red LoRaWAN y la red IP. Cada gateway recibe los paquetes de todos los nodos que se encuentran dentro de su rango de cobertura y retransmite estos paquetes a través de Internet utilizando TCP/IP hacia el **servidor de red LoRaWAN**.

El servidor de red se encarga de recibir los paquetes provenientes de los gateways, gestionar la red LoRaWAN, eliminar paquetes duplicados cuando un mismo mensaje es recibido por múltiples gateways y, finalmente, publicar la información en el **bróker MQTT** en el topic correspondiente. El bróker MQTT se encarga entonces de distribuir los mensajes a todos los clientes que estén suscritos a dichos topics.

En el diseño propuesto, el principal suscriptor de los topics MQTT será el servidor que aloja la **plataforma IoT**, en la cual se podrá visualizar la información histórica, actual y resumida de la calidad del aire en cada uno de los puntos donde se encuentren instalados los dispositivos de medición. Esta plataforma será accesible públicamente a través de Internet mediante el protocolo HTTPS, de modo que pueda ser consultada tanto por las autoridades locales como por la comunidad en general. En este diseño se asume que los gateways estarán ubicados en zonas donde exista conexión a Internet, por ejemplo mediante WiFi.

Dentro de este flujo de datos se identifican varios actores importantes en la capa de conectividad, para los cuales es necesario seleccionar tecnologías específicas que cumplan los roles definidos en la arquitectura del sistema. A continuación, se describen y justifican las tecnologías escogidas para cada uno de estos componentes.

### Dispositivo Gateway: Raspberry Pi 

La Raspberry Pi fue seleccionada como dispositivo gateway por su amplio ecosistema de soporte para despliegues LoRaWAN autoalojados y su compatibilidad nativa con HATs de concentrador LoRa (como el RAK2287 o el RAK5146), lo que permite construir un gateway completo sin recurrir a hardware propietario de mayor costo, alineándose con el criterio principal de diseño de bajo costo. Desde el punto de vista del software, ejecuta Ubuntu Server LTS de forma nativa, garantizando compatibilidad directa con el chirpstack-gateway-bridge, componente encargado de recibir los paquetes UDP del concentrador LoRa y reenviarlos al servidor de red ChirpStack vía MQTT, eliminando la necesidad de middleware adicional. Dado que el gateway opera desde un punto fijo con acceso a la red eléctrica, su consumo (~3–5 W) no representa una restricción, a diferencia de los nodos WSN donde la eficiencia energética es crítica. 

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
 
- Diagrama de bloques de la arquitectura de red (topología WSN)
- Diagrama UML de comunicación / secuencia (ciclo completo de una lectura + alerta)
- Especificación del payload MQTT (estructura JSON, tamaño en bytes)
- Restricciones técnicas aplicadas y cómo se cumple cada una
 
---
 
## 6. Estándares de Diseño de Ingeniería Aplicados
 
- IEEE 802.15.4 / LoRa Alliance (según tecnología elegida)
- TCP/IP entre los dispositivos Gateway y el Hub
- MQTT v3.1.1 / v5.0 (OASIS Standard)
- Normativa de calidad del aire (Resolución 2254/2017, IBOCA 2840/2023) — integración con los umbrales del corte 1
 
---
 
## 7. Validación en Cisco Packet Tracer (validación en simulación)
 
- Descripción del escenario simulado (dispositivos configurados)
- Pasos de implementación seguidos
- Pruebas de conectividad realizadas y resultados
- Capturas de pantalla del proceso
- Problemas encontrados y cómo se resolvieron
 
---
 
## 8. Análisis de Resultados
 
- ¿Se cumplieron los requisitos mínimos? (distancia, payload, consumo, alertas)
- Hay que tener en cuenta que la validación en Cisco Packet Tracer es sobre que el flujo de datos se realice efectivamente desde los nodos o dispositivos IoT hasta el usuario final.
- Comparación diseño esperado vs. comportamiento en simulación
- Limitaciones identificadas y trabajo futuro
 
---
 
## 9. Contribuciones del Equipo
 
| Integrante | Rol | Actividades |
|---|---|---|
| | | |
 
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

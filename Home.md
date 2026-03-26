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
 
## 2. Tipo de Red Seleccionada (protocolo capa 2)
 
Para la conectividad y comunicación de datos se plantearon diferentes aproximaciones para resolver el problema de conectividad de tener múltiples nodos distribuidos dentro de zona urbana y periurbana de un municipio como Chía, donde ya solamente la zona urbana abarca aproximadamente los 20 km².
 
Dentro de estas aproximaciones primero se planteó qué topología se podría utilizar, donde se descartó una de malla ya que se analizó que los dispositivos IoT tuvieran que estar activos para reenviar los paquetes de otro podría representar un problema para la eficiencia energética que se estaba buscando, de lo cual se concluyó que se necesitaba el menor número de saltos entre un nodo y el gateway, por esto se propuso utilizar una topología de estrella que permitiera al nodo directamente retransmitir la información al gateway [6]. Pero para terminar de determinar si esta era la topología correcta se tenían que evaluar qué tecnologías y protocolos había disponibles y que se ajustaran a las condiciones propuestas que permitiera llevar a cabo este diseño.
 
Por las dimensiones de la zona urbana del municipio se buscaba la posibilidad de construir una red WAN, y aquí nuevamente surgieron varias alternativas:
 
- **SigFox** fue descartado debido a sus limitaciones respecto a la transferencia, el tamaño de los datos que podía transmitir y sus restricciones al número de transmisiones diarias.
- **Narrowband IoT (NB-IoT)** no tiene limitaciones de transmisión pertinentes para la solución buscada, tiene un bajo consumo energético y en términos de calidad de la conexión también parecía no haber problema; sin embargo, el tema de tener que pagar una suscripción al proveedor de este servicio provocaba dudas sobre si podría llegar a ser una limitante en cuanto a la rentabilidad de tener una gran cantidad de dispositivos conectados o escalar este número en el futuro. Se siguieron buscando alternativas sin llegar a descartar totalmente esta opción.
- **LoRaWAN** es una tecnología de bajo consumo energético y su alcance en la zona urbana (2 a 7 km) [5] es más que suficiente para lo que se buscaba. En el ámbito económico, solo necesitaría realizar una inversión inicial en los dispositivos gateways que se encarguen de retransmitir la información de los nodos y un servidor de red central que realice la gestión de la red y maneje los paquetes duplicados de los gateways; al momento de querer escalar y desplegar más nodos solo se necesitaría invertir en otro gateway. También tiene algunas consideraciones importantes: su alcance se encuentra limitado en zonas urbanas por las interferencias que puede haber entre un nodo y el gateway, lo que también puede provocar que la conexión no sea estable, se reduzca la tasa de transmisión a unos cuantos bytes por segundo (suficiente para cumplir con las restricciones definidas) o directamente se pierda la señal. Por esto, en las situaciones o zonas donde se presente este problema se hará necesaria la presencia de más de un gateway distribuido en dicha zona para permitir a los nodos tener al menos más de una opción para transmitir la información.
 
Por lo comentado anteriormente se optó por utilizar la tecnología **LoRaWAN**. Como los nodos se conectan directamente a los gateways y los gateways se tienen que conectar a un servidor que se encargue de manejar los duplicados y publicar esta información al bróker MQTT —al topic al cual va a estar suscrita la plataforma IoT—, se va a implementar una **topología estrella de estrellas** [7].
 
> [INSERTAR IMAGEN SOBRE EL ECOSISTEMA IOT PLANTEADO]
 
> [MEJORAR REDACCIÓN]
 
---
 
## 3. Incorporación de MQTT (capa 3)
 
En el desafío propuesto, teniendo en cuenta las dos restricciones que impone, MQTT logra resolverlas de forma directa. Primero, los nodos operan con batería y deben minimizar el consumo energético al máximo, y MQTT fue diseñado precisamente para dispositivos con recursos limitados: su overhead de protocolo es mínimo comparado con alternativas como HTTP [8], y su modelo de conexión persistente evita el costo energético de establecer una nueva conexión en cada transmisión [9]. Segundo, la arquitectura distribuida de la red implica que múltiples nodos publican datos simultáneamente hacia múltiples suscriptores y el modelo publish/subscribe de MQTT gestiona esto de forma natural y desacoplada, sin que los nodos necesiten conocer quién consume sus datos ni mantener conexiones directas con cada destinatario [9].
 
Se plantea que el servidor de red reciba los paquetes de los nodos y los publique en el broker MQTT sobre topics con la estructura:
 
```
sabana/chia/nodo01/datos
sabana/chia/nodo01/alertas
```
 
Donde `datos` agrupa en un único payload JSON las lecturas de PM2.5, gas y variables meteorológicas del nodo, y `alertas` publica el estado de alerta cuando se superan los umbrales definidos. La separación por nodo permite que la plataforma IoT se suscriba selectivamente a `sabana/+/+/datos` o a `sabana/+/+/alertas` según su función.
 
---
 
## 4. Ecosistema IoT Completo (lo que se va a usar)
 
Para hablar del ecosistema IoT y el flujo de datos vale la pena comenzar de abajo hacia arriba desde el lugar físico donde se está midiendo la calidad del aire hasta la visualización de esta información por parte del usuario final. El primer paso donde se toman los datos de las medidas físicas relacionadas a la calidad del aire —como la concentración de gases, la concentración de gas particulado, la presión, la humedad y la temperatura— es realizado por el dispositivo IoT antes mencionado. Así mismo, dentro de este dispositivo está implementada cierta lógica de fusión para la realización de alertas efectivas a las autoridades locales, por lo tanto de este dispositivo saldrían dos tipos de información: una relacionada a las mediciones hechas por este mismo en un momento específico, y su análisis in situ o alerta acerca del nivel de contaminación detectado en base a estas mediciones.
 
Estos datos se obtendrían en cada uno de los nodos o dispositivos IoT usados y serían transmitidos hacia los dispositivos gateways que estuvieran dentro del rango de la conexión vía la tecnología LoRa y el protocolo LoRaWAN. El gateway se encargaría de recibir los paquetes de datos de todos los nodos que se encuentren dentro de sus rangos y retransmitir estos paquetes vía internet a través del protocolo TCP/IP al servidor de red, el cual se encargaría de recibir estos paquetes, gestionarlos eliminando duplicados y publicando esta información al topic correspondiente en el bróker MQTT mediante este protocolo, quien se encargaría de notificar a los suscriptores según las suscripciones que tengan a los topics y retransmitir estos paquetes de datos.
 
A priori se plantea que el único suscriptor de los topics creados para la solución sea el servidor que aloje a la plataforma IoT en el cual se pueda visualizar la información histórica, actual y resumida de la calidad del aire en cada una de las zonas donde se encuentren instalados los dispositivos de medición. Esta plataforma será pública para que pueda ser consultada tanto por las autoridades locales del municipio como por la propia comunidad mediante internet utilizando el protocolo HTTPS. En este diseño se está suponiendo que los gateways se encontrarán en zonas donde haya conexión wifi.
 
> [INSERTAR IMAGEN ECOSISTEMA IOT]
 
> [MEJORAR LA REDACCIÓN]
 
Dentro de este flujo de datos se logran identificar varios actores importantes en la capa de conectividad para los cuales se hace necesario definir la tecnología necesaria que cumpla dichos roles. Se prosigue a listar los actores identificados, describir y justificar la tecnología escogida para cada uno de estos.
 
### Dispositivo Gateway: Raspberry Pi 

La Raspberry Pi fue seleccionada como dispositivo gateway por su amplio ecosistema de soporte para despliegues LoRaWAN autoalojados y su compatibilidad nativa con HATs de concentrador LoRa (como el RAK2287 o el RAK5146), lo que permite construir un gateway completo sin recurrir a hardware propietario de mayor costo, alineándose con el criterio principal de diseño de bajo costo. Desde el punto de vista del software, ejecuta Ubuntu Server LTS de forma nativa, garantizando compatibilidad directa con el chirpstack-gateway-bridge, componente encargado de recibir los paquetes UDP del concentrador LoRa y reenviarlos al servidor de red ChirpStack vía MQTT, eliminando la necesidad de middleware adicional. Dado que el gateway opera desde un punto fijo con acceso a la red eléctrica, su consumo (~3–5 W) no representa una restricción, a diferencia de los nodos WSN donde la eficiencia energética es crítica.

### Servidor de red: ChirpStack
 
Se seleccionó ChirpStack principalmente porque, al ser open source y autoalojado, elimina los costos recurrentes de suscripción que afectarían la escalabilidad de la red cuando se desplieguen nuevos nodos [5]. Además, se consideró que su integración nativa con MQTT permitiría que los paquetes LoRaWAN lleguen directamente al broker sin middleware adicional, y su arquitectura modular facilita el mantenimiento independiente de cada componente.
 
La alternativa más cercana era The Things Network (TTN), que aunque es gratuita y más sencilla de configurar al ser cloud, impone un límite de 30 uplinks por minuto por gateway que podría convertirse en un problema al escalar la red. The Things Stack CE también fue considerado, pero ChirpStack ofrece mayor control sobre la infraestructura al ser completamente autoalojable [5].
 
### Broker MQTT: Mosquitto
 
Mosquitto es la opción más coherente con el criterio de bajo costo y simplicidad. Su baja huella en memoria le permite ejecutarse en el mismo servidor que aloja ChirpStack y ThingsBoard sin requerir instancias adicionales, y su instalación vía Docker es directa. El volumen de mensajes real del sistema —una red de entre 5 y 20 nodos transmitiendo cada 15 a 60 minutos— está muy por debajo de su capacidad, por lo que no se justifica recurrir a soluciones más complejas.
 
Otra alternativa fue EMQX, que ofrece clustering para millones de conexiones y reglas SQL avanzadas, capacidades que simplemente exceden las necesidades del proyecto e introducen una complejidad de configuración innecesaria. NanoMQ es igualmente ligero, pero su comunidad y documentación son considerablemente más limitadas que las de Mosquitto.
 
### Plataforma IoT: Grafana + InfluxDB
 
Grafana con InfluxDB es la opción más coherente porque los datos del sistema son por naturaleza series temporales puras, exactamente el caso de uso para el que ambas herramientas fueron diseñadas. Su integración mediante Telegraf —que se suscribe directamente a los topics de Mosquitto y escribe en InfluxDB sin código adicional— mantiene la arquitectura simple. Adicionalmente, dado que la plataforma será consultada tanto por autoridades como por la comunidad, la calidad visual de sus dashboards es un factor relevante; desde la versión 8, su motor de alertas permite definir reglas por umbral y enviar notificaciones vía correo o webhook, cubriendo completamente el requerimiento de alertar cuando se superan los umbrales de PM2.5 o gas [6].
 
ThingsBoard CE fue la principal alternativa, pero sus capacidades diferenciales —gestión de activos, aprovisionamiento de dispositivos, control OTA— no tienen aplicación en este proyecto. Asumir esa complejidad operativa sin aprovecharla contradice directamente el criterio de bajo costo y simplicidad.
 
### Proveedor Cloud: Oracle Cloud
 
En cuanto a los posibles proveedores para montar el servidor en la nube, se escogió Oracle, el cual ofrece el free tier más generoso del mercado para cargas de trabajo pequeñas. AWS EC2 y Google Cloud tienen free tiers, pero son instancias muy limitadas (t2.micro / e2-micro con 1 GB RAM) y el almacenamiento y la transferencia de datos empiezan a generar costos rápidamente.
 
### Sistema Operativo: Ubuntu Server (LTS)
 
Es el estándar para este tipo de despliegue. Toda la documentación oficial de ChirpStack, Mosquitto, InfluxDB y Grafana tiene instrucciones específicas para Ubuntu, los paquetes Docker están optimizados para él, y el soporte LTS garantiza actualizaciones de seguridad hasta 2029 sin necesidad de migrar el servidor. No hay razón técnica para considerar otra alternativa en este contexto.

---
 
## 5. Diseño Detallado del Componente de Conectividad (Cómo se va a usar)
 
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

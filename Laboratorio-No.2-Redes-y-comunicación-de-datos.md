## **Introducción**
Es posible que en algún momento busquemos segmentar nuestra red privada, debido a posibles necesidades corporativas o personales. Para este proceso, es común utilizar un conmutador con la capacidad de gestionar VLAN's; VLAN es un método para crear redes lógicas independientes dentro de una misma red física.​ Varias VLAN pueden coexistir en un único conmutador físico o en una única red física. En esta práctica, retomaremos los conceptos relacionados con redes de área local, y por medio del software Cisco Packet Tracer, se construirá una red con 3 switches, 1 router y 6 computadoras personales, con el fin de realizar tareas de configuración, análisis de protocolos y conectividad entre dispositivos.

## **Red**

![Red](https://github.com/mvntillv/networking-lab2/blob/main/Media/0.%20Red.png)

### **Tipo de red:**
Esta red es de área local, pues está hecha para entender de forma más intuitiva cómo ocurre el fraccionamiento de una red local y la comunicación dentro de esta. Las redes de área local (LAN), son redes de propiedad privada que operan dentro de un solo edificio, como una casa, oficina o empresa. Las redes LAN se utilizan ampliamente para conectar computadoras personales y otros dispositivos con el fin de compartir recursos e intercambiar información **[1]**.

### **Hardware de red:**
Esta red simulada está compuesta por tres tipos de elementos de red distintos:
1. Router 2811 with IOS15:
Estos son los dispositivos físicos que los proveedores de servicios de internet distribuyen para que el usuario final pueda conectarse a la red de internet por cable o xDSL. El router 2811 admite un módulo de red mejorado (NME) simple, cuatro tarjetas de interfaz WAN de alta velocidad simples o dos dobles (HWIC), dos AIM, dos módulos de datos de voz en paquete (PVDM), dos conexiones Fast Ethernet y 24 puertos de salida de alimentación telefónica IP.

![Router](https://github.com/mvntillv/networking-lab2/blob/main/Media/0.1.%20Router.png)

2. Switch 2960 with IOS15:
Un switch es un dispositivo de interconexión usado para conectar equipos en una red de área local (LAN); este dispositivo sigue el estándar Ethernet (IEEE 802.3).
Algunas de las características que incluye el switch utilizado son:
* Gestión de VLAN
* Monitorización de puertos (Port Mirroring)
* Agregación de enlaces (Link Aggregation/Port Trunking)
* Seguridad IEEE 802.1X
* Control de bucles: Spanning Tree

![Switch](https://github.com/mvntillv/networking-lab2/blob/main/Media/0.2.%20Switch.png)

3. Computadora personal: Es común que en un campus universitario encontremos salas de computadoras de escritorio; la mayoría de estas usa una conexión por cable para entrar a la internet. En nuestra red simulada, las computadoras personales se conectan al conmutador mediante un cable directo, este es un cable de alambre de cobre de par trenzado para uso en red LAN (Local Area Network).

![PC](https://github.com/mvntillv/networking-lab2/blob/main/Media/0.3.%20PC.png)

### **Modelo:**
El modelo presente en la red simulada es el modelo OSI, en este modelo existen conjuntos de protocolos que controlan la comunicación entre los dispositivos de la red. Este modelo divide el proceso de comunicación de datos en 7 capas abstractas, cada una con una función específica.
* La capa 7 es responsable de los protocolos y la manipulación de datos de los que depende un software para presentar datos significativos al usuario.
* La capa 6 está encargada de la traducción, el cifrado y la compresión de los datos, lo que hace que los datos se preparen para su consumo por las aplicaciones.
* La capa 5 es la responsable de la apertura y cierre de comunicaciones entre dos dispositivos, se asegura de que la sesión permanezca abierta hasta que se transfieran todos los datos, y así mismo que se cierre a tiempo para no desperdiciar recursos.
* La capa 4 es la responsable de las comunicaciones de extremo a extremo entre dos dispositivos y así mismo es también la responsable del control de flujo y del control de errores entre redes.
* La capa 3 es la responsable de posibilitar la transferencia y comunicación de datos entre dispositivos pertenecientes a redes diferentes.
* La capa 2 es la responsable de posibilitar la transferencia y comunicación de datos entre dispositivos pertenecientes a una misma red.
* La capa 1 es la capa física, que contiene todos los componentes físicos necesarios para crear datos y establecer una comunicación.

### **Protocolos:**
* Ethernet: Es una tecnología que nació hace varias décadas y que vincula software o hardware entre sí, mediante cables de redes LAN. De esta manera ethernet permite el intercambio de datos entre terminales.
* PPP: El protocolo punto a punto admite la transmisión de paquetes de red a través de un enlace serial punto a punto mediante la especificación de mecanismos de tramas para encapsular protocolos de red.
* PPPoE: Es un protocolo de capa de enlace que encapsula tramas de PPP en tramas Ethernet. PPPoE permite que varios hosts en una Ethernet se conecten a un servidor de acceso remoto de banda ancha.
* IPv4: El protocolo de internet usa direcciones de cuatro octetos separados por un punto, dando un total de 32 bits, cada octeto con un número del 0 al 255. Ejemplo: 192.168.2.47.
* VTP: El protocolo VTP permite centralizar y simplificar la administración en un dominio de VLAN's, reduciendo la necesidad de configurar la misma VLAN en todos los nodos.
* STP: La función del protocolo STP es la de gestionar la presencia de bucles debido a la existencia de enlaces redundantes. El protocolo permite a los dispositivos de interconexión activar o desactivar automáticamente los enlaces de conexión, de forma que se garantice la eliminación de bucles.

## **Proceso de configuración**

1. En primer lugar se recreó la topología lógica de la red haciendo uso del software Cisco Packet Tracer. Se hizo uso de tres Switch Cisco Serie 2960, un Router Cisco 2811 y seis computadoras personales; todos estos elementos fueron expuestos con anterioridad.

![Topologia](https://github.com/mvntillv/networking-lab2/blob/main/Media/1.%20Topolog%C3%ADa.png)

2. Como segundo paso, se realizó la configuración básica de los switches y el router. Además, se asignaron manualmente direcciones IP, máscaras de subred y puertas de acceso a cada interfaz de red Ethernet de las computadoras personales.
Para la configuración de los dispositivos intermedios, se configuró el hostname, las contraseñas de consola, enable y telnet, que fue configurada como "cisco", también un mensaje de inicio. Esta configuración se guardó como configuración de inicio en todos los dispositivos.
En el caso de los switches, se crea una VLAN nativa con su respectiva dirección IP, máscara de subred y puerta de acceso, que actuará posteriormente como enlaces troncales para la comunicación de mismas VLAN's en distintos dispositivos intermedios. El código usado fue:

![Switch Init Config](https://github.com/mvntillv/networking-lab2/blob/main/Media/2.2.1.%20Configuracion%20Inicial%20Switch.png)

En el caso del router, la configuración aplicada fue superficial, ya que posteriormente se continúa el proceso configuración de este dispositivo.

![Router Init Config](https://github.com/mvntillv/networking-lab2/blob/main/Media/2.2.2.%20Configuracion%20Inicial%20Router.png)

Por último, para la configuración de las NIC de las computadoras personales, basta con entrar a la pestaña Desktop en el PC y luego ingresar a IP Configuration, donde podremos realizar la configuración de la siguiente manera:

![Config IP](https://github.com/mvntillv/networking-lab2/blob/main/Media/2.3.%20Configuracion%20IP.png)

La siguiente tabla sirvió de referencia para configurar cada interfaz de red:

![Tabla 1](https://github.com/mvntillv/networking-lab2/blob/main/Media/2.1.%20Tabla.png)

3. Para averiguar si las interfaces de red Ethernet de las computadoras personales están bien configuradas, es necesario ingresar a la interfaz de línea de comandos de cada computadora, para luego aplicar el comando "ipconfig", donde se obtiene la información necesaria para comparar la configuración realizada con la tabla de referencia.

![IP1](https://github.com/mvntillv/networking-lab2/blob/main/Media/3.1.%20Verificaci%C3%B3nPC1.png)

![IP2](https://github.com/mvntillv/networking-lab2/blob/main/Media/3.2.%20Verificaci%C3%B3nPC2.png)

![IP3](https://github.com/mvntillv/networking-lab2/blob/main/Media/3.3.%20Verificaci%C3%B3nPC3.png)

![IP4](https://github.com/mvntillv/networking-lab2/blob/main/Media/3.4.%20Verificaci%C3%B3nPC4.png)

![IP5](https://github.com/mvntillv/networking-lab2/blob/main/Media/3.5.%20Verificaci%C3%B3nPC5.png)

![IP6](https://github.com/mvntillv/networking-lab2/blob/main/Media/3.6.%20Verificaci%C3%B3nPC6.png)

4. Se procede con la creación de las VLAN's, teniendo en cuenta la tabla de referencia.

![Tabla 2](https://github.com/mvntillv/networking-lab2/blob/main/Media/4.1.%20Tabla%20VLAN.png)

Para esto, entramos a la CLI del switch que queremos configurar, e ingresamos los siguientes comandos para crear las VLAN's:

S1#conf t
S1(config)#vlan 10
S1(config-vlan)#name Tesoreria
S1(config-vlan)#vlan 15
S1(config-vlan)#name Marketing
S1(config-vlan)#vlan 30
S1(config-vlan)#name Tecnologia
S1(config-vlan)#ex

Luego, para asignar los puertos del switch a cada VLAN y configurarlos, se usan los siguientes comandos en la CLI:

S1#conf t
S1(config)#inter range f0/1-5
S1(config-if-range)#switchport mode trunk
S1(config-if-range)#switchport trunk native vlan 99
S1(config-if-range)#ex
S1(config)#inter range f0/6-9
S1(config-if-range)#switchport mode access
S1(config-if-range)#switchport access vlan 30
S1(config-if-range)#ex
S1(config)#inter range f0/10-12
S1(config-if-range)#switchport mode access
S1(config-if-range)#switchport access vlan 15
S1(config-if-range)#ex S1(config)#inter range f0/13-24
S1(config-if-range)#switchport mode access
S1(config-if-range)#switchport access vlan 10
S1(config-if-range)#ex

Por último, para asignar las direcciones IP a las VLAN's de cada switch, usamos:

S1#conf t
S1(config)#interface vlan 99
S1(config-if)#ip address 10.7.99.2 255.255.255.0
S1(config-if)#no shutdown
S1(config-if)#ex
S1(config)#interface vlan 10
S1(config-if)#ip address 10.7.10.2 255.255.255.0
S1(config-if)#no shutdown
S1(config-if)#ex
S1(config)#interface vlan 15
S1(config-if)#ip address 10.7.15.2 255.255.255.0
S1(config-if)#no shutdown S1(config-if)#ex
S1(config)#interface vlan 30
S1(config-if)#ip address 10.7.30.2 255.255.255.0
S1(config-if)#no shutdown
S1(config-if)#ex

![ConfigVLANS](https://github.com/mvntillv/networking-lab2/blob/main/Media/4.1.%20Configuracion%20VLANS.png)

Este proceso se repite con todos los switches, tomando en cuenta la tabla de referencia al momento de aplicar la configuración.

5. Para verificar que se han creado las VLAN, desde la misma CLI ingresamos el comando "show ip interface vlan X", donde X es el número de la VLAN que se desea comprobar; así obtuvimos la información necesaria para comprobar que las VLAN estaban activas y bien configuradas:

![VLAN99](https://github.com/mvntillv/networking-lab2/blob/main/Media/5.1.%20VLAN%2099.png)

![VLAN10](https://github.com/mvntillv/networking-lab2/blob/main/Media/5.2.%20VLAN%2010.png)

![VLAN15](https://github.com/mvntillv/networking-lab2/blob/main/Media/5.3.%20VLAN%2015.png)

![VLAN30](https://github.com/mvntillv/networking-lab2/blob/main/Media/5.4.%20VLAN%2030.png)

Este proceso de verificación debe repetirse con todos los switches en donde fue creada una VLAN.

6. El siguiente paso es intentar conectividad tres veces: Con un dispositivo de la misma VLAN, con un dispositivo de una VLAN distinta y con la puerta de acceso. Para esto, ingresamos al Command Prompt de la computadora personal desde la que queremos hacer la prueba de conexión e ingresamos el comando "ping X", donde X es la dirección IPv4 del receptor de la señal. Al hacerlo, nos encontramos con el siguiente escenario:

![Conectividad](https://github.com/mvntillv/networking-lab2/blob/main/Media/6.1.%20Conectividad.png)

![ConectividadPKT](https://github.com/mvntillv/networking-lab2/blob/main/Media/6.2.%20Conectividad%20PKT.png)

Como se puede ver, se ha logrado la conexión y el envío de paquetes entre dispositivos pertenecientes a una misma VLAN, pero al intentar la comunicación con dispositivos de otra VLAN, o con la puerta de acceso, no se recibe una respuesta del otro lado.

7. Para solucionar esto, es necesario continuar con la configuración del router y asignar direcciones IP a las VLAN previamente creadas, para finalizar la configuración de estas y lograr la comunicación entre VLAN's, para esto aplicanos la siguiente configuración:


R1#conf t

R1(config)#inter f0/1.99
R1(config-subif)#encapsulation dot1q 99
R1(config-subif)#ip address 10.7.99.1 255.255.255.0
R1(config-subif)#no shutdown
R1(config-subif)#ex

R1(config)#inter f0/1.10
R1(config-subif)#encapsulation dot1q 10
R1(config-subif)#ip address 10.7.10.1 255.255.255.0
R1(config-subif)#no shutdown
R1(config-subif)#ex

R1(config)#inter f0/1.15
R1(config-subif)#encapsulation dot1q 15
R1(config-subif)#ip address 10.7.15.1 255.255.255.0
R1(config-subif)#no shutdown
R1(config-subif)#ex

R1(config)#inter f0/1.30
R1(config-subif)#encapsulation dot1q 30
R1(config-subif)#ip address 10.7.30.1 255.255.255.0
R1(config-subif)#no shutdown
R1(config-subif)#ex

R1(config)#inter f0/1
R1(config-if)#no shutdown
R1(config-if)#ex

![RouterConfig](https://github.com/mvntillv/networking-lab2/blob/main/Media/7.1.1.%20Config%20Router.png)

Finalmente, al hacer las mismas pruebas de conexión, nos encontramos con que se ha solucionado este problema y hemos establecido comunicación con la puerta de acceso, pero además con dispositivos pertenecientes a distintas VLAN:

![Conectividad 2](https://github.com/mvntillv/networking-lab2/blob/main/Media/7.2.%20Conectividad.png)

![Conectividad 2 PKT](https://github.com/mvntillv/networking-lab2/blob/main/Media/7.3.%20Conectividad%20PKT.png)

En la simulación, podemos observar que en un primer momento falla la comunicación con dispositivos pertenecientes a otra VLAN, sin embargo, este efecto sucede cuando se establece la comunicación por primera vez y no sucede más, las comunicaciones posteriores son exitosas.

8. En cada switch, el protocolo STP tiene una configuración predeterminada y asigna pesos a los switches que estén interconectados, para asignar posteriormente un "root bridge" o puente raíz. El puente raíz es el puente con el peso más bajo; las decisiones que asignan los puertos raíz (el puerto con la mejor ruta al puente raíz) se toman desde la perspectiva del puente raíz.  Para ver la configuración del protocolo STP en cada switch, basta con ingresar al CLI y hacer el comando "show spanning-tree".

![STP 1](https://github.com/mvntillv/networking-lab2/blob/main/Media/8.1.1.%20STP.png)

![STP 2](https://github.com/mvntillv/networking-lab2/blob/main/Media/8.1.2.%20STP.png)

![STP 3](https://github.com/mvntillv/networking-lab2/blob/main/Media/8.1.3.%20STP%202.png)

![STP 4](https://github.com/mvntillv/networking-lab2/blob/main/Media/8.1.4.%20STP%202.png)

Los resultados nos dicen que el switch asignado como puente raíz es el número 1, así mismo, todas sus VLAN son asignadas puente raíz. Esto podría causar un problema de colisiones en la red; para solucionar esto de manera superficial (Ya que es necesario hacer una configuración minuciosa), simplemente podríamos asignar a cada switch una distinta VLAN, y desde ese switch, configurar la VLAN seleccionada como puente raíz, de forma que cada switch tenga una VLAN asignada como puente raíz distinta.

Para ajustar el STP, se hace la siguiente configuración:

![STP Config](https://github.com/mvntillv/networking-lab2/blob/main/Media/8.2.1.%20Config%20STP.png)

Nótese que la configuración está hecha en dos distintos switches.

9. Debido a que hasta el momento toda la configuración se ha realizado de forma correcta, es posible intentar ingresar a la línea de comandos de un dispositivo intermedio desde una computadora personal. Para esto, se ingresa al Command Prompt y se aplica el comando "telnet X", donde X es la dirección IPv4 del dispositivo al que buscamos acceder.

![Telnet](https://github.com/mvntillv/networking-lab2/blob/main/Media/9.%20Telnet.png)

Al hacer la prueba de acceso con todos los dispositivos intermedios, fue posible acceder a todos los dispositivos, pues como se ha mencionado, las configuraciones fueron aplicadas de forma correcta y no ha sido necesario solucionar un error.

10. Pruebas de conexión:
* Computadora perteneciente a una misma VLAN:
![SimSameVLAN](https://github.com/mvntillv/networking-lab2/blob/main/Media/10.1.%20Same%20VLAN.png)

* Computadora a switch:
![Sim PC SW](https://github.com/mvntillv/networking-lab2/blob/main/Media/10.2.%20PC%20SW.png)

* Computadora a router:
![Sim PC R](https://github.com/mvntillv/networking-lab2/blob/main/Media/10.3.%20PC%20R.png)

* Ping a la puerta de acceso:
![Ping to gateway](https://github.com/mvntillv/networking-lab2/blob/main/Media/10.4.1.%20Ping%20to%20Gateway.png)

* Computadora perteneciente a una distinta VLAN:
![Sim Dif VLAN](https://github.com/mvntillv/networking-lab2/blob/main/Media/10.5.%20Different%20VLAN.png)

En las pruebas de red nos encontramos con el escenario esperado: Se ha conseguido establecer conexión entre todos los dispositivos de una misma VLAN, todos los dispositivos pertenecientes a una distinta VLAN y por último, con cada puerta de acceso.

## **Conclusiones**
Es posible segmentar nuestra red atendiendo a demandas personales o corporativas. Para este proceso es necesario la configuración de dispositivos intermedios, que funcionarán para la creación de estas divisiones. El switch es el dispositivo con la capacidad de segmentar nuestra red por medio de VLAN's; para este proceso, es necesaria la configuración de estos dispositivos y la posterior creación y configuración de VLAN's mediante comandos.
En este tipo de redes pueden surgir enlaces redundantes, los cuáles se pueden identificar y configurar mediante el protocolo Spanning-Tree (STP).
Durante la elaboración de la práctica, toda la configuración fue aplicada de manera correcta, por lo cuál no surgió ningún problema al momento de hacer pruebas de conexión. Por último, tomando en cuenta las pruebas de conexión, fue posible simular y analizar el tráfico generado dentro de la LAN al diagnosticar la conectividad entre PCs y estos con su puerta de enlace (gateway), para determinar finalmente que no hay ningún error de conectividad presente. 

## **Referencias**

[1] Tanenbaum, A. S. & Wetherall, D. J. (2012). Redes de computadoras. Quinta edición. Pearson.
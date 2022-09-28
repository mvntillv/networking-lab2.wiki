## **Introducción**


## **Red**

### **Tipo de red:**

### **Hardware de red:**
Esta red simulada está compuesta por tres tipos de elementos de red distintos:
1. Router 2811 with IOS15:

2. Switch 2960 with IOS15:

3. Computadora personal: Es común que en un hogar haya una computadora de escritorio; las computadoras más recientes pueden incluir tarjetas Wi-Fi para permitir una conexión a internet con transmisión inalámbrica, pero la mayoría de estas usa una conexión por cable para entrar a la internet. Este es el único dispositivo conectado vía cable, los otros dispositivos de la red familiar establecen una conexión inalámbrica. En nuestra red simulada, la computadora personal se conecta al enrutador mediante un cable directo, este es un cable de alambre de cobre de par trenzado para uso en red LAN (Local Area Network).

### **Topología**:

### **Arquitectura:**

### **Modelo:**

### **Protocolos:**
1. Ethernet: Es una tecnología que nació hace varias décadas y que vincula software o hardware entre sí, mediante cables de redes LAN. De esta manera ethernet permite el intercambio de datos entre terminales.
2. PPP: El protocolo punto a punto admite la transmisión de paquetes de red a través de un enlace serial punto a punto mediante la especificación de mecanismos de tramas para encapsular protocolos de red.
3. PPPoE: Es un protocolo de capa de enlace que encapsula tramas de PPP en tramas Ethernet. PPPoE permite que varios hosts en una Ethernet se conecten a un servidor de acceso remoto de banda ancha.
4. IPv4: El protocolo de internet usa direcciones de 32 bits con hasta 12 caracteres en cuatro bloques de tres caracteres cada uno, como 155.193.142.131. El DNS los convierte en nombres de dominio.

## **Proceso de configuración**

1. En primer lugar se recreó la topología lógica de red haciendo uso del software Cisco Packet Tracer. Se hizo uso de tres Switch Cisco Serie 2960, un Router Cisco 2811 y seis computadoras personales; todos estos elementos fueron expuestos con anterioridad.

![Topologia](https://github.com/mvntillv/networking-lab2/blob/main/Media/1.%20Topolog%C3%ADa.png)

2. Como segundo paso, se realizó la configuración básica de los switches y el router. Además, se asignaron manualmente direcciones IP, máscaras de subred y puertas de acceso a cada interfaz de red Ethernet de las computadoras personales.
Para la configuración de los dispositivos intermedios, se configuró el hostname, las contraseñas de consola, enable y telnet, que fue configurada como "cisco", también un mensaje de inicio. Esta configuración se guardó como configuración de inicio en todos los dispositivos.
En el caso de los switches, se crea una VLAN nativa con su respectiva dirección IP, máscara de subred y puerta de acceso, que actuará posteriormente como enlaces troncales para la comunicación de mismas VLAN's en distintos dispositivos. El código usado fue:

![Switch Init Config](https://github.com/mvntillv/networking-lab2/blob/main/Media/2.2.1.%20Configuracion%20Inicial%20Switch.png)

En el caso del router, la configuración fue más mínima, pues posteriormente hay que continuar esta configuración.

![Router Init Config](https://github.com/mvntillv/networking-lab2/blob/main/Media/2.2.2.%20Configuracion%20Inicial%20Router.png)

Por último, para la configuración de las NIC de las computadoras personales, entramos a la pestaña Desktop en el PC, para luego ingresar a IP Configuration, donde podremos realizar la configuración de la siguiente manera:

![Config IP](https://github.com/mvntillv/networking-lab2/blob/main/Media/2.3.%20Configuracion%20IP.png)

La siguiente tabla sirvió de referencia para configurar cada interfaz de red:

![Tabla 1](https://github.com/mvntillv/networking-lab2/blob/main/Media/2.1.%20Tabla.png)

3. Para averiguar si las interfaces de red Ethernet de las computadoras personales están bien configuradas, entramos a la interfaz de línea de comandos de cada computadora, y con el comando "ipconfig", se obtiene la información necesaria para compararla con la tabla de referencia.

![IP1](https://github.com/mvntillv/networking-lab2/blob/main/Media/3.1.%20Verificaci%C3%B3nPC1.png)

![IP2](https://github.com/mvntillv/networking-lab2/blob/main/Media/3.2.%20Verificaci%C3%B3nPC2.png)

![IP3](https://github.com/mvntillv/networking-lab2/blob/main/Media/3.3.%20Verificaci%C3%B3nPC3.png)

![IP4](https://github.com/mvntillv/networking-lab2/blob/main/Media/3.4.%20Verificaci%C3%B3nPC4.png)

![IP5](https://github.com/mvntillv/networking-lab2/blob/main/Media/3.5.%20Verificaci%C3%B3nPC5.png)

![IP6](https://github.com/mvntillv/networking-lab2/blob/main/Media/3.6.%20Verificaci%C3%B3nPC6.png)

4. Se procede con la creación de VLAN's, teniendo en cuenta la tabla de referencia.

ESPACIO PARA TABLA 2

Para esto, entramos a la CLI del switch a configurar, e ingresamos los comandos, que en este caso nos sirven de ejemplo:

S1#conf t
S1(config)#vlan 10
S1(config-vlan)#name Tesoreria
S1(config-vlan)#vlan 15
S1(config-vlan)#name Marketing
S1(config-vlan)#vlan 30
S1(config-vlan)#name Tecnologia
S1(config-vlan)#ex

Posterior a esto, se asigna a cada VLAN los puertos de acceso, de la siguiente manera:

S1#conf t
S1(config)#inter range f0/1-5
S1(config-if-range)#switchport mode trunk
S1(config-if-range)#ex
S1(config)#inter range f0/6-9
S1(config-if-range)#switchport mode access
S1(config-if-range)#switchport access vlan 30
S1(config-if-range)#ex
S1(config)#inter range f0/10-12
S1(config-if-range)#switchport mode access
S1(config-if-range)#switchport access vlan 15
S1(config-if-range)#ex
S1(config)#inter range f0/13-24
S1(config-if-range)#switchport mode access
S1(config-if-range)#switchport access vlan 10
S1(config-if-range)#ex

Ahora, para asignar las direcciones IP a las VLAN's de cada switch, usamos:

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
S1(config-if)#no shutdown
S1(config-if)#ex
S1(config)#interface vlan 30
S1(config-if)#ip address 10.7.30.2 255.255.255.0
S1(config-if)#no shutdown
S1(config-if)#ex





## **Conclusiones**

## **Referencias**


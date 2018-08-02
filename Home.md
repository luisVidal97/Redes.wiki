Welcome to the Redes wiki!
# ¿Qué es un red?
Es un sistema de comunicación entre dispositivos autónomos diversos en tiempo real que permite compartir información.
Nota: los bits de datos son convertidos en hondas electromagnéticas o  de radio que se mueven por el ambiente.
Tiene ventajas como: reducción de costos al compartir información, mejorías en la organización y comunicación, estandarización de aplicaciones, entre otras.
# Elementos de una red de computadores:
Físicos: nodos(host, impresoras, enrutadores) que poseen una dirección (dirección ethernet o internet) única mediante una secuencia de bytes; y enlaces. <br>
Lógicos: control y administración, Software para la comunicación.
# Clasificación del las rede(distancia geográfica de los nodos):
-LAN(local area network)
-WAN(wide area network)
-MAN(metropolitan area network)![](https://userscontent2.emaze.com/images/487392ac-938f-4eaa-89b1-18ca1a36f00a/ae1b9a8e9a351cbca9a90027ac2fe0c7.jpg)
# Estructura de una red
Compuesta por:
-Maquinas de host
-subred de comunicación
Topología que es la configuración de la red. Diseño de la red parten de 3 topologias:
BUS 
![](http://2.bp.blogspot.com/-YBOoI8Mos2I/TjGze6He5QI/AAAAAAAAAA0/I71qhwi86jc/s1600/BUS.png)
ESTRELLA 
![](https://redesinalambricasycableadas.files.wordpress.com/2014/10/images-5.jpg?w=665)
ANILLO 
![](https://3.bp.blogspot.com/-Bh05guQmQfU/TrhMLL99EcI/AAAAAAAAAEE/61iK1hdgboM/s1600/anillo.gif)

# 2.5. Funcionamiento de una red
se cuentan con unos dispositivos:
nodos: computadores, impresoras...
enlaces: cables , red inalámbrica...

La información viaja a través de redes de conmutación de paquetes: los datos se dividen en fragmentos denominados paquetes que se manejan individualmente donde cada uno contiene información de quien lo envía y hacia donde se dirige

# 2.6.Redes punto a punto Vs. redes basadas en servidor
Dependiendo de su funcionamiento, se clasifica en:
-Redes punto a punto: no hay servidores especializados, equipos semejantes,  y cada usuario  determina que recursos compartir en su propio equipo.
redes basadas en servidor: hay un servidor que es un equipo dedicado a prestar un servicio para los demás equipos de la red

# 2.7. Interredes
InternetWorking:conectar redes con diferente tecnologia
-separa aspectos de comuniccion y tecnologia
-ocultar los detalles bajo nivel al usuario

# 2.8. Modelos de referencia, protocolos y redes basadas en niveles
La estructura de una red esa compuesta por un conjunto de niveles, donde cada capa ofrece servicios a las capas superiores.
modelo de referencia:  es aquel que permite definir el alcance y la arquitectura de un sistema. Visión, esquema o abstracción que define el alcance, estructura y mecanismos de un sistema.

Los protocolos son reglas y procedimientos que definen como comunicarse los dispositivos. Transmitir datos sobre la red tiene que dividirse en pasos sistemáticos discretos. Ejemplo: Protocolo de transferencia de hipertexto(HTTP)<br>
Capas de las redes.[image](https://drive.google.com/file/d/1mFXZWvbY-f-6KJN7IWPq2OmfLzva3xIw/view?usp=sharing)
Transmitir información desde el programa hasta el usuario final es un proceso complejo. Para facilitar este proceso, se diferencian una serie de capas separadas. El modelo de capas desacopla la aplicación de protocolos de traducción física de la red hardware y la topología de las conexiones de red.<br>
modelo estandar de 4 capas TCP/IP [image](https://drive.google.com/file/d/1QIjAwSMUvtLdCbYWusM9NX2JgN6rgY8-/view?usp=sharing)

## CAPAS
### Capa host-red: <br>
### Capa de internet: <br>
define como se organizan los bits y los bytes de datos en los grupos más grandes llamados paquetes, y el esquema de direccionamiento por el cual diferentes las máquinas se encuentran entre sí(enrutamiento y direccionamiento). El más conocido es IP(único que java entiende). Se divide en IPv4(direcciones 32 bit) e IPv6(direcciones 128 bit). La información se envía a través de paquetes llamados datagrama. Se encarga de conectar redes heterogéneas.
### Capa de transporte: <br>
es responsable de garantizar que los paquetes se reciban en el orden en que 
fueron enviados y no se pierden ni corrompen datos. 


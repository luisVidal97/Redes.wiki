Welcome to the Redes wiki!
# ¿Qué es una red?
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
Compuesta por:<br>
-Maquinas de host. <br>
-Subred de comunicación. <br>
Topología que es la configuración de la red. Diseño de la red parten de 3 topologias: <br>
BUS 
![](http://2.bp.blogspot.com/-YBOoI8Mos2I/TjGze6He5QI/AAAAAAAAAA0/I71qhwi86jc/s1600/BUS.png)
ESTRELLA 
![](https://redesinalambricasycableadas.files.wordpress.com/2014/10/images-5.jpg?w=665)<br>
ANILLO 
![](https://3.bp.blogspot.com/-Bh05guQmQfU/TrhMLL99EcI/AAAAAAAAAEE/61iK1hdgboM/s1600/anillo.gif)

# Funcionamiento de una red
Se cuentan con unos dispositivos: <br>
nodos: computadores, impresoras...<br>
enlaces: cables , red inalámbrica...<br>
La información viaja a través de redes de conmutación de paquetes: los datos se dividen en fragmentos denominados paquetes que se manejan individualmente donde cada uno contiene información de quien lo envía y hacia donde se dirige. La información que esta en forma digital, sufre una transformación de manera tal que se pueda compartir mediante señales análogas para luego ser convertirse en contenido digital.  

# Redes punto a punto Vs. redes basadas en servidor
Dependiendo de su funcionamiento, se clasifica en:
-Redes punto a punto: no hay servidores especializados, equipos semejantes,  y cada usuario  determina que recursos compartir en su propio equipo.
redes basadas en servidor: hay un servidor que es un equipo dedicado a prestar un servicio para los demás equipos de la red

# Interredes o InternetWorking
 Se parte de  que en el mundo hay diferentes  dispositivos hardware y aplicaciones en las cuales, las personas buscan comunicarse entre redes con diferentes tecnologías.<br>
Interredes: es la alternativa para conectar redes con diferente tecnología. Permite:<br>
-separar aspectos de comunicación y tecnología.<br>
-ocultar los detalles bajo nivel al usuario.<br>

# Modelos de referencia, protocolos y redes basadas en niveles
La estructura de una red esa compuesta por un conjunto de niveles, donde cada capa ofrece servicios a las capas superiores.

### Redes basadas en niveles<br>
La estructura de una red se encuentra compuesta por niveles o estratos para solucionar el problema de la comunicación, cumpliendo con los siguiente objetivos:<br>
-Descomponer una red compleja en partes más pequeñas y fáciles de entender.<br>
-Proporcionar interfaces normalizadas entre diferentes funciones de red.<br>
-Ofrecer un método que permita predecir y controlar posibles cambios en la lógica de red.<br>
-Ofrecer un lenguaje común a fabricantes, usuarios y diseñadores.<br>
Cada capa ofrece ciertos servicios a las capas por debajo y por encima de ella.

### Modelo de referencia:<br>
Modelo que permite definir el alcance y la arquitectura de un sistema.  Es la visión, esquema o abstracción que define el alcance, estructura y mecanismos de un sistema. Esto con el fin de ayudar a entender la estructura de un sistema. El modelo más utilizado es el OSI(intenational Organization of Standarization). <br>

### Protocolos de comunicacines
Los protocolos son reglas y procedimientos que definen como comunicarse los dispositivos. Transmitir datos sobre la red tiene que dividirse en pasos sistemáticos discretos. Ejemplo: Protocolo de transferencia de hipertexto(HTTP) o  Protocolo de control de transporte/ protocolo de Internet(TCP/IP).<br>
Capas de las redes.[image](https://drive.google.com/file/d/1mFXZWvbY-f-6KJN7IWPq2OmfLzva3xIw/view?usp=sharing)
Transmitir información desde el programa hasta el usuario final es un proceso complejo. Para facilitar este proceso, se diferencian una serie de capas separadas. El modelo de capas desacopla la aplicación de protocolos de traducción física de la red hardware y la topología de las conexiones de red.<br>
modelo estandar de 4 capas TCP/IP [image](https://drive.google.com/file/d/1QIjAwSMUvtLdCbYWusM9NX2JgN6rgY8-/view?usp=sharing) <br>

# Capas de una red 

### Capa host to Network: <br>
Es la capa fisica de la red. Defina una interfaz de red particular formada por el hardware del dispositivo pro el cual se envía los datagramas. Se piensa en términos de rendimiento.<br>
### Capa de internet o de red: <br>
Se define como se organizan los bits y los bytes de datos en grupos más grandes llamados paquetes, y el esquema de direccionamiento por el cual diferentes máquinas se encuentran entre sí(enrutamiento y direccionamiento). El más conocido es IP(único que java entiende). Se divide en IPv4(direcciones 32 bit) e IPv6(direcciones 128 bit). La información se envía a través de paquetes llamados datagrama. Esta capa es responsable de conectar redes heterogéneas entre sí mediante el uso de protocolos homogéneos.
### Capa de transporte: <br>
Es responsable de garantizar que los paquetes se reciban en el orden en que fueron enviados y no se pierden ni se corrompan datos.  Si se pierde un paquete, la capa de transporte puede pedirle al remitente que retransmita el paquete. Hay 2 protocolos primarios:<br>
-TCP: permite la retransmisión de datos perdidos o dañados y entrega de bytes en el orden en que fueron enviados. <br>
-UDP: permite al receptor detectar paquetes dañados pero no garantiza que los paquetes se entreguen en el orden correcto.<br>

### Capa de aplicación: <br>
Es la encargada de entregar los datos  al usuario. En las tres anteriores se habla del cómo  se transfiere la información, mientras que en esta  se decide qué hacer con los datos después de su transferencia.<br>

# Direccion IP <br>
Dirección  identificada por 4 bytes. Formato de cuatro puntos  como 199.1.32.90 <br>
Cuando los datos se transmiten, el encabezado de cada paquete contiene la dirección de la maquina a la que esta destinado el paquete y  la dirección de la maquina  que envió el paquete.

# Nombre de dominio(DNS o sistemas de nombre de dominios)<br>
Fue desarrollado  para traducir nombres de host que los humanos puedan recordar. <br>

# Puerto <br>
Son puramente estructuras en la memoria de la computadora(65535) donde se asigna cada puerto a un servicio en particuar.



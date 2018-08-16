# ¿Qué es una dirección IP?
La dirección IP(Protocolo de Intenet) es un número que identifica a cada computadora en una red. En una red IPv4  esta conformado por un número de 4 bytes como ejemplo 199.1.32.90 , mientras que en una red IPv6 esta conformado por un número de 16 bytes. El encabezado de paquete contiene  la dirección de destino  y la dirección de origen. El protocolo de internet fue diseñado para permitir múltiples rutas
entre dos puntos cualquiera.
# ¿Qué es un nombre de dominio?
El DNS o domain name system es un sistema desarrollado para  traducir nombres de host que los humanos pudieran recordar.
# ¿Qué es un puerto?
Son estructuras en la memoria de la computadora y no representan un medio físico en las cuales se le asigna a cada una un servicio en particular.Cada computadora consta de 65535.
# Modelo de referencia OSI
Sistema de referencia para la interconexión  de sistemas abiertos(OSI u Open system interconection) publicado por ISO(International standards organization) sirve como guía para la conectividad en red, gracias a que identifica las capas involucradas en el sistema, las funciones y las responsabilidades de cada capa y las relaciones existentes entre ellas.
![Capas](http://de2590mqz75au.cloudfront.net/wp-content/uploads/2015/12/Capas-ISO-1.png?x70114)
Los niveles inferiores(1 y 2) definen el medio físico de la red y las tareas relacionadas,  como colocar los bits de datos en las tajetas adaptadoras y en e cable; los niveles superiores definen como tienen acceso las aplicaciones a los servicios de comunicación.
Cada nivel   ejerce algún servicio que prepara los datos para entregarlos a otro equipo a través de la red. Los niveles están separados por limites denominadas interfaces. Las peticiones pasan de un nivel a otro mediante interfaces.
![capas](https://sites.google.com/site/cuadernovirtualsamantha/_/rsrc/1452969986296/el-modelo-osi/capas.png)
Las capas de un computador se conecta cada una con la capa del receptor. Cada na tiene un formato especifico formado por los datos que recibió en la capa anterior. Mientras el mensaje sigue un orden en el emisor, en el receptor el mensaje pasa de la manera inversa, mediante un software  ubicado en cada nivel que coge la información , la desglosa y pasa el mensaje al siguiente nivel.

# Modelo de referencia OSI(capa 1-3)
### Nivel Físico:
Se encarga de establecer el circuito físico para que la información  pueda moverse a través de él. Manipulan BITS. Responsable de transmitir los bits. y especifica las caracteristicas físicas, funcionales y procedimentales pra establecer, mantener y desconectar  
el enlace físico.
### Nivel de enlace de datos:
Se encarga de proporcionar una transmisión libre de errores y de realizar el acceso al medio de comunicación. la unidad que manejan son las TRAMAS que es una estructura lógica organizada organizada en la que se pueden colocar datos.
### Nivel de red:
Es el respnsable del direccionamiento de los mensajes  y la conversación de las direcciones y nombre lógicos a direcciones físicas. Determina el enrutamiento desde el equipo origen al destino. Manejan DATAGRAMAS.
# Modelo de referencia OSI(capa 4-7)
Nivel de transporte:
Establece, controla y libera las conexiones de transporte, las cuales son conexiones de extremo a extremo entre los sistemas de comunicación. La unidad a manejar son los PAQUETES  o SEGMENTOS. Asegur un canal de comunicación libre de errores

# Internet
Es la red basada en IP más grande del mundo.Es
simplemente una gran colección de computadoras que han acordado hablar entre sí en una
forma estándar.
# Firewall(mecanismo de control y monitoreo)
Hardware y software que controla el acceso de una computadora a la red y de elementos de la red a la computadora, por motivos de seguridad. Es el responsable de inspeccionar cada paquete que te paso o sale de la interfaz de red  y lo acepta o rechaza de acuerdo a con un conjunto de normas. Opera en la capa de transporte o internet.
# Proxy server
Los servidores proxy es un intermediario en la peticiones de recursos. Opera en la capa de aplicación. Tiene distintos fines: seguridad, rendimiento, anonimato. 

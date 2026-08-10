# Topología familia Smith y red SOHO

# Parte 2: Conexión entre dispositivos

Para esta segunda parte implementamos el enlace de cada dispositivo para ir creando una topología más real con componentes de capa física (cables), para este caso utilizamos el Cooper Straight Throught que sirve para conectar dispositivos diferentes de manera directa. 

> Si lo queremos ver desde un entorno más real podríamos estar pensando en una fibra óptica para los servidores y si la ubicación geográfica de la familia lo permite también, ó se manejaría por cable coaxial que en verdad esta bien debido a que si tomamos el entorno básico de una familia, y que no va a estar rodeado de elementos que generen interferencia estaría bien, aunque también se tiene que tener en cuenta el presupuesto. Para conectar los dispositivos nos iríamos por unos UTP que son muy utilizados para lo que es el entorno casual de las casas, en verdad estos cables ayudarían con lo que se menciona anteriormente de la interferencia.

<img width="932" height="386" alt="Screenshot 2026-08-10 at 4 38 35 PM" src="https://github.com/user-attachments/assets/72ce8e8f-82ec-4d82-a8fc-159ee6efec35" />

### Experiencia Juan David Ortiz: 

En esta segunda parte se empezó a organizar más a fondo todo lo relacionado con cables y conexiones entre dispositivos, además de eso para la parte de la casa de los Smith se implemento un modulo inalámbrico para la laptop personal para que esta no tuviera que estar ligada a un cable y se pudiera manejar también sin conexión por cable como bien menciona el enunciado. 

Por otro lado se realizó la configuración ip de cada dispositivo por la parte de los servidores. Asignándole una dirección al router, switch y a cada servidor.

* Conexión Router con PT-Claude:
> Ipv4: 192.168.45.32            
> Subnet mask: 250.250.250.0

* Conexión Router con Switch:
> Ipv4: 192.168.25.59            
> Subnet mask: 250.250.250.0

* Conexión Switch con servidores

Servidor 1

> Default Gateway: 192.168.25.59
> Ipv4: 192.168.25.60            
> Subnet mask: 250.250.250.0

Servidor 2

> Default Gateway: 192.168.25.59
> Ipv4: 192.168.25.61            
> Subnet mask: 250.250.250.0

Estos números no tienes ninguna intención voluntaria, simplemente son números escogidos basado en el curso de cisco y para la practica.

Adicionalmente también se valido de que cada dispositivo dentro de la casa estuviera conectado. Revisando primero las direcciones de los dispositivos inalámbricos: 

* Dirección de smatPhone: 

> Default Gateway: 192.168.0.1
> Ipv4: 192.168.0.100            
> Subnet mask: 250.250.250.0

* Dirección de laptop: 

> Default Gateway: 192.168.0.1
> Ipv4: 192.168.0.102            
> Subnet mask: 250.250.250.0

* Dirección PC:

> Default Gateway: 192.168.0.1
> Ipv4: 192.168.0.101           
> Subnet mask: 250.250.250.0

Para todos estos tres dispositivos se empleo el concepto DHCP (protocolo de dirección dinámica de host) esto para que cada dispositivo este conectado a una red y se pueda "comunicar" con diferentes dispositivos en la misma red

**Uso de Claude** (Sonnet 5 - medio): 

> Mensaje propio:

de momento lo tendría así entonces, donde tengo la red SOHO y con ayuda del wirelless router cubro tanto la parte de las conexiones alambricas como las inhalambricas del entorno, este mismo va conectado a la cloud que es como el sistema en general del internet, y por otro lado tenemos el escenario de netflix con sus dos servidores mediados por un switch para que puedan enviar yu recibir información sin problemas de dominio conectados via console a el router principal del entorno y acá es donde entra mi duda porque como hago para que en packet tracer halla otra conexión desde la cloud hasta el router de netflix

<img width="573" height="265" alt="Screenshot 2026-08-10 at 5 00 27 PM" src="https://github.com/user-attachments/assets/93e5b4ee-5a34-4683-b242-304c92469e3c" />

> Respuesta de la IA: 

Vamos con la parte práctica de Packet Tracer, que aquí sí conviene ser directo porque es más manejo de la herramienta que concepto de redes puro. Pero antes de eso, noté dos detalles en tu topología que vale la pena que revises.

Cómo conectar el Cloud-PT con el segundo router (Netflix)

El Cloud-PT en Packet Tracer, por defecto, no siempre trae todos los puertos habilitados o del tipo que necesitas, así que el proceso es:

Haz clic en el Cloud-PT para abrir su ventana de configuración
Ve a la pestaña Config
En la sección de puertos (Ports/Interfaces), revisa qué tipos de puerto tiene disponibles (Ethernet, Serial, etc.) y agrega uno nuevo si necesitas otra conexión libre, del mismo tipo que el puerto que vas a usar en tu Router0 de Netflix (por ejemplo, si tu router tiene un puerto FastEthernet libre, agrega un puerto FastEthernet en el Cloud)
Muy importante en el Cloud-PT: además de agregar el puerto, tienes que ir a la sección de "mapeo" (Port mapping / PT Cloud config) dentro de esa misma configuración, y asociar manualmente ese nuevo puerto con el puerto que ya usaste para conectar al Wireless Router de los Smith. Si no haces este mapeo, el Cloud-PT recibe los datos por un lado pero no sabe que debe reenviarlos hacia el otro puerto, y aunque el cable se vea "conectado" (luces verdes), el tráfico no va a pasar.
Una vez configurado el puerto y su mapeo, sal de esa ventana y usa el cable correspondiente (cobre si es Ethernet) para conectar físicamente el Router0 (Netflix) al Cloud-PT, igual que hiciste con el Wireless Router.

Ese mapeo interno es el paso que la mayoría de estudiantes olvida, así que revísalo con calma cuando lo hagas.

Dos cosas que noté en tu topología actual

1. La conexión entre el Switch1 y el Router0 (Netflix): tú mismo dijiste "conectados vía consola", y en la imagen ese cable se ve de color distinto (celeste/cyan) al resto de tus conexiones. En Packet Tracer, el cable de consola no transporta tráfico de red, es un cable especial que solo sirve para que un computador acceda a la terminal de configuración del dispositivo (como si conectaras un cable directo para escribirle comandos CLI), no para que pase información entre el switch y el router.

Mi pregunta para ti: ¿ese cable lo pusiste intencionalmente para configurar el router por consola, o crees que en realidad necesitas ahí un cable normal de datos (cobre straight-through) para que el switch y el router se comuniquen en la red? Piensa cuál de las dos cosas necesitas para que los servidores puedan efectivamente enviar tráfico hacia afuera.

2. El TV0: en esta segunda captura, no le veo ninguna línea de conexión (ni cableada ni la punteada inalámbrica que sí tenía Laptop y Smartphone). ¿Se te olvidó conectarlo, o fue una decisión de dejarlo fuera de la topología por ahora?

Resuelve esos dos puntos y ya puedes pasar a probar el Ping entre los dos entornos.


## Juicio sobre la IA: 

La IA fue de gran ayuda no porque no se conocieran conceptos técnicos sobre lo que hay detrás de una red sino por la parte más practica y sin ayudas del packet tracer. Yo personalmente venía de acabar el curso y si bien ya tengo varios conocimientos sobre el aplicativo, la mayoría de las actividades eran guiadas por lo que a la hora de realizar un ejercicio por mi cuenta tuve que recurrir a la IA para recordar esos conceptos que no habían quedado de todo claros.






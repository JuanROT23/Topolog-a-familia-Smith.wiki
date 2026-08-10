# Topología familia Smith y red SOHO

# Introducción: 
Para empezar a diseñar una topología red tenemos que estar bien informados que tipo de red vamos a realizar (SOHO, red de negocio o red mundial). En este caso especifico vamos realizar un red Small office ó Home office. Esta se refiere a una red de área local diseñada para pequeñas empresas. Como bien sabemos la familia Smith busca tener conexión tanto por cable como inalámbrica para poder acceder desde cualquier dispositivo que se encuentre en su casa, encajando perfectamente en el modelo que ofrece este tipo de red.

# Parte 1: Reconocimiento de componentes

### Conceptos claves para la estructuración y diseño de arquitectura: 

Tenemos que tener bien presente las capas del modelos TCP/IP con base ala estructura del OSI. En este caso nuestro diseño va a ir más enfocado en la visualización transporte de datos por medio de escenarios distintos (los servidores de netflix y la casa de los Smith). Para el apartado del diseño vamos a tener en cuenta tanto las funcionalidades de la capa 1, la capa 2 y la capa 3 (capa física, conexión de datos y red).

En este caso los elementos que identificamos fueron: 
* Routers
* Switches
* Cable

Teniendo en cuenta los componentes necesarios nos dispusimos a identificarlos en el aplicativo:

<img width="862" height="394" alt="Screenshot 2026-08-10 at 4 05 00 PM" src="https://github.com/user-attachments/assets/865ac548-9e8b-4b43-aced-58c252b44c8a" />



### Experiencia Luis Bonilla Patino:
En esta parte del laboratorio no solamente nos tenemos que fijar en que queremos hacer sino también en la estructura que conlleva cada escenario. En este caso yo logré identificar la complejidad en una pequeña escala de la diferencia de arquitectura entre una red empresarial como lo puede llegar a ser los servidores de cualquier empresa con una red pequeña. En este proceso no solo comprendí más a fondo el pensamiento que hay detrás de cada topología completa sino también entendí y profundice la información que hay detrás de cada simple modelo de router o switch, ya que como bien se puede observar en la imagen, no es lo mismo utilizar un router para la casa como uno para una planta de servidores ya que a nivel lógico no tendría sentido utilizar un router-switch como el que se empleo para la casa con el mecanismo inalámbrico ya que verdaderamente cada escenario presenta necesidades de capacidad diferentes y dispositivos diferentes por lo que es muy importante tener en cuenta este tipo de conceptos para las topologías simples.

**Uso de Claude** (Sonnet 5 - medio): 
> _Mensaje propio:_ 

"mira acá escogí los elementos que considero pertinentes para esta entrega."

<img width="463" height="222" alt="Screenshot 2026-08-10 at 4 24 00 PM" src="https://github.com/user-attachments/assets/a315e72f-f372-4ab5-9bd7-598c48c54d17" />

> _Respuesta de la IA:_ 

¡Buena selección! Se nota que entendiste bien la lógica de los 3 entornos. Vamos a revisar lo que tienes y afinar un par de detalles antes de que empieces a conectar cables.

Lo que veo bien

Centro de datos de Netflix (izquierda): Server0, Server1 y un Router0 (PT8200). Tiene sentido, dos servidores representando la infraestructura de Netflix, y un router que les da salida hacia afuera.

Internet: el Cloud-PT solo, como debía ser, sin nada más adentro.

Red de los Smith (derecha): PC0, Laptop0 (dispositivos cableados presumiblemente), TV0 y Smartphone0 (conectados por wireless, se ve la línea punteada), todo colgando de un HomeRouter-PT-AC (Wireless Router).

Lo que quiero que me expliques

Noto que en el lado de los Smith pusiste dos routers: el Router1 (PT8200) y el HomeRouter-PT-AC (Wireless Router). Esto puede estar muy bien pensado o puede ser una confusión, así que quiero que me digas: ¿por qué decidiste poner dos routers ahí, y qué función le asignarías a cada uno?

***

> _Mensaje propio:_ 

"claro imagino que el otro router debería de estar en el lado de los servidores a lo mejor un servidor por router pero no te podría sustentar la razón, siento que con un router funciona como representación, ahora obviamente creo que en la vida real no funciona tan simple y a lo mejor se usen como hasta 3, uno por cada servidor y otro que conecte los dos servidores"

> _Respuesta de la IA:_ 

Vas por buen camino en la intuición, pero aquí sí hay una idea que vale la pena corregir antes de que la lleves al simulador, porque te va a ahorrar trabajo innecesario.

Sobre "un router por servidor"

Recuerda algo que ya vimos: el router es un dispositivo de capa 3, su trabajo es decidir hacia dónde enrutar el tráfico entre redes distintas, no es necesario que cada dispositivo tenga su propio router.

Para conectar varios servidores que están en la misma red local (el mismo centro de datos), lo que necesitas es un switch (capa 2), no varios routers. El switch conecta Server0 y Server1 entre sí y hacia el router, y luego un solo router es el que decide cómo sale ese tráfico hacia el Cloud-PT (Internet).

Es exactamente el mismo patrón que usaste del lado de los Smith: no pusiste un router por cada dispositivo (PC, laptop, TV, smartphone), pusiste un solo dispositivo central que los conecta a todos y que además hace de salida hacia Internet. El centro de datos de Netflix, aunque es una empresa mucho más grande en la vida real, para efectos de esta actividad sigue la misma lógica de diseño: un punto de conexión central, un solo router de salida.

Sobre tu intuición de la vida real

Tienes razón en que en la vida real Netflix no usa "un router", usa arquitecturas mucho más complejas (múltiples routers, switches redundantes, firewalls, balanceadores de carga, todo distribuido en varios centros de datos alrededor del mundo). Pero para tu actividad, que te pide un "prototipo funcional", no un centro de datos real de Netflix, lo esperado es simplificar a la esencia del concepto: mostrar que el servidor puede comunicarse hacia el hogar de los Smith a través de Internet, no replicar la infraestructura real de Netflix.

Entonces tu estructura quedaría así
Lado Smith: PC, Laptop (cableados) + TV, Smartphone (inalámbricos) → todos al Wireless Router → Wireless Router al Cloud-PT
Lado Netflix: Server0, Server1 → conectados a un switch (o directo si son pocos) → al Router0 (PT8200) → Router0 al Cloud-PT

Con esto, el segundo router que tenías (PT8200) sí tiene un propósito claro, pero del lado de Netflix, no duplicado por servidor.

## Juicio a respuesta de la IA: 
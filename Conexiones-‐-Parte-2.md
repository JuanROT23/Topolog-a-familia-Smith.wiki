# Conexiones y Configuración Lógica - Parte 2: 

Para el inicio de este apartado intentamos identificar cuál es la mejor forma de hacer las conexiones físicas usando los componentes que sacamos en la primera fase.

Nosotros ya sabíamos qué partes debían estar conectadas entre sí; sin embargo, teníamos dudas frente a qué tipo de cable se tenía que utilizar (evidentemente acá en Packet Tracer, si bien se puede diseñar con base en factores del entorno como la interferencia, no tomamos en cuenta este tipo de posibles factores físicos en este laboratorio).

En este caso tomamos en cuenta un video [6], donde nos da más que nada una orientación de cómo debemos conectar cada dispositivo en nuestro laboratorio.

<img width="1098" height="461" alt="topologia" src="https://github.com/user-attachments/assets/781a2d3f-29cc-44a4-a14b-b4ccaea89c8b" />

## Proceso de cableado: 

1. Conectamos con un cable serial DCE los routers con nuestra CLOUD-PT, para simular los enlaces de larga distancia que daría un proveedor de internet.
2. Conectamos con un cable de cobre directo los siguientes elementos locales:

    * Routers con switches 
    * Switches con los servidores, el punto de acceso y la computadora de la casa.

***

Una vez conectado cada dispositivo de forma física, identificamos que ahora teníamos que configurar el direccionamiento lógico (esto para que cada dispositivo pueda realizar el proceso de la capa 3 del modelo OSI sin ningún problema). Definimos dos redes principales para los extremos:

> Red de la casa (Familia Smith):

192.168.1.0 (Puerta de enlace en el router: 192.168.1.1)

> Red de los servidores (Netflix):

200.100.50.0 (Puerta de enlace en el router: 200.100.50.1)

Por parte de Netflix, a los servidores se les asignó una dirección estática acorde a su red. Además, tomamos una decisión de diseño importante: separamos el servicio en dos servidores. Uno exclusivamente para alojar la página Web (HTTP) y otro que funciona como servidor DNS. El DNS es vital porque es el directorio que se encarga de traducir el nombre netflix.com a la dirección IP del servidor web para que la familia pueda acceder fácilmente.

<img width="862" height="493" alt="DNS" src="https://github.com/user-attachments/assets/9c8e0aef-1255-4f85-8be9-f4f00ce3d22c" />

Por parte de la casa, cada dispositivo de la familia se configuró mediante DHCP [5]. El DHCP se basa en un protocolo de asignación dinámica, esto para no tener que andar asignando a cada rato una dirección manual a nuestros dispositivos, tanto cableados como inalámbricos. Para facilitar esto en Packet Tracer sin usar tantos comandos de consola, agregamos un pequeño servidor local en la casa dedicado solo a repartir IPs de la red padre, entregando también la dirección del DNS de Netflix.

<img width="861" height="495" alt="dhcp" src="https://github.com/user-attachments/assets/4610de1b-abd0-44b5-be34-d2cd2de2f231" />

Adicionalmente, hay que destacar que le asignamos a todos los dispositivos una máscara de subred estándar de 255.255.255.0, la cual nos permite mantener nuestras redes locales bien definidas.

Finalmente, como la información debía viajar de la red de la casa hasta la red de Netflix pasando por la nube de Internet, tuvimos que investigar cómo conectar ambos mundos. En la Nube configuramos una tecnología llamada Frame Relay para crear un puente interno entre ambos cables seriales. Luego, a los routers les configuramos el enrutamiento (una ruta estática en Netflix y una ruta por defecto en la casa) para que los paquetes de datos supieran qué camino tomar para llegar a su destino y poder regresar.

<img width="863" height="493" alt="cloud" src="https://github.com/user-attachments/assets/e9e80f75-dfcf-436f-a63f-3e2570a88104" />


***


## Acta 2: Implementación y Configuración

Fecha: 11 de agosto de 2026

Lugar: Trabajo individual (Casa)

### Personas implicadas:

Luis Felipe Bonilla Patiño

### Objetivo del día:

Realizar la conexión física de todos los dispositivos, configurar las direcciones IP (Capa 3) y levantar los servicios necesarios (Nube, DNS, DHCP) para que las dos redes se puedan comunicar.

### Registro de actividades:

1. Cableado de los componentes: Basándome en la topología definida y los videos de apoyo, conecté los dispositivos usando cables seriales para la WAN (nube) y cables de cobre directos para la LAN.

Hora: 6:00 PM - 6:40 PM
Estado: Finalizado

2. Asignación de IPs y configuración de servidores: Configuré las direcciones IP de los routers y monté el servidor web de Netflix. Adicionalmente, agregué un servidor DNS y un servidor DHCP en la red de la casa para automatizar la entrega de IPs.

Hora: 7:00 PM - 8:10 PM
Estado: Finalizado

3. Configuración de Nube y Rutas: Configuramos el Frame Relay en la nube central y creamos las rutas estáticas en los routers para que los paquetes sepan cómo llegar a su destino.

Hora: 8:50 PM - 9:30 PM
Estado: Finalizado

### Decisiones tomadas:

#### Decisión 1: 

Agregar servidores dedicados para DHCP y DNS, además de configurar Frame Relay en la nube.

### Justificación: 

Como aún no hemos profundizado en estos temas en clase, separarlos en servidores gráficos facilitaba mucho el trabajo sin depender de tantos comandos de consola en los routers. Para la nube, fue necesario investigar para que funcionara como un Internet real.
Aprobado por: Luis Felipe Bonilla Patiño

### Novedades

#### Novedad 1: 

Al intentar configurar la Nube (Frame Relay), la interfaz gráfica de Packet Tracer no me dejaba cambiar la encapsulación de los puertos seriales en los routers.

#### Solución: 

Consulté con inteligencia artificial (Gemini) y tutoriales, donde entendí que tocaba entrar a la pestaña CLI del router y escribir el comando encapsulation frame-relay directamente en la interfaz.

### Pendientes:

Pruebas de funcionalidad y simulación de envío de paquetes (Asignado a: Juan Esteban Bustos Marín).
Grabación del video explicativo y sustentación del laboratorio.

### Validación y revisión:

Juan David Ortiz Rendón.

## Declaración de Uso de Inteligencia Artificial (IA)

En cumplimiento con las directrices del laboratorio, el equipo declara el uso de herramientas de Inteligencia Artificial como apoyo técnico y de redacción para la Fase 2 del reto.

1) IA Consultada

Se utilizó Gemini (modelo de Google) como asistente técnico y de estructuración de texto.

2) Transcripción de instrucciones enviadas (Prompts clave)

Para obtener asistencia técnica sobre temas que aún no se habían profundizado en clase (como enrutamiento y configuración de la nube) y para mantener la coherencia en la redacción de la Wiki.

3) Validación de la veracidad y aplicación en Cisco Packet Tracer

El equipo no copió la información de manera automática, sino que validó la asistencia de la IA mediante un proceso empírico de prueba y error en el simulador de la siguiente manera:

Servicios (DHCP y DNS): La IA nos sugirió que, para evitar comandos complejos de CLI (interfaz de línea de comandos) en el router, levantáramos un servidor dedicado para el DHCP en la casa y otro para el DNS en Netflix. Validamos esto encendiendo los servicios gráficamente y comprobando en la pestaña IP Configuration de la PC0 y el Smartphone0 que, efectivamente, recibían las IPs de forma automática.

Configuración de la Nube (Frame Relay): La IA nos indicó cómo configurar los DLCIs en el objeto Cloud-PT para conectar los puertos seriales. Al darnos cuenta de que la opción gráfica para cambiar la encapsulación no aparecía en los puertos Serial 2/0 de nuestros routers, la IA nos guió para usar el comando específico encapsulation frame-relay en el CLI.

Verificación final: Toda la teoría proporcionada por la IA fue comprobada cuando el equipo realizó un ping exitoso desde la red de la casa hasta el servidor web, y cuando el navegador de la PC0 logró resolver y abrir el dominio netflix.com, demostrando que las rutas estáticas y el protocolo Frame Relay estaban correctamente aplicados en nuestra topología.
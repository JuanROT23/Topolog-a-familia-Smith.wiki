# Conexiones y Configuración Lógica - Parte 2: 

Para el inicio de este apartado intentamos identificar cuál es la mejor forma de hacer las conexiones físicas usando los componentes que sacamos en la primera fase.

Nosotros ya sabíamos qué partes debían estar conectadas entre sí; sin embargo, teníamos dudas frente a qué tipo de cable se tenía que utilizar (evidentemente acá en Packet Tracer, si bien se puede diseñar con base en factores del entorno como la interferencia, no tomamos en cuenta este tipo de posibles factores físicos en este laboratorio).

En este caso tomamos en cuenta un video [6], donde nos da más que nada una orientación de cómo debemos conectar cada dispositivo en nuestro laboratorio.

<img width="1098" height="461" alt="topologia" src="https://github.com/user-attachments/assets/781a2d3f-29cc-44a4-a14b-b4ccaea89c8b" />

### Proceso de cableado: 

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

<img width="1288" height="737" alt="DNS" src="https://github.com/user-attachments/assets/96174205-6768-46c2-9d6f-3785b9b50edb" />

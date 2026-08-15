# Conexiones y Configuración Lógica - Parte 2: 

Para el inicio de este apartado intentamos identificar cuál es la mejor forma de hacer las conexiones físicas usando los componentes que sacamos en la primera fase.

Nosotros ya sabíamos qué partes debían estar conectadas entre sí; sin embargo, teníamos dudas frente a qué tipo de cable se tenía que utilizar (evidentemente acá en Packet Tracer, si bien se puede diseñar con base en factores del entorno como la interferencia, no tomamos en cuenta este tipo de posibles factores físicos en este laboratorio).

En este caso tomamos en cuenta un video [6], donde nos da más que nada una orientación de cómo debemos conectar cada dispositivo en nuestro laboratorio.

<img width="1085" height="352" alt="Screenshot 2026-08-13 at 10 53 43 AM" src="https://github.com/user-attachments/assets/05015ca2-6cf1-4b19-98e9-36461d17ab72" />

### Proceso: 

1. Conectamos con un cable serial los routers con nuestra CLOUD-PT
2. Conectamos con un cable de cobre directo los siguientes elementos: 

                                   * Routers con switches 

                                   * Switches con punto de acceso y dispositivos conectado por cable


***


Una vez conectado cada dispositivo identificamos que teníamos ahora que configurar cada dirección ip (esto para que cada dispositivo pueda realizar el proceso de las capa 3 sin ningún problema). Definimos dos redes. 

> Red de la casa:

192.168.1.1

> Red de los servidores:

200.100.50.1

Por parte de los servidores se les asigno una dirección acorde teniendo en cuenta su res padre y por parte de la casa cada dispositivo se configuro con una DHCP [5]. El DHCP se basa en un protocolo de direcciones dinámicas del host, esto para no tener que andar asignando a cada rato una dirección a nuestros dispositivos, tanto cableados como inalámbricos, y solamente le asigna una dirección IP dinámica teniendo en cuenta la red padre.

Adicionalmente hay que destacar que le asignamos a todos los dispositivos una mascara 
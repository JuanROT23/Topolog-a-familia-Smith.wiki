# Pruebas-Parte 3:

Después de implementar la topología y haber verificado que el diseño este bien configurado, empezamos a validar el proceso. La idea es comprobar que cualquier dispositivo que está dentro de la red LAN de la casa de los Smith pueda comunicarse con el servidor o centro de datos de Netflix, verificando que el flujo de datos siga el modelo OSI/TCP-IP. Para lograr esto, la validación la separamos en tres partes: 

* Verificar el direccionamiento de la IP y probar conectividad con el comando "ping".
* Analizar el recorrido de los paquetes utilizando el modo simulación.
* Probar la conectividad haciendo uso del Web Browser


***


1. Direccionamiento IP y conectividad con ping:

Primero, quisimos verificar que cada host dentro de la red de la casa Smith hayan recibido una IP con DHCP utilizando el comando "ipconfig" en el PC y en el Smartphone. Luego, validamos la conectividad de un extremo del diseño al otro, usando "ping" en el Command Prompt dirigiéndolo al servidor donde este el servicio web. Los resultados fueron los siguientes:

<img width="921" height="491" alt="image" src="https://github.com/user-attachments/assets/2d677571-6fe6-4d84-88f8-37693f929aec" />

<img width="921" height="486" alt="image" src="https://github.com/user-attachments/assets/1e6d07b7-de64-4a59-965f-cf2dac6d964f" />


Con los resultados se confirma que los dispositivos conocen la dirección de la puerta de enlace o "gateway". Con esto, cada host podrá enviar paquetes de una red de área local a otra. 

Al usar por primera vez el comando "ping" [7], se observó que tres de los cuatro paquetes llegaron correctamente. Esto no nos indica que haya una falla en la red o en la topología, es un comportamiento normal debido al protocolo ARP. Para poder encapsular el mensaje en una trama, cada dispositivo tiene que conocer la dirección MAC del siguiente salto, el cual se logra con una solicitud ARP [8]. Al volver a poner el mismo comando inmediatamente después tanto en el PC como en el Smartphone, los cuatro paquetes son recibidos, confirmando que hay conectividad con la red de servidores ya que el 100% de los paquetes son recibidos exitosamente. 


***


2. Recorrido de un PDU en el modo simulación:

Para verificar esto de manera visual y ver que el flujo de datos cumple el modelo OSI/TCP-IP, nosotros utilizamos la herramienta de Packet Tracer para generar PDU simples en el modo simulación. Para ello colocamos uno desde el PC y otro en el Server0, así observamos el recorrido del paquete y cómo cambia la información y las capas utilizadas en cada elemento de la topología.

<img width="1650" height="797" alt="image" src="https://github.com/user-attachments/assets/bebb94ce-416d-48e0-8b28-020cd1c84981" />


* En el PC, al hacer ping se hace un mensaje ICMP Echo Request [9] que es encapsulado en un encabezado IP. Luego, se envía hacia la dirección MAC de su gateway (Comportamiento de capa tres).

* En el switch, se recibe la trama y luego la reenvía sin cambiar el encabezado IP ni el mensaje. Esto es porque el switch maneja solo la capa dos, es decir, solo funciona con las direcciones MAC para decidir por cual puerto se reenvía.

* En el router el encabezado de capa dos cambia, ya que el paquete se re-encapsula para poder ser transferido por el cable serial hacia la nube (ISP). Aquí demostramos que el modelo OSI/TCP-IP funciona, pues la IP (capa tres) garantiza que el paquete llegue al destino y el encabezado (capa dos) cambia en cada salto según el medio físico que se esté utilizando.

* Por último en el Servidor se recibe la solicitud y con la información del PDU implementado se puede observar que la respuesta es un mensaje ICMP Echo Reply pero con la IP de origen y la de destino intercambiadas. Con esto nos damos cuenta que el servidor procesó la solicitud y dio una respuesta que es válida.

<img width="592" height="595" alt="image" src="https://github.com/user-attachments/assets/934925f5-c720-4d26-94a1-8cbcff79ad8e" />



***

3. Prueba de navegación Web:

Por último, queríamos validar que se cumpla lo que pedía Juanita Smith y su familia, navegar por el sitio web de "netflix.com" desde la casa. 

Para verificar esto, en el PC abrimos el Web browser (navegador web) y en la URL ponemos http://netflix.com. La página respondió correctamente ya que devolvió la respuesta del servidor previamente configurado con el servicio HTTP. Con esto también validamos que la configuración del DNS fue exitosa, pues el dominio fue traducido a la IP 200.100.50.1 del servidor.

<img width="921" height="480" alt="image" src="https://github.com/user-attachments/assets/dc466a30-f850-4093-8721-4cee06261c04" />



***

# Acta 3: Probar el diseño

### Primer Objetivo: 

Identificar los métodos de verificación que se van a utilizar para demostrar técnicamente que el diseño realizado en Packet Tracer funciona.

**Fecha:** 10 de agosto
**Lugar:** Campus de la Universidad de la Sabana
**Personas implicadas: ** Juan Esteban Bustos


**Registro de actividades:
**1. Adquir conocimientos:** Se investigo y se consultó los métodos mas efectivos para validar que los datos sean transferidos correctamente de una red a otra. 
**Hora:** 1:00pM - 4:00PM
**Estado:** Finalizado

**2. Selección de métodos de validación:*** Con lo investigado, se definió que utilizar el comando ping, el navegador web y usar PDU simples en el modo simulación de Packet Tracer son herramientas suficientes para validar el flujo de datos y observar el modelo OSI/TCP-IP.
**Hora:** 4:00PM - 5:00PM
**Estado:** Finalizado

### Segundo Objetivo: 
Se realizaron las pruebas previamente definidas y posteriormente se documentó y se tomó evidencia de los resultados.
**Fecha:** 13 de agosto
**Lugar:** Campus de la Universidad de la Sabana
**Personas implicadas: ** Juan David Ortiz, Juan Esteban Bustos

### Tercer Objetivo: 

Se acordó el día para grabar el video de 5 minutos que será enviado al profesor King para sustentar lo que se hizo en el laboratorio. 
**Fecha:** 14 de agosto
**Lugar:** Campus de la Universidad de la Sabana
**Personas implicadas: ** Juan David Ortiz, Juan Esteban Bustos y Luis Felipe Bonilla



### Decisiones tomadas: 
**Decisión 1:** Utilizar el comando ping, el navegador web y el modo Simulación como métodos principales de verificación.
> **Justificación:** En conjunto permiten validar tanto la conectividad real  como el comportamiento capa por capa del modelo OSI/TCP-IP.

**Decisión 2:** Grabar un video de sustentación de máximo 5 minutos.
> **Justificación:** Acordamos que el 14 de agosto íbamos a  complementar el informe (Wiki) con una demostración práctica y oral del diseño y su validación. Se decidió hacer el video por separado y luego juntar los videos para mayor flexibilidad y disposición del tiempo.
> **Aprobado por:** Juan David Ortiz, Juan Esteban Bustos y Luis Felipe Bonilla

### Novedades
**Novedad 1:** Al iniciar el laboratorio, no sabíamos cuáles herramientas de Packet Tracer eran las más adecuadas para demostrar el cumplimiento del modelo OSI/TCP-IP
> Solución: combinar el modo Real (ping, ipconfig, navegador web) con el modo Simulación (PDU Information), ya que evidencian tanto la conectividad como el análisis técnico por capas. Además, con las explicaciones en clase y dudas aclaradas con el Profesor King fue fácil solucionar esto.



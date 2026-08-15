Topología de red para la familia Smith.
Conexión de Netflix y Dispositivos.

# Introducción-Parte 1:

En este primer acercamiento buscamos entender más en profundidad que elementos necesitaríamos para poder realizar la comunicación entre redes (una de la casa y otra del servidor). 

Nuestro primer acercamiento fue en pensar acerca de como esta estructurada una red de tipo LAN (que sería la de la casa) y una red un pensada para una empresa, por ejemplo los servidores [3]. De acá rescatamos varias ideas de lo que aprendimos en nuestro curso de Cisco y lo explicado en clase y empezamos por identificar lo que nos pedía el problema para la casa de la familia Smith (solamente diseño, nada de lógica todavía). Entendimos que la red LAN es formada por 3 elementos esenciales: 

1. Router
2. Switch 
3. Punto de acceso

[1][2]

Estos tres elementos no solo nos ayudaban a conectar los dispositivos de la casa de los Smith sino también a entender el flujo de manejo de datos (modelos OSI - TCP/IP)[4]. Identificamos que por parte Cisco íbamos a hacer una estructuración más enfocada en 3 de las 7 capas. La capa 3 (direcciones lógicas), esta capa es fundamental porque es el inicio de todo nuestro flujo de los datos, acá llega tanto la data como la información de estas direcciones IP de destino y de origen. Seguidamente encontramos la capa 2 (direcciones físicas), en esta capa se añaden los encabezados de las direcciones MAC, que van directamente ubicadas en el hardware de cada dispositivo, esta capa es esencial también porque nos va ayudar a transmitir los datos entre dispositivos antes de llegar a la dirección final, y aunque no aplique para el laboratorio también se trabaja la detección de errores o el trailer. Finalmente encontramos la capa física, esta capa solamente va a representar las señales en bits u ondas por donde viajara nuestra data; para el caso concreto del laboratorio no la veremos tan plasmada, sin embargo es importante tenerla en cuenta a la hora de validar el flujo de nuestra data.


***


Una vez encontrado los datos claves procedimos a incorporar cada componente en nuestra hoja de packet tracer: 

<img width="669" height="369" alt="Screenshot 2026-08-12 at 7 35 55 PM" src="https://github.com/user-attachments/assets/49ce108d-d73a-48b6-811e-71e99b67af8d" />

En este primer acercamiento con el diseño identificamos varios factores de los escenario: 

1. Computadora 
2. Computadora portátil
3. Celular
4. Servidores

***

# Acta 1: Definición

**Fecha:** 4 de agosto de 2026

**Lugar:** Campus centra Universidad de la Sabana

**Personas implicadas: **

1. Juan Esteban Bustos Marín 
2. Juan David Ortiz

### Objetivo del día:

Identificar los componentes base de cada red, teniendo en cuenta su tipología, arquitectura y petición especifica para el diseño de la red en este escenario.

### Registro de actividades:

**1. Adquiriendo conocimientos:** Se avanzo primordialmente con el curso de Cisco packet tracer dado por el profesor King. Esto para poder identificar e ir conociendo que factores y que funcionalidades nos brinda la aplicación de Cisco. 

**Hora:** 9:00AM - 11:00AM

**Estado:** Finalizado

**2. Maquetación y familiarizado:** En esta actividad queríamos ir implementando nuestros conocimientos en la aplicación. Además se investigo en profundidad sobre los tipos de redes SOHO y empresarial y como diferencian.

**Hora:** 11:00AM - 12:00PM ; 2:00PM - 3:00PM

**Estado:** Finalizado

### Decisiones tomadas: 

**Decisión 1:** Separación de estructura de redes

> **Justificación:** Esto se implemento no solo por temas de estética sino también para temas de compresión; si bien estamos teniendo un refuerzo por medio de las clases del profesor King, consideramos primordial ir entendiendo el funcionamiento y la distribución de cada red.

> **Aprobado por:** Juan Esteban Bustos Marín

### Novedades

**Novedad 1:** Teníamos muchas dudas frente a la profundización de defición y caracterización que presente cada tipo de red y sus posibles protocolos a utilizar.

> Solución: Investigación profunda vía web y repaso general de lecturas de la clase.

### Pendiendes: 

1. Cablead de los componentes
2. Configuración de redes (IP's)
3. Pruebas de funcionalidad

### Validación y revisión: 

Luis Felipe Bonilla Patino.




# Pruebas-Parte 3:

Después de implementar la topología y haber verificado que el diseño este bien configurado, empezamos a validar el proceso. La idea es comprobar que cualquier dispositivo que está dentro de la red LAN de la casa de los Smith pueda comunicarse con el servidor o centro de datos de Netflix, verificando que el flujo de datos siga el modelo OSI/TCP-IP. Para lograr esto, la validación la separamos en tres partes: 

-Verificar el direccionamiento de la IP y probar conectividad con el comando "ping".
-Analizar el recorrido de los paquetes utilizando el modo simulación.
-Probar la conectividad haciendo uso del Web Browser

1. Direccionamiento IP y conectividad con ping:

Primero, quisimos verificar que cada host dentro de la red de la casa Smith hayan recibido una IP con DHCP utilizando el comando "ipconfig" en el PC y en el Smartphone. Luego, validamos la conectividad de un extremo del diseño al otro, usando "ping" en el Command Prompt dirigiéndolo al servidor donde este el servicio web. Los resultados fueron los siguientes:

<img width="921" height="491" alt="image" src="https://github.com/user-attachments/assets/2d677571-6fe6-4d84-88f8-37693f929aec" />




# Topología familia Smith y red SOHO

# Parte 2: 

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
> Ipv4: 192.168.25.60            
> Subnet mask: 250.250.250.0

Servidor 2

> Ipv4: 192.168.25.61            
> Subnet mask: 250.250.250.0


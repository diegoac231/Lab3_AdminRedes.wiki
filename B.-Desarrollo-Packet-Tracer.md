### Introducción
Como es solicitado, esta tercera tercera entrega es con la continuación de la entrega #2 del corte pasado. Por lo tanto se inicia con la topologia de red que se ha venido trabajando:

![image](https://github.com/diegoac231/Lab3_AdminRedes/assets/125577841/3f70a931-af3c-45c1-a46e-95b61653019a)

1. Y como es solicitado en el primer numeral, se inicia con la modificación de la configuración de la topología con el estándar SNMP. Estándar de gestion de red para ambas "Intranets".

Para tener un poco de contexto, este estandar es un protocolo basado en la IP (Internet Protocol) y de capa de aplicación, que permiter gestion de una manera efectiva una red por medio de intercambio de información en dispositivos habilitados para ello. Por lo tanto el paso a seguir es realizar la respectiva habilitación en cada intranet de los dispositivos presentes.

A) Para la configuración del protocolo estándar SNMP se utilizaron los siguientes comandos en los routers de cada intranet (Bogotá y Madrid)
* snmp-server community leer RO
* snmp-server community escribir RW

Estos realizan la habilitación de la lectura (get) y escritura(set) de los dispositivos monitoreados.

Y para que solo los PCs pertenecientes a redes internas puedan acceder al protocolo se usa el siguiente comando dentro de la ACL (Acces Control List) asignada a la subinterfaz perteneciente a la vlan de invitados:

* deny udp any any eq snmp

Lo que deniega cualquier Ip a usar snmp.

A continuación su respectiva validación:

![image](https://github.com/diegoac231/Lab3_AdminRedes/assets/125577841/409f1f1b-17da-4a28-a044-0774b2069c7e)

B) Para la configuración del soporte de comunicación segura entre Intranets...

2)	No se requirieron más servicios
3)	Validaciones 1ª:
 
Siendo 2001:1200:A5:1::1 la dirección del router se usó el método get para obtener información sobre dispositivo sobre ubicación. A continuación, se usará el método set para establecer una:
 

En este ejemplo se usó el método set para cambiar de valor de la ubicación de nulo a “Hello World!!!”


4)…
5) Validaciones conectividad
Intervlan bogota
 

Intervlan Madrid
 
 Validacion conectividad Entre intranets (Bogota y Madrid) y tunneling
 


Y finalmente validaciones pagina web en la zona DMZ

Bogota:
PCs se interno no pueden acceder desde http
 
Pero si desde https
 

Madrid:
PCs de la subred invitados no pueden acceder desde https
 
Pero si desde http


### Desarrollo




### Conclusiones

Con esta practica se pudo afianzar conceptos pasados en los cuales se tuvo dificultades y permitio este importante acercamiento a IPV6 que dia a dia esta mas presente. La practica de EIGRP O OSPF son conceptos que aun cuestan llevar a la practica y se esperan ser dominados en un futuro.



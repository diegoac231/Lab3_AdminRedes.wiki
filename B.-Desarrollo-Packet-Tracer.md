### Introducción
Como es solicitado, esta tercera tercera entrega es con la continuación de la entrega #2 del corte pasado. Por lo tanto se inicia con la topologia de red que se ha venido trabajando:

![image](https://github.com/diegoac231/Lab3_AdminRedes/assets/125577841/3f70a931-af3c-45c1-a46e-95b61653019a)



### Desarrollo


1. Y como es solicitado en el primer numeral, se inicia con la modificación de la configuración de la topología con el estándar SNMP. Estándar de gestion de red para ambas "Intranets".

Para tener un poco de contexto, este estandar es un protocolo basado en la IP (Internet Protocol) y de capa de aplicación, que permiter gestion de una manera efectiva una red por medio de intercambio de información en dispositivos habilitados para ello. Por lo tanto el paso a seguir es realizar la respectiva habilitación en cada intranet de los dispositivos presentes.

A) Para la configuración del protocolo estándar SNMP se utilizaron los siguientes comandos en los routers de cada intranet (Bogotá y Madrid)
* snmp-server community leer RO
* snmp-server community escribir RW

Estos realizan la habilitación de la lectura (get) y escritura(set) de los dispositivos monitoreados.

Y para que solo los PCs pertenecientes a redes internas puedan acceder al protocolo se usa el siguiente comando dentro de la ACL (Acces Control List) asignada a la subinterfaz perteneciente a la vlan de invitados:

* deny udp any any eq snmp

Lo que deniega cualquier Ip a usar snmp.

B) Para la configuración del soporte de comunicación segura entre Intranets. La pagina de CISCO nos proporciona una guía para realizar esta "VPN" llamada "Configuración de un túnel IPSec entre routers con subredes LAN duplicadas." Sin embargo, la guia presentada muestra un ejemplo unicamente con IPv4, por lo que para nuestra red con IPv6 surgira distintos cambios.

Esencialmente se compone de tres elementos 
* IKE
* Ipsec 
* Encrypt traffic (ISAKMP)

Para IKE se utilizara los siguientes comandos.

* R1_BOG#conf t
* Enter configuration commands, one per line.  End with CNTL/Z.
* R1_BOG(config)#crypto isakmp policy 10
* R1_BOG(config-isakmp)#encryption 3des
* R1_BOG(config-isakmp)#group 2
* R1_BOG(config-isakmp)#authentication pre-share
* R1_BOG(config-isakmp)#exit
Esta configuración se realiza de igual manera en R2_MADRID y se establece la misma constraseña con la dirección, sin embargo, en nuestro caso al colocar nuestra dirección IPv6 no reconoce el comando cuando en los diversos foros y paginas si lo hacen.
R1_BOG(config)#crypto isakmp key 0 ipsecvpn address ipv6 2001:1200:A5::/48

Se continua con la configuración del IPsec

* R1_BOG(config)#crypto ipsec transform-set ipv6_tran esp-3des esp-sha-hmac
* R1_BOG(cfg-crypto-trans)#mode tunnel
* R1_BOG(cfg-crypto-trans)#exit
* R1_BOG(config)#crypto ipsec profile ipv6_ipsec_pro ……(This transform set need to bind in VTI step4)
* R1_BOG(ipsec-profile)#set transform-set ipv6_tran
* R1_BOG(ipsec-profile)#exit

y finalizamos con el perfil ISAKMP para IPv6 y tunel ipsec con el contabamos desde el esquema.

* R1_BOG(config)#crypto isakmp profile 3des
* % A profile is deemed incomplete until it has match identity statements
* R1_BOG(conf-isa-prof)#self-identity address ipv6
* R1_BOGconf-isa-prof)#match identity address ipv6 2001:1200:A5:1::1
* R1_BOG(conf-isa-prof)#keyring default
* R1_BOG(conf-isa-prof)# exit
* R1_BOG(config)#

* R1_BOG(config)#int tunnel 1
* R1_BOG(config-if)#ipv6 enable
* R1_BOG(config-if)#ipv6 address 2001:1200:A5:1::1
* R1_BOG(config-if)#tunnel source 1001::1/64
* R1_BOG(config-if)#tunnel destination 1001::2/64
* R1_BOG(config-if)#tunnel mode ipsec ipv6
* R1_BOG(config-if)#tunnel protection ipsec profile ipv6_ipsec_pro
* *Mar  1 01:32:30.907: %CRYPTO-6-ISAKMP_ON_OFF: ISAKMP is ON
* R1_BOG(config-if)#exit


2) Para la realización del laboratorio. No se vio la necesidad de implementar mas servicios.

3) Validaciones 1a:
 A continuacion se muestra la interfaz del MIB browser de un PC dentro de la red Internal y se obtiene informacion sobre syslocation del router R1_BOG


![image](https://github.com/diegoac231/Lab3_AdminRedes/assets/125577841/409f1f1b-17da-4a28-a044-0774b2069c7e)

Siendo 2001:1200:A5:1::1 la dirección del router se usó el método get para obtener información sobre dispositivo sobre ubicación. A continuación, se usará el método set para establecer una:

![image](https://github.com/diegoac231/Lab3_AdminRedes/assets/125577841/e6c65ed0-fac2-410d-9c75-ba722a2dd240)

En este ejemplo se usó el método set para cambiar de valor de la ubicación de nulo a “Hello World!!!”


5) Validaciones conectividad entre los nodos terminales de cada Intranet.
Intervlan bogota
 
![image](https://github.com/diegoac231/Lab3_AdminRedes/assets/125577841/0ac5c870-9450-48e7-859d-d0fa8a0c8f3d)

Intervlan Madrid

![image](https://github.com/diegoac231/Lab3_AdminRedes/assets/125577841/28b68341-5e83-45f3-84de-09d817bde50e)

Validacion conectividad Entre intranets (Bogota y Madrid) y tunneling

![image](https://github.com/diegoac231/Lab3_AdminRedes/assets/125577841/731ea612-54d1-4194-985c-b5610a8aad56)

Y finalmente validaciones pagina web en la zona DMZ

![image](https://github.com/diegoac231/Lab3_AdminRedes/assets/125577841/9712c4fe-50f8-4676-b47a-4d2a3e11daa9)

Bogota:
PCs se interno no pueden acceder desde http

![image](https://github.com/diegoac231/Lab3_AdminRedes/assets/125577841/dc58ed61-bfde-4192-bb77-bb9f50a7368c)

Pero si desde https

![image](https://github.com/diegoac231/Lab3_AdminRedes/assets/125577841/cb22c25a-4ceb-4541-93e1-19a178688829)

Madrid:
PCs de la subred invitados no pueden acceder desde https

![image](https://github.com/diegoac231/Lab3_AdminRedes/assets/125577841/9353e67a-32f0-4ab9-b06b-610b26cc0bf2)

Pero si desde http

![image](https://github.com/diegoac231/Lab3_AdminRedes/assets/125577841/6ba2c212-e326-4e89-b4d1-45d7fc48c796)



### Conclusiones

Para esta parte del proyecto se requeria la implementacion del protocolo snmp para la gestion de dispotivos dentro de una intranet. Se creo un servidor snmp dentro de cada router que permitia obtener informacion y modificar numeros MIB de dispositivos y para que solo la subred internal usara el servicio se implementaron listas de acceso para controlar el trafico.

Con esta practica se pudo afianzar conceptos pasados en los cuales se tuvo dificultades y permitio este importante acercamiento a IPV6 que dia a dia esta mas presente. La practica de EIGRP O OSPF son conceptos que aun cuestan llevar a la practica y se esperan ser dominados en un futuro.



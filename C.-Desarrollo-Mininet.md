# Introducción

## Instalación:

### Herramientas 

Para la instalación de mininet haremos uso de 3 herramientas:

-Vagrant

-Virtual box

-Visual studio Code

### Linea de comandos para para obtener Vagrantfile
Una vez instalados en nuestra linea de comandos cmd ingresaremos lo siguiente:

mkdir C:\Users\Admin\Vagrant

C:\Users\Admin\Vagrant>set VAGRANT_HOME=C:\Users\Admin\Vagrant

C:\Users\Admin\Vagrant>set VAGRANT_DOTFILE_PATH=C:\Users\Admin\Vagrant

C:\Users\Admin\Vagrant>echo %VAGRANT_HOME%

--C:\Users\Admin\Vagrant

-C:\Users\Admin\Vagrant>vagrant box add ubuntu/focal64

-C:\Users\Admin\Vagrant>vagrant init ubuntu/focal64

-C:\Users\Admin\Vagrant>vagrant plugin install vagrant-vbguest


Verificamos que se encuentre el Vagrantfile: 

C:\Users\Admin\Vagrant>dir


C:\Users\Admin\Vagrant>vagrant up

Verificamos que este corriento nuestro virtualbox:

C:\Users\Admin\Vagrant>vagrant global-status

Una vez activado y este funcionando activamos el comando ssh, hacemos unas pruebas con nano y salimos

### Configuración ssh

C:\Users\Admin\Vagrant>ssh

vagrant@ubuntu-focal:~$ exit

logout

Connection to 127.0.0.1 closed.


Vemos la configuracion para poder implementarlo en visual studio code:

C:\Users\Admin\Vagrant>vagrant ssh-config

![img2](https://github.com/diegoac231/Lab3_AdminRedes/assets/101238265/0048c87b-3f13-4ee0-a36f-ca7e80137c09)

Pegamos nuestros datos y activamos nuestro navegador remoto

![img1](https://github.com/diegoac231/Lab3_AdminRedes/assets/101238265/6c73d0d2-7182-490b-a647-b0734b1bbddc)

Instalamos librerias básicas y actualizaciones:

vagrant@ubuntu-focal:~$ sudo apt-get install mininet

vagrant@ubuntu-focal:~$ sudo apt-get install git

vagrant@ubuntu-focal:~$ sudo apt-get update

vagrant@ubuntu-focal:~$ sudo apt update

vagrant@ubuntu-focal:~$ sudo apt install python3

vagrant@ubuntu-focal:~$ sudo apt update

vagrant@ubuntu-focal:~$ sudo apt install python

vagrant@ubuntu-focal:~$ sudo apt-get install python-tk

vagrant@ubuntu-focal:~$ sudo apt update

vagrant@ubuntu-focal:~$ sudo apt install -y git make

vagrant@ubuntu-focal:~$ cd mininet/

vagrant@ubuntu-focal:~$ git checkout -b mininet-2.3.0 2.3.0

vagrant@ubuntu-focal:~/mininet$ sudo util/install.sh -a

vagrant@ubuntu-focal:~/mininet$ cd ..

vagrant@ubuntu-focal:~$ mininet/util/install.sh

vagrant@ubuntu-focal:~$ git clone https://github.com/mininet/mininet

vagrant@ubuntu-focal:~$ sudo mn --switch ovsbr --test pingall (Esto es para comprobar que esta funcionando)

vagrant@ubuntu-focal:~$ /project-2/topos$ sudo mn -c // limpia las configuraciones de Mininet

vagrant@ubuntu-focal:~$ sudo service openvswitch-switch restart //reinicia el servicio OpenvSwitch.

vagrant@ubuntu-focal:~$ cat topology.py //Para ver el codigo python

 vagrant@ubuntu-focal:~$ nano topology.py //Para editar el codigo python
	Ctrl + O + enter //Guardar cambios
	Ctrl + X //Salir del editor
	En algunos casos, nano te pedirá confirmación para guardar los cambios. Responde "Y" (Sí) y presiona Enter

vagrant@ubuntu-focal:~$ sudo mn --custom ./topology.py --topo tutorialTopology --switch ovsk --controller=remote,ip=127.0.0.1,port=6653

### Verificación funcionamiento: 

![img3](https://github.com/diegoac231/Lab3_AdminRedes/assets/101238265/9bf50f54-6cf7-4a27-b1c0-c9d6958bc107)

### Comandos básicos

mininet> net //Ver todas las conexiones entre hosts

mininet> links // Conexiones entre cada uno de los dispositivos

mininet> help //Te dice los comandos basicos

mininet> nodes //Te dice los nodos conectados

mininet> dump //Nos dice los nodos y más profundidad de eso

mininet> h1 ps -a //Lista de procesos a h1

mininet> h1 ping -c 1 h2 //Le transmite h1 a h2 un paquete y ve el ping

mininet> h1 ping -c 5 h8 //Le transmite 5 paquetes de h1 a h8 y ve el ping

mininet> pingall //Hace ping a todos 

mininet> ping pair //Conexion entre dos

mininet> link s1 h1 down //Desactiva la conexion entre host1 y switch1

mininet> link s1 h1 up //Activa

mininet> iperf //Permite ver el ancho de banda

mininet> xterm h1 //Abre una interfaz de CLI al host1

mininet> h1 ifconfig -a //Dice toda la configuracion de un host

mininet> net //Dice todas las conexiones

^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

mininet> exit

vagrant@ubuntu-focal:~/tutorial-mininet$ sudo mn --topo linear,4 //Hace una topologia lineal

con 4 host

^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

mininet> exit

vagrant@ubuntu-focal:~/tutorial-mininet$ sudo mn --topo tree,depth=2 //Hace una topologia 

de arbol con profundidad 2

^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

mininet> exit

vagrant@ubuntu-focal:~/tutorial-mininet$ sudo mn --topo single //Hace una topología singular

^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

mininet> exit

vagrant@ubuntu-focal:~/tutorial-mininet$ sudo mn --topo single,5 //Hace una topología 

singular con 5 hosts

^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

cat topology.py //Para ver el codigo python

nano topology.py //Para editar el codigo python
	Ctrl + O + enter //Guardar cambios
	Ctrl + X //Salir del editor
	En algunos casos, nano te pedirá confirmación para guardar los cambios. Responde "Y" (Sí) y presiona Enter

sudo mn --custom ./topology.py --topo tutorialTopology --switch ovsk --controller=remote,ip=127.0.0.1,port=6653


### Desarrollo
Para el desarrollo de esta práctica, se hizo clonación del repositorio propuesto:
![img7](https://github.com/diegoac231/Lab3_AdminRedes/assets/101238265/a8df071a-ed5a-44e7-be83-ffa5f715503c)

cd ~/

git clone https://gitlab.cs.washington.edu/561p-course-staff/project-2-starter project-2

Una vez clonado creamos sus enlaces:

cd /home/vagrant/project-2

./bootstrap-p2.sh

![img4](https://github.com/diegoac231/Lab3_AdminRedes/assets/101238265/54cdfd5b-5ea2-49f1-a08e-6dbbc9149c82)

Dentro de cada directorio vamos a encontrar los respectivos archivos que vamos a trabajar:
#### Archivo esqueleto

![img5](https://github.com/diegoac231/Lab3_AdminRedes/assets/101238265/1c1bcb18-4331-4e46-8a00-dcd5ea725094)

Dentro de este mismo se le agregaron principalmente algunas modificaciones al switch cores21, dando todas las implementaciones solicitadas para  bloquear

todo el tráfico IP de hnotrust1 a serv1, permitir que los hosts habituales ( h10 , h20 , etc.) se comuniquen con hnotrust1 e impedir que Internet 

descubra nuestras direcciones IP internas, queremos bloquear todo el tráfico ICMP desde hnotrust1 a los hosts habituales ( h10 , h20 , etc.) y serv1.

![cores21implementado](https://github.com/diegoac231/Lab3_AdminRedes/assets/101238265/4c06058a-13ef-48a5-8e71-698c9cf28d42)

Con las siguientes configuraciones:

Bloquear todo el tráfico IP de hnotrust1 a serv1

![bloqueoTraficoTrustServer](https://github.com/diegoac231/Lab3_AdminRedes/assets/101238265/fa594193-7247-42dc-a534-3f6176c8d0e4)

Permitir que los hosts habituales

![permitirTraficoHosts](https://github.com/diegoac231/Lab3_AdminRedes/assets/101238265/7bce0424-2ab1-466b-b9cc-e12160fe75ac)

Bloqueo Internet

![bloqueoICMP](https://github.com/diegoac231/Lab3_AdminRedes/assets/101238265/e8bd77eb-96a2-41b5-8469-d64f90399ef7)



#### Archivo de topología

![img6](https://github.com/diegoac231/Lab3_AdminRedes/assets/101238265/1ec8c9aa-d5f6-448d-8fed-bac29ceec37c)

Dentro de esta topología, una vez implementados nuestros códigos obtuvimos estos resultados:

Links:

![links](https://github.com/diegoac231/Lab3_AdminRedes/assets/101238265/8abd6300-8cf8-4377-b9e2-ccc9284dd4c8)

Net:

![net](https://github.com/diegoac231/Lab3_AdminRedes/assets/101238265/257b8985-487c-47e8-b700-3f427bd4cd6d)

Pingall:

![pingall](https://github.com/diegoac231/Lab3_AdminRedes/assets/101238265/1f925eb9-94bd-4a97-a503-a78a961d845d)
 


### Conclusiones

Tras la elaboración de este trabajo, nos pudimos dar cuenta de las configuraciones básicas para el uso de mininet, además de retroalimentar nuestros 

conocimientos sobre linux y python, sin embargo, los resultados no fueron los esperados, esto debido a que en la red empresarial propuesta no se pudieron 

cumplir los retos, ya que si bien podiamos ver los comandos básicos entre hosts, switches y servidor, los resultados que arrojaban en cuestiones de 

conexión, no fueron los  establecidos, dejandonos con muchas preguntas sobre la implementación que se hizo y sobre los posibles fallos que se tuvieron. 



### Introducción

## Instalación:

Para la instalación de mininet haremos uso de 3 herramientas:

-Vagrant

-Virtual box

-Visual studio Code


Una vez instalados en nuestra linea de comandos cmd ingresaremos lo siguiente:

mkdir C:\Users\Admin\Vagrant

C:\Users\Admin\Vagrant>set VAGRANT_HOME=C:\Users\Admin\Vagrant

C:\Users\Admin\Vagrant>set VAGRANT_DOTFILE_PATH=C:\Users\Admin\Vagrant

C:\Users\Admin\Vagrant>echo %VAGRANT_HOME%

-C:\Users\Admin\Vagrant

-C:\Users\Admin\Vagrant>vagrant box add ubuntu/focal64

-C:\Users\Admin\Vagrant>vagrant init ubuntu/focal64

-C:\Users\Admin\Vagrant>vagrant plugin install vagrant-vbguest


Verificamos que se encuentre el Vagrantfile: 

C:\Users\Admin\Vagrant>dir

 El volumen de la unidad C es Windows

 El número de serie del volumen es: E640-AF02


 Directorio de C:\Users\Admin\Vagrant dir


* 13/11/2023  03:46 p. m.    <DIR>          .

* 13/11/2023  03:46 p. m.    <DIR>          ..

* 13/11/2023  03:45 p. m.    <DIR>          boxes

* 13/11/2023  03:41 p. m.    <DIR>          data

* 13/11/2023  03:41 p. m.    <DIR>          gems

* 13/11/2023  03:41 p. m.             1,675 insecure_private_key

* 13/11/2023  03:41 p. m.    <DIR>          insecure_private_keys

* 13/11/2023  03:46 p. m.               245 plugins.json

* 13/11/2023  03:41 p. m.    <DIR>          rgloader

* 13/11/2023  03:41 p. m.                 3 setup_version

* 13/11/2023  03:45 p. m.    <DIR>          tmp

* 13/11/2023  03:46 p. m.             3,465 Vagrantfile

               4 archivos          5,388 bytes

               8 dirs  754,355,322,880 bytes libres


C:\Users\Admin\Vagrant>vagrant up

Verificamos que este corriento nuestro virtualbox:

C:\Users\Admin\Vagrant>vagrant global-status

id       name    provider   state   directory

------------------------------------------------------------------------

4263a02  default virtualbox running C:/Users/Admin/Vagrant


Una vez activado y este funcionando activamos el comando ssh, hacemos unas pruebas con nano y salimos

C:\Users\Admin\Vagrant>ssh

vagrant@ubuntu-focal:~$ exit

logout

Connection to 127.0.0.1 closed.



Vemos la configuracion para poder implementarlo en visual studio code:

C:\Users\Admin\Vagrant>vagrant ssh-config

Host default

  HostName 127.0.0.1

  User vagrant

  Port 2222

  UserKnownHostsFile /dev/null

  StrictHostKeyChecking no

  PasswordAuthentication no

  IdentityFile C:/Users/Admin/Vagrant/machines/default/virtualbox/private_key

  IdentitiesOnly yes

  LogLevel FATAL

  PubkeyAcceptedKeyTypes +ssh-rsa

  HostKeyAlgorithms +ssh-rsa


![image](https://github.com/diegoac231/Lab3_AdminRedes/assets/125577841/3f70a931-af3c-45c1-a46e-95b61653019a)

### Desarrollo




### Conclusiones
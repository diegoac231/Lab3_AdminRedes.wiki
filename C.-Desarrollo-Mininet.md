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

--C:\Users\Admin\Vagrant

-C:\Users\Admin\Vagrant>vagrant box add ubuntu/focal64

-C:\Users\Admin\Vagrant>vagrant init ubuntu/focal64

-C:\Users\Admin\Vagrant>vagrant plugin install vagrant-vbguest


Verificamos que se encuentre el Vagrantfile: 

C:\Users\Admin\Vagrant>dir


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

![img1](https://github.com/diegoac231/Lab3_AdminRedes/assets/101238265/6c73d0d2-7182-490b-a647-b0734b1bbddc)

### Desarrollo




### Conclusiones
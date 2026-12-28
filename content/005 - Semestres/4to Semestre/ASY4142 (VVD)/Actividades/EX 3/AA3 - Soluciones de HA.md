# Info

Descripcion: Implementar una solución de alta disponibilidad para un sistema de comunicaciones Asterisk/Issabel.

# Actividad

**Implementación Alta Disponibilidad para Servicios de Comunicaciones Issabel**

**1. Creación de Nodos Issabel**

Cree una imagen clonada de su server Issabel en VirtualBox o VMware. Realice los siguientes ajustes sobre las 2 máquinas virtuales de Issabel, las que en nuestro esquema de alta disponibilidad constituirán el Nodo 1 y Nodo 2:
- Sistemas Issabel
	- CPU: 2 núcleos
	- RAM: 1GB
	- D.D.: 8GB
	- DD DRBD: 4GB
- Nombres Servidores
	- Issabel1
	- Issabel2

Definimos en Red el Adaptador 2 como el común entre los 2 Nodos (No olvide renovar la MAC en al menos un Nodo)

IPs
- Direccionamiento de los Servers a su conexión a Internet (eth0)
	- Issabel1: 201.0.100.180
	- Issabel2: 201.0.100.181
- Direccionamiento IP de los Servers en su conexión común (eth2)
	- Issabel1: 20.20.20.10
	- Issabel2: 20.20.20.20
- IP virtual flotante

Habilite la interfaz eth2, ingrese en la configuración de red en cada Server usando el comando: `nmtui`

Editen las interfaces y habiliten en direccionamiento de eth2

> [!TIP] Recuerda DHCP en ETH0
> el direccionamiento de eth0 lo obtiene del dhcp de la red interna. En este caso es conveniente que habilite IP Fija, para ello (revise el rango del dhcp para que asigne IPs fuera de dicho rango)

Verifique en los servidores Issabel
- Host: `issabel.local`
- Default Gateway: `20.20.20.1`
- Gateway Device: `eth2`
- Primary DNS: `192.168.100.1`

**Instalar y configurar DRBD (todo lo que sigue aplica a los 2 server)**

Chequee la Creación de los discos duras de drbd en cada nodo (4GB): `fdisk -l`

Chequear salida Internet: (no podrá continuar si esto no ocurre): `ping www.google.com`

Actualizar servidor (esto puede durar varios minutos): `yum -y update`

**1. Editar los nombres de los hosts de Issabel**

Ingrese y edite el archivo host en cada server: `micro /etc/hosts` (Vaya al final y anote la IP de la conexión en común de cada uno)
```
127.0.0.1 		localhost localhost.localdomain .localdomain4
::1      		localhost localhost.localdomain localhost6
127.0.0.1 		localhost issabel.local
20.20.20.10 	issabel1 issabel1.local
20.20.20.20 	issabel2 issabel2.local
```

Confirme que desde cada Server tiene ping hacia el otro a través de la eth2: `ping issabel2`

*Evidencia 1*
- Capture imagenes de ambos server con la configuración de la eth2 (use ifconfig)
- Capture imágenes de ambos server con ping hacia el dominio del otro.

**2. Levantando DRBD**

Editamos los repositorios e instalamos los paquetes necesarios. Creamos el siguiente archivo con los siguientes contenidos: `micro /etc/yum.repos.d/drbdlink.repo` con el siguiente contenido
```
[drbdlink] 
name=Drbdlinks 
baseurl=http://archives.fedoraproject.org/pub/archive/epel/7/x86_64/
enable=1
gpgcheck=0
```

y luego actualizamos los repositorios: `yum repolist all`

**3. Instalamos los siguientes paquetes PACEMAKER y COROSYNC**

Instalamos las llaves de elrepo
```
rpm –import https://www.elrepo.org/RPM-GPG-KEY-elrepo.org
```

Instalas el repositorio de elrepo
```
rpm -Uvh http://www.elrepo.org/elrepo-release-7.0-3.el7.elrepo.noarch.rpm
```

Instala los paquetes
```
yum install -y corosync pcs pacemaker resource-agents drbd84-utils kmod-drbd84 
drbdlinks git
```

**4. Crear el Siguiente Archivo de Configuración para Monitoreo del Servidor APACHE**

Creamos un archivo en los dos servidores en el directorio /etc/httpd/conf.d con el nombre de `/etc/httpd/conf.d/serverstatus.conf` y que contenga
```
Listen 127.0.0.1:80 
<Location /server-status> 
SetHandler server-status 
Order deny,allow 
Deny from all 
Allow from 127.0.0.1 
</Location>
```

Comentamos el Puerto 80 para no tener problemas cuando realicemos el monitoreo (en ambos servers) en `/etc/httpd/conf/httpd.conf` con el siguiente comando
```
sed -i "s/Listen/#Listen/" /etc/httpd/conf/httpd.conf
```

Comentamos la linea RewriteRule en el archivo
```
sed -i "s/RewriteRule/#RewriteRule/" /etc/httpd/conf.d/issabel.conf
```

**5. Agregamos la IP virtual y puerto por donde va a escuchar el http**

Agregamos la IP virtual y puerto que escuchara http
```
echo "Listen 201.0.100.183:80"|tee --append /etc/httpd/conf/httpd.conf 
```

Creamos la particion en el segundo disco
```
fdisk /dev/xvdb 
mkfs.xfs /dev/xvdb1 
dd if=/dev/zero bs=1M count=1 of=/dev/xvdb1; sync
```

Editamos el archivo `/etc/drbd.d/global_common.conf`, y agregamos lo siguiente en la opcion net: 
```
net { 
	protocol C; 
    after-sb-0pri discard-younger-primary; 
    after-sb-1pri discard-secondary; 
    after-sb-2pri call-pri-lost-after-sb; 
```

Creamos el archivo `/etc/drbd.d/drbd0.res`, con el siguiente contenido: 
```
resource drbd0 {
disk /dev/xvdb1;
device /dev/drbd0;
meta-disk internal;
on issabel1.security.net.co {
address 20.20.20.10:7789;
}
on issabel2.security.net.co {
address 20.20.20.20:7789;
}
}
```

**6. Creamos el recurso drbd0**

Crea el recurso
```
drbdadm create-md drbd0
```

Arranca el servicio
```
drbdadm up drbd0
```

Levanta como primario solo en el servidor Primario
```
drbdadm primary --force drbd0
```

Revisa si esta funcionando
```
cat /proc/drbd
```

Dale formato al recurso compartido
```
mkfs.xfs /dev/drbd0
```

**7. Creamos el directorio a donde se va a montar la particion compartida**

Crea la carpeta
```
mkdir /datos
```

Bajamos los servicios para que no arranque con el servidor (en ambos Server):
```
systemctl stop httpd.service
systemctl stop asterisk.service
systemctl stop dahdi.service
systemctl stop issabel-portknock.service
systemctl stop issabel-updaterd.service
systemctl stop hylafax.service
systemctl stop iaxmodem.service
systemctl stop mariadb.service

systemctl disable httpd.service
systemctl disable asterisk.service
systemctl disable dahdi.service
systemctl disable issabel-portknock.service
systemctl disable issabel-updaterd.service
systemctl disable hylafax.service
systemctl disable iaxmodem.service
systemctl disable mariadb.service
```

**Configuración del Cluster HA**

Creamos la Password para el Usuario Ha Cluster
```
echo P@ssw0rd1 | passwd --stdin hacluster
```

Arrancamos el servicio (en ambos)
```
systemctl start pcsd
```

Autenticamos en los dos servidores

Conexion del Cluster (Solo en el principal)
```
pcs cluster auth issabel1 issabel2 -u hacluster -p P@ssw0rd1
```

Creamos el cluster con el nombre "`asterisk_drbd`".

Crea el archivo `/etc/corosync/corosync.conf` con la configuracion necesaria del cluster (Ejecuta en el principal)
```
pcs cluster setup --name asterisk_drbd issabel1 issabel2
```

Arrancamos los nodos de cluster
```
pcs cluster start –all

corosync-cfgtool -s
```

Revisamos que estén conectados los dos Servidores y nos da la información del grupo
```
pcs status corosync
```

Revisamos si tenemos errores en el cluster
```
crm_verify -L -V
```

Como vamos a tener activo/pasivo, deshabilitamos la propiedad STONITH, para que no compartan la ip virtual al mismo tiempo
```
pcs property set stonith-enabled=false
```

Como solo tenemos dos nodos, le decimos que ignore el umbral de nodos
```
pcs property set no-quorum-policy=ignore
```

Creamos la ip virtual, que es la que se va a compartir entre los dos servidores
```
pcs resource create virtual_ip ocf:heartbeat:IPaddr2 ip=201.0.100.183 cidr_netmask=24 nic=eth0:1 op monitor interval=10s
```

Creamos el monitoreo del servidor http
```
pcs resource create webserver ocf:heartbeat:apache configfile=/etc/httpd/conf/httpd.conf statusurl="http://localhost/server-status" op monitor interval=20s
```

Asignar la ip virtual y el servicio http al nodo que este activo (Solo en el Nodo Issabel 1)
```
pcs constraint colocation add webserver virtual_ip INFINITY
```

Orden de arranque de los servicios
```
pcs constraint order virtual_ip then webserver
```

Lo recursos deben estar en la maquina principal (En Issabel 1)
```
pcs constraint location virtual_ip prefers issabel1=50

pcs constraint location webserver prefers issabel1=50
```

El Resto Por Defaults (En Issabel 1)
```
pcs resource defaults resource-stickiness=100

pcs resource defaults
```

Creamos el monitoreo de la data drbd
```
pcs resource create webserver_data ocf:linbit:drbd drbd_resource=drbd0 op monitor interval=10s
```

Creamos el master / esclavo en los nodos 
```
pcs resource master webserver_data_sync webserver_data master-max=1 master-node-max=1 clone-max=2 clone-node-max=1 notify=true
```

Creamos el monitoreo donde se debe montar la data del drbd
```
pcs resource create webserver_fs Filesystem device="/dev/drbd0" directory="/datos" fstype="xfs"
```

Vamos al diretorio en donde se comparte los datos y creamos una copia

```
cd /datos
```

Crea un backup
```
amportal chown
tar -zcvf etc-asterisk.tgz /etc/asterisk
tar -zxvf etc-asterisk.tgz
tar -zcvf var-lib-asterisk.tgz /var/lib/asterisk/
tar -zxvf var-lib-asterisk.tgz
tar -zcvf usr-lib64-asterisk.tgz /usr/lib64/asterisk/
tar -zxvf usr-lib64-asterisk.tgz
tar -zcvf var-spool-asterisk.tgz /var/spool/asterisk/
tar -zxvf var-spool-asterisk.tgz
tar -zcvf var-lib-mysql.tgz /var/lib/mysql/
tar -zxvf var-lib-mysql.tgz
tar -zcvf var-log-asterisk.tgz /var/log/asterisk/
tar -zxvf var-log-asterisk.tgz
tar -zcvf var-www.tgz /var/www/
tar -zxvf var-www.tgz
```

Ve a la carpeta de root
```
cd /root/
```

Descargamos el agente drbdlink (en ambos servers)
```
git clone https://github.com/linsomniac/drbdlinks.git
```

Entramos al directorio drbdlinks (en ambos servers)
```
cd drbdlinks/
```

Y copiamos el agente (en ambos servers)
```
cp -vr drbdlinks /usr/lib/ocf/resource.d/heartbeat/
```

Revisamos que este el agente
```
pcs resource agents ocf:heartbeat | grep drbdlinks
```

Damos permios (en ambos servers)
```
chmod +x /usr/lib/ocf/resource.d/heartbeat/drbdlinks
```

Editamos `/etc/drbdlinks.conf` y agregamos al final las siguientes líneas (en ambos servers)
```
mountpoint('/datos')
link('/etc/asterisk/')
link('/var/lib/asterisk')
link('/usr/lib64/asterisk/')
link('/var/spool/asterisk/')
link('/var/lib/mysql/')
link('/var/log/asterisk/')
link('/var/www/')
```

Bajamos el agente para Asterisk (ambos servers)
```
wget https://raw.githubusercontent.com/ClusterLabs/resource-agents/master/heartbeat/asterisk -O /usr/lib/ocf/resource.d/heartbeat/asterisk 
```

Le damos permisos (ambos servers)
```
chmod +x /usr/lib/ocf/resource.d/heartbeat/asterisk
```

Creamos el monitor de drbdlinks
```
pcs resource create drbdlinks ocf:heartbeat:drbdlinks op monitor interval=20s
```

Creamos el monitor del maridb (En Issabel 1)
```
pcs resource create mysql ocf:heartbeat:mysql op monitor interval=10s
```

Creamos el monitor del asterisk (En Issabel 1)
```
pcs resource create asterisk ocf:heartbeat:asterisk params user="root" group="root" op monitor timeout="30"
```

Orden de arranque de los servicios (En Issabel 1)
```
pcs constraint colocation add webserver webserver_fs INFINITY
pcs constraint colocation add webserver drbdlinks INFINITY
pcs constraint colocation add webserver asterisk INFINITY
pcs constraint colocation add webserver mysql INFINITY
pcs constraint colocation add webserver_fs webserver_data_sync INFINITY with-rsc-role=Master
pcs constraint order promote webserver_data_sync then start webserver_fs
pcs constraint order webserver_fs then webserver
pcs constraint order webserver_fs then drbdlinks
pcs constraint order webserver_fs then mysql
pcs constraint order drbdlinks then asterisk
```

Localizar los servicios (En Issabel 1)
```
pcs constraint location webserver_data_sync prefers issabel1=50
pcs constraint location webserver_fs prefers issabel1=50
pcs constraint location drbdlinks prefers issabel1=50
pcs constraint location mysql prefers issabel1=50
pcs constraint location asterisk prefers issabel1=50
setsebool daemons_enable_cluster_mode=1
```

Arranque de servicios y daemons junto con el arranque de la maquina (en ambos server)
```
systemctl enable corosync
systemctl enable pacemaker
systemctl enable pcsd
```

**Prueba de funcionamiento**

Reiniciamos ambos servidores (reboot)

Chequeemos sincronismo de drbd
- `cat /proc/drbd` y esperemos que sincronicen (repetimos el comando para revisar)

Chequeemos la ip flotante

carpeta entre ambos server compartida
- `df -h`
- `lsblk`

Reestablecemos Asterisk con
- `asterisk -r`

Revisen el drbd en el segundo server si sale como secundario (`cat /proc/drbd`)
- Debe observar que todos los servicios están activos con el primer server (Issabel 1)
```
cat /proc/drbd

pcs status
```

Por lo tanto, si ejecuta Asterisk en el server 2 (con `asterisk -r`) no debe conectar.

El directorio compartido tampoco debe estar allí (probemos con `df -h`)

La IP flotante tampoco está en este server (revisemos con `ifconfig`)
```
eth2: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 20.20.20.20  netmask 255.255.255.0  broadcast 20.20.20.255
        inet6 fe80::a475:57ff:fe12:3526  prefixlen 64  scopeid 0x20<link>
        ether a6:75:57:12:35:26  txqueuelen 1000  (Ethernet)
        RX packets 1203908  bytes 1404276721 (1.3 GiB)
        RX errors 0  dropped 14  overruns 0  frame 0
        TX packets 385305  bytes 202583848 (193.1 MiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```

Para saber si pasan los procesos, mandamos a Apagar Issabel1 (`halp -p`). volvemos a mirar el server secundario (`ifconfig`), la ip flotante la pasó

Los servicios pasan a Issabel2 

Ejecutemos nuevamente Asterisk -r en el server 2 y veamos que Asterisk debe estar 
arriba:
```
asterisk -r
```

*Evidencia 2 - Parte 1*: Issabel1 Arriba, Issabel 2 apagado
- Capture imágenes con evidencias de 2.4 1) letras a) y b)

*Evidencia 2 - Parte 2*: Issabel2 Arriba, Issabel1 apagado
- Capture imágenes con evidencias de 2.4 2) letras a) y b)

# Anexos

Este fue el desarrollo que realize y termino funcionando, pero ya perdi el contexto... Espero que sirva de algo

Historial de comandos
```
systemctl enable pacemaker pcsd
systemctl enable corosync
setsebool daemons_enable_cluster_mode=1
pcs constraint location asterisk prefers issabel1_g6=50
pcs constraint location mysql prefers issabel1_g6=50
pcs constraint location drbdlinks prefers issabel1_g6=50
pcs constraint location webserver_fs prefers issabel1_g6=50
pcs constraint location webserver_data_sync prefers issabel1_g6=50
pcs constraint order drbdlinks then asterisk
pcs constraint order webserver_fs then mysql
pcs constraint order webserver_fs then drbdlinks
pcs constraint order webserver_fs then webserver
pcs constraint order promote webserver_data_sync then start webserver_fs
pcs constraint colocation add webserver_fs webserver_data_sync INFINITY with-rsc-role=Master
pcs constraint colocation add webserver mysql INFINITY
pcs constraint colocation add webserver asterisk INFINITY
pcs constraint colocation add webserver drbdlinks INFINITY
pcs constraint colocation add webserver webserver_fs INFINITY
pcs resource create asterisk ocf:heartbeat:asterisk user="root" group="root" op monitor timeout="30"
pcs resource create asterisk ocf:heartbeat:asterisk params user="root" group="root" op monitor timeout="30"
pcs resource create mysql ocf:heartbeat:mysql op monitor interval=10s
pcs resource update drbdlinks ocf:heartbeat:drbdlinks op monitor interval=20s
pcs resource --help
pcs --help
pcs resource create drbdlinks ocf:heartbeat:drbdlinks op monitor interval=10s
chmod +x /usr/lib/ocf/resource.d/heartbeat/asterisk
wget https://raw.githubusercontent.com/ClusterLabs/resource-agents/master/heartbeat/asterisk -O /usr/lib/ocf/resource.d/heartbeat/asterisk
wget https://raw.github.usercontent.com/ClusterLabs/resource-agents/master/heartbeat/asterisk -O /usr/lib/ocf/resource.d/heartbeat/asterisk
micro /etc/drbdlinks.conf
chmod +x /usr/lib/ocf/resource.d/heartbeat/drbdlinks
pcs resource agents ocf:heartbeat | grep drbdlinks
cp -vr drbdlinks /usr/lib/ocf/resource.d/heartbeat/
cd drbdlinks/
git clone https://github.com/linsomniac/drbdlinks.git
tar -zxvf var-www.tgz
tar -zcvf var-www.tgz /var/www/
tar -zxvf var-log-asterisk.tgz
tar -zcvf var-log-asterisk.tgz /var/log/asterisk/
tar -zxvf var-lib-mysql.tgz
tar -zcvf var-lib-mysql.tgz /var/lib/mysql/
tar -zxvf var-spool-asterisk.tgz
tar -zcvf var-spool-asterisk.tgz /var/spool/asterisk/
tar -zxvf usr-lib64-asterisk.tgz
tar -zcvf usr-lib64-asterisk.tgz /usr/lib64/asterisk/
tar -zxvf var-lib-asterisk.tgz
tar -zxcf var-lib-asterisk.tgz
tar -zcvf var-lib-asterisk.tgz /var/lib/asterisk/
tar -zxvf etc-asterisk.tgz
tar -zcvf etc-asterisk.tgz /etc/asterisk
cat /var/www/html/admin/libraries/db_connect.php
amportal chown
cd /datos/
pcs resource create webserver_fs Filesystem device="/dev/drbd0" directory="/datos" fstype="xfs"
pcs resource master webserver_data_sync webserver_data master-max=1 master-node-max=1 clone-max=2 clone-node-max=1 notify=true
pcs resource create webserver_data ocf:linbit:drbd drbd_resource=drbd0 op monitor interval=10s
pcs resource defaults
pcs resource defaults resource-stickiness=100
pcs constraint location webserver prefers issabel1_g6=50
pcs constraint location virtual_ip prefers issabel1_g6=50
pcs constraint order virtual_ip then webserver
pcs constraint colocation add webserver virtual_ip INFINITY
ip a | grep inet
pcs resource create webserver ocf:heartbeat:apache configfile=/etc/httpd/conf/httpd.conf statusurl="http://localhost/server-status" op monitor interval=20s
ping -c1 192.168.18.40
pcs resource create virtual_ip ocf:heartbeat:IPaddr2 ip=192.168.18.40 cidr_netmask=24 nic=eth0:1 op monitor interval=10s
pcs property set no-quorum-policy=ignore
crm_verify -L -V
pcs property set stonith-enabled=false
pcs status corosync
corosync-cfgtool -s
pcs cluster start --all
pcs cluster setup --name asterisk_drbd issabel1_g6 issabel2_g6
pcs cluster auth issabel1_g6 issabel2_g6 -u hacluster -p Duoc.2023
systemctl status pcsd
systemctl start pcsd
echo "Duoc.2023" | passwd --stdin hacluster
echo "Gabo"
systemctl disable httpd asterisk dahdi issabel-portknock issabel-updaterd hylafax iaxmodem mariadb
systemctl stop httpd asterisk dahdi issabel-portknock issabel-updaterd hylafax iaxmodem mariadb
systemctl stop httpd asterisk
systemctl stop httpd
mkdir /datos
mkfs.xfs /dev/drbd0
cat /proc/drbd
drbdadm primary --force drbd0
lsblk
micro /etc/drbd.d/drbd0.res
drbdadm status drbd0
drbdadm up drbd0
drbdadm create-md drbd0
uname -n
micro /etc/drbd.d/global_common.conf
drbdadm create-md drbd0.res
micro
mv micro /bin/
curl https://getmic.ro | bash
nano /etc/drbd.d/global_common.conf
dd if=/dev/zero bs=1M count=1 of=/dev/sdb1; sync
mkfs.xfs /dev/sdb1
cfdisk -z /dev/sdb
cfdisk /dev/sdb
echo "Listen 192.168.18.40:80" | tee --append /etc/httpd/conf/httpd.conf
ping 192.168.18.40
yum install tealdeer
tldr
sed -i "s/RewriteRule/#RewriteRule/" /etc/httpd/conf.d/issabel.conf
sed -i "s/Listen/#Listen/" /etc/httpd/conf/httpd.conf
nano /etc/httpd/conf.d/serverstatus.conf
yum install micro
yum install -y drbd84-utils kmod-drbd84 drbdlinks
uname -msr
package-cleanup --oldkernels
reboot
package-cleanup --oldkernel
yum install yum-utils
yum --enablerepo=elrepo-kernel install kernel-lt
yum list available --disablerepo='*' --enablerepo=elrepo-kernel
yum install kernel
yum update
rpm -q kernel
uname -r
rpm -Va --nofiles --nodigest
yum install -y drdb84-utils kmod-drdb84 drdblinks
yum install -y corosync pcs pacemaker resource-agents drdb84-utils kmod-drdb84 drdblinks git
rpm -Uvh http://www.elrepo.org/elrepo-release-7.0-3.el7.elrepo.noarch.rpm
rpm --import https://www.elrepo.org/RPM-GPG-KEY-elrepo.org
yum repolist all
nano /etc/yum.repos.d/drbdlink.repo
reset && sleep 2 && echo "ISSABEL 1" && ip a && ping issabel2_g6
sleep 2 && ip a && ping issabel2_g6
sleep 2 && ip a | grep inet && ping issabel2_g6
sleep 2 && ping issabel2_g6
ping issabel2_g6
ping issabel1_g6.local
ping issabel1_g6
nano /etc/hosts
yum -y update
ping www.google.com
ping 8.8.8.8
fdisk -l
hostnamectl set-hostname issabel1_g6.local
nmtui
nano
ping 20.20.20.10
ping 20.20.20.1
poweroff
micro /usr/local/sbin/motd.sh
ssh localhost
nano /usr/local/sbin/motd.sh
micro /etc/motd
cd ~
yum install libc6
whereis libc6
ldd --version
string libstdc++.so.6
whereis libstdc++.so.6
whereis libstdc++.so-6
whereis libstdc
string libstdc++.so | grep GLIBCXX
string libstdc++.so* | grep GLIBCXX
string libstdc++.so.6.0.28 | grep GLIBCXX
string libstdc++.so.6.0.28
curl -L https://sw.kovidgoyal.net/kitty/installer.sh | sh /dev/stdin
export LD_LIBRARY_PATH=/usr/local/lib/:/usr/lib/:/usr/local/lib64/:/usr/lib64/:/usr/bin/gcc
which gcc
export LD_LIBRARY_PATH=/usr/local/lib/:/usr/lib/:/usr/local/lib64/:/usr/lib64/
export LD_LIBRATY
whereis gcc
sudo yum install libstdc
yum install glibc-2.5
yum install glibc-2.6
yum install glibc-2.7
yum install glibc
dnf install kitty
dnf update
yum install dnf-0.6.4-2.sdl7.noarch.rpm dnf-conf-0.6.4-2.sdl7.noarch.rpm python-dnf-0.6.4-2.sdl7.noarch.rpm
wget http://springdale.math.ias.edu/data/puias/unsupported/7/x86_64/python-dnf-0.6.4-2.sdl7.noarch.rpm
wget http://springdale.math.ias.edu/data/puias/unsupported/7/x86_64/dnf-conf-0.6.4-2.sdl7.noarch.rpm
wget http://springdale.math.ias.edu/data/puias/unsupported/7/x86_64//dnf-0.6.4-2.sdl7.noarch.rpm
yum install dnf
kitty
yum install npm
sudo yum install nodejs
yum erase go
yum --help
./dev.sh build
yum install go
git clone https://github.com/kovidgoyal/kitty.git && cd kitty
rm lf-linux-amd64.tar.gz
fc-cache ~/.local/share/fonts/
mv *.ttf ~/.local/share/fonts/
mkdir ~/.local/share/fonts
unzip Hack.zip
cd Descargas/
lsd -lha
eset
yum install gcc git harfbuzz harfbuzz-devel zlib libpng freetype fontconfig fontconfig-devel ImageMagick
yum install rh-python36
yum install centos-release-scl
date
nano /etc/motd
yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
sudo yum localinstall --nogpgcheck https://download1.rpmfusion.org/nonfree/el/rpmfusion-nonfree-release-7.noarch.rpm --skip-broken
sudo yum localinstall --nogpgcheck https://download1.rpmfusion.org/nonfree/el/rpmfusion-nonfree-release-7.noarch.rpm
find . -xtype l -exec rm {} \;
find . -xtype l --exec rm {} \;
find . -xtype l
cd /
lf
mv lf /usr/local/bin/
tar xvf lf-linux-amd64.tar.gz
wget https://github.com/gokcehan/lf/releases/download/r31/lf-linux-amd64.tar.gz
sudo timedatectl
yum install sddm
systemctl list-unit-files -t service
ss -tulpn
lsof -i4 -6
nmtui-connect
nmtui-hostname
yum install lsof
yum install lf
yum clean all
yum upgrade
yum check-update
time
hwclock
systemctl disable iptables
systemctl disable firewalld
iptables -L
iptables -X
iptables -F
systemctl stop firewalld
systemctl stop iptables
systemctl status iptables
iptables
echo "user: admin" && echo "Pass: Duoc.2023"
ping 1.1.1.1
micro /etc/sysconfig/network-scripts/ifcfg-eth0
sudo systemctl restart network
dhclient eth0
hostnamectl set-hostname issabel_grupo_6.local
hostnamectl set-hostname issabelgrupo6.local
micro hostname
cd etc/
cd
du -hs /* | sort -k 2
du
find / -xtype l
find / -xtype l -delete
```

En caso de fallo con el portal web, estos comandos
```
iptables -L
iptables -F
iptables -X
systemctl stop iptables
systemctl disable iptables
systemctl stop firewalld
systemctl disable firewalld
amportal chown
```
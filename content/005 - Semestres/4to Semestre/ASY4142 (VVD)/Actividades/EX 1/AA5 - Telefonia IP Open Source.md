# Info

En los Anexos de esta actividad, hay videos explicativos sobre la instalacion de Asterisk sobre Centos 7 y Ubuntu

# Actividad

**Caso**

La empresa ACME INC aun esta indecisa de que solución tomar, para ello le piden realizar una demo de una solución OpenSource como Asterisk.

Reemplace la X por el número de grupo entregado por su Docente

La empresa solicita lo siguiente:
- Asterisk 16
- Anexos X101 al X109
- Contraseñas seguras con mayúscula Minúscula y símbolos
- El CallerID debe indicar el nombre y número de quien está llamando
- Debe crear un numero de prueba (8888) de audio, que reproduzca algún sonido. 

Probar generando llamadas entre anexos.

# Anexo

> [!NOTE] Material no utilizable
> No recomendaria usar este anexo, lo extraje de manera historica, primero debes hacer funcional CentOS 7 cambiando los repos del sistema por los que estan en [Archive Kernel](https://archive.kernel.org/centos-vault/7.9.2009/) | [Mirror 1](https://linuxsoft.cern.ch/centos-vault/7.9.2009/) | [Mirror 2](https://linuxsoft.cern.ch/centos-vault/7.9.2009/)
> 
> Una vez que funcione CentOS, la instalacion de Asterisk no seria la 16, sino como minimo la 20, y entre mas pase el tiempo, mas nueva, fijate en el interior del [AST Tucny Repo](https://ast.tucny.com/repo/). Ademas de no soportar RHEL 7, deberias de usar algo asi como [Rocky Linux 9](https://rockylinux.org/) realmente.
> 
> Asi que suerte si es que te obligan a usar CentOS 7, mi recomendacion como siempre es Upstream Asterisk + Rocky Linux 9 :P

Instalacion de Asterisk 16 en CentOS 7

> [!IMPORTANT] Uso de CentOS 7
> Debes utilizar CentOS 7.7 o superior (7.9.2009)

Actualiza el sistema e instala el repositorio epel
```
yum update 
yum install epel-release
```

Luego entramos a la carpeta de los repositorios e instalamos el repositorio tucny que tiene los paquetes de asterisk. Una vez adentro editamos dicho archivo, cambiando la opción enabled a 1 en asterisk-common y asterisk-16
```
cd /etc/yum.repos.d
wget https://ast.tucny.com/repo/tucny-asterisk.repo
```

Importamos la llave del repositorio y volvemos a actualizar, si arroja algo nuevo, aceptamos y descargamos
```
rpm --import https://ast.tucny.com/repo/RPM-GPG-KEY-dtucny
yum update
```

Una vez actualizado procedemos a instalar asterisk, el siguiente comando es una sola línea:
```
yum install asterisk-core asterisk-configs asterisk-odbc asterisk-sounds-core-en-alaw asterisk-sounds-extra-en-alaw asterisk-sip asterisk-pjsip dahdi-linux libpri
```

Una vez instalado, activamos el servicio.
```
systemctl enable asterisk.service
systemctl start asterisk.service
```

Revisamos si podemos entrar a la consola de asterisk, mientras mas vvvv, mas informacion aparecera en pantalla
```
asterisk -rvvvvvvv
```

Salimos con exit o ctrl+c, esto no parara el servicio, solo saldremos de la consola

Borrar archivo `/etc/asterisk/sip.conf`

Crea uno nuevo con el mismo nombre y que contenga lo siguiente:
```
[general] ; iniciamos contexto general
port = 5060 ; puerto en el que trabajaremos
bindaddr = 0.0.0.0
nat=force_rport,comedia ; Indicamos si hacemos NAT. 
language=es ; lenguaje por defecto
maxexpirey=3600 ; tiempo que duraran las conexiones
defaultexpirey=3600 ; tiempo de vida máximo de una conexión
disallow=all ; desactivamos todos los codecs soportados
allow=ilbc ; activamos el codec ilbc
allow=ulaw ; activamos el codec ulaw
allow=alaw ; activamos el codec alaw
allow=gsm ; activamos el codec gsm
allow=speex ; activamos el codec speex
;allow=g723 ; activamos el codec g723 (no se activara por estar

[1001] ; nombre del nuevo anexo
type=friend ; definimos el tipo de usuario, friend es para anexos
qualify=yes ; monitoreamos en tiempo real su estado
secret=ctir1 ; password del anexo
host=dynamic ; indicamos si el host tiene IP dinámica o estática
dtmfmode=info ; como manejaremos los tonos DTMF
dtmfmode=inband ; como manejaremos los tonos DTMF
dtmfmode=rfc2833 ; como manejaremos los tonos DTMF
context=phones ; contexto que entregara permisos de llamadas
callerid="ctir1" <1001> ; nombre que aparecerá en el CID y
disallow=all
allow=ulaw
allow=alaw

[1002]
type=friend
qualify=yes
secret=ctir2
host=dynamic
dtmfmode=info
dtmfmode=inband
dtmfmode=rfc2833
context=phones
callerid="ctir2" <1002>
disallow=all
allow=ulaw
allow=alaw

[1003]
type=friend
qualify=yes
secret=ctir2
host=dynamic
dtmfmode=info
dtmfmode=inband
dtmfmode=rfc2833
context=phones
callerid="ctir3" <1003>
disallow=all
allow=ulaw
allow=alaw
```

Entramos a la consola de asterisk y recargamos el archivo de configuración SIP
```
asterisk -rvvvvvv
sip reload
```

Al realizar todos estos pasos habilitamos el protocolo SIP, además de crear anexos en ellos, en los comentarios de cada comando, sale su respectivo significado.

Borramos archivo `/etc/asterisk/extensions.conf`

Crear uno nuevo con el mismo nombre y que contenga lo siguiente:
```
[general]
static=yes
writeprotect=yes

[default]
exten=s,1,Hangup
exten=i,1,Hangup

[phones]
exten => 1001,1,Dial(SIP/1001,20,Ttr)
exten => 1001,n,Hangup()
exten => 1002,1,Dial(SIP/1002,20,Ttr)
exten => 1002,n,Hangup()
exten => 1003,1,Dial(SIP/1003,20,Ttr)
exten => 1003,n,Hangup()
exten => 9999,1,NoOp(Llamada a grabacion)
exten => 9999,n,Answer()
exten => 9999,n,Playback(tt-monkeys)
exten => 9999,n,HangUp()
```

Entramos a la consola de asterisk y recargamos el archivo de configuración del plan de discado
```
asterisk -rvvvvvv
dialplan reload
```

Al realizar todos estos pasos habilitamos el plan de discado, que si hacemos una analogía, es el enrutamiento de nuestra central telefónica.

Salimos a la consola de linux y permitimos las conexiones a traves del firewall
```
firewall-cmd --zone=public --permanent --add-service={sip,sips}
firewall-cmd --zone=public --permanent --add-port=10000-20000/udp
firewall-cmd --zone=public --permanent --add-port=4569/udp
firewall-cmd --reload
```

Luego configuramos un teléfono por software como microsip o zoiper
- Nombre de cuenta: `Numero de Anexo`
- Servidor SIP: `IP del servidor Asterisk`
- Proxy SIP: `IP del servidor Asterisk`
- Usuario: `Numero de Anexo`
- Dominio: `IP del servidor Asterisk`
- Ident. usu. autoriz: `Numero de Anexo`
- Contraseña: `Password`

Probamos llamado entre anexos 1001, 1002, 1003 o al anexo 9999 para escuchar una grabación.





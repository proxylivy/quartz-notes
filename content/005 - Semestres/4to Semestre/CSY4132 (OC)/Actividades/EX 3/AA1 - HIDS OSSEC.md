# Info

Descripcion: Realizar una serie de tareas en una maquina Linux con el HIDS OSSEC, a través de la implementación del servicio y el análisis de alertas generadas en distintos sistemas.

Lecturas Recomendadas
- [Cisco - NetAcad - Lab Download](https://www.netacad.com/resources/lab-downloads?courseLang=en-US)

> [!WARNING] Disponibilidad VMs
> La imagen CyberESS.ova (Ubuntu) de Cisco, ya no la entrega, de todas formas, seria una tortura utilizarla. En teoria cualquier VM con Ubuntu te deberia servir ^^

# Actividad

## Parte 1

**Implementación de OSSEC y OSSEC Web UI**

Iniciar la máquina en modo Bridge para descargar e instalar OSSEC

Instala las dependencias
```
sudo apt-get install build-essential make zlib1g-dev libpcre2-dev git
```

Instale el servidor web Apache
```
sudo apt-get install apache2
```

Verifique que el servicio apache esté disponible en su equipo a través del navegador
- Accediendo al localhost desde el navegador: `127.0.0.1`

Instale las dependencias necesarias para la interface Web de OSSEC
```
sudo apt install php libapache2-mod-php php-mysql
```

Modifique el servicio Apache para que por defecto busque el archivo index.php en 
vez de index.html. Editando `/etc/apache2/mods-enabled/dir.conf` para que se vea como lo siguiente
```
<IfModule mod_dir.c>
	DirectoryIndex index.php index.html index.cgi index.pl index.xhtml index.htm
</IfModule>
```

Reinicie apache
```
sudo systemctl restart apache2
```

Instalación de OSSEC
```
wget -q -O - https://updates.atomicorp.com/installers/atomic | sudo bash
```

Actualiza el sistema
```
sudo apt-get update
```

Instala OSSEC HIDS
```
sudo apt-get install ossec-hids-server
```

Una vez finalizado el proceso, OSSEC se encontrará instalado y accesible en la ruta `/var/ossec`, inicie el servicio
```
sudo /var/ossec/bin/ossec-control start
```

> [!NOTE] Por si te importa
> Como puedes ver en el repositorio [Github - ossec/ossec-wui](https://github.com/ossec/ossec-wui) esta sin mantenimiento hace 11 años, y dejan la siguiente nota solo para que lo pienses
> 
> We recommend using Kibana, Splunk, or similar projects for monitoring alerts.

Ve a `/srv`
```
cd /srv
```

Instalación de la interface web de OSSEC, clona el repositorio
```
git clone https://github.com/ossec/ossec-wui.git
```

Ve dentro de la carpeta
```
cd ossec-wui
```

Inicializa la aplicacion
```
sudo ./setup.sh
```

Las respuestas son (User y Pass son para entrar a la interfaz web)
- Username: El que quieras
- New Password: `cisco`
- Re-Type Password: `cisco`
- Enter your web server user name: `www-data`

Reinicia apache2
```
sudo systemctl restart apache2
```

Creación del archivo de configuración del VirtualHost de Apache editando el archivo `/etc/apache2/sites-enabled/ossec-wui.conf` con el siguiente contenido
```
<VirtualHost *:80>
DocumentRoot /srv/ossec-wui/
ServerName ossec.red.com
ServerAlias www.ossec.red.com
ServerAdmin admin@red.com
<Directory /srv/ossec-wui/>
Options +FollowSymlinks
AllowOverride All
Require all granted
</Directory>
ErrorLog /var/log/apache2/moodle-error.log
CustomLog /var/log/apache2/moodle-access.log combined
</VirtualHost>
```

> [!NOTE] Recuerda cambiar el nombre de dominio
> Si se implementa OSSEC en un dominio específico, se debe reemplazar red.com por el nombre del dominio existente.

Habilite el módulo de reescritura de Apache:
```
sudo a2enmod rewrite
```

Reinicie el servicio
```
sudo systemctl restart apache2
```

Modifique el fichero `/etc/hosts` para poder acceder al host virtual de Apache, no borres nada, agrega los siguiente a las lineas de localhost (`127.0.0.1`)
```
127.0.0.1          ossec.red.com
```

Verificar el acceso a la interface web de OSSEC
- Accede desde un navegador a `ossec.red.com` y accedes con las credenciales que creaste

Como resultado final tenemos acceso al servicio de forma gráfica, desde el cual 
podremos monitorear las alertas generadas por los clientes

## Parte 2

**Asociación de clientes y monitoreo**

Iniciar la máquina Windows 7 con la interface de red en modo Bridge

Descargar el agente [OSSEC](https://www.ossec.net/download-ossec/) para Windows y realice la instalación por defecto

Al finalizar la instalación inicie el software "Manage Agent" con permisos de 
administrador

En este momento el cliente está listo para vincularse con el servidor OSSEC por lo que debemos crear la llave de autenticación en el servidor Ubuntu.

Agregar el nuevo agente a OSSEC con
```
/var/ossec/bin/manage_agents
```

Presionamos A para agregar un nuevo agente, nos va a solicitar
- Asignar un nombre: `windows7`
- La IP del equipo: `la-ip-del-cliente`
- Un numero de ID: `001` (dejamos por defecto)

Luego seleccionamos la opción E para obtener la llave de acceso para el cliente agregado, nos mostrará los agentes agregados y pedirá el código del que deseamos obtener (en este caso el 001)

La llave obtenida es la que debemos colocar en el cliente Windows 7, en caso de no poder copiar la llave entre las máquinas envíela a través de correo electrónico a un compañero o usted mismo (cuidado con los espacios en blanco al copiar la llave).

Vuelve a Windows para cargar los datos en el cliente OSSEC
- OSSEC Server IP: `ip-server`
- Authentication key: `XxXXXXxxxXXXxxXXxXXXXX` (Cuidado con los espacios en blanco, si copias esto eres tonto jajajaja)
- Recuerda darle "Save"

Reiniciar el Agente desde la opción Manage y dar clic en Refresh. El Status del agente debe estar en Running

Reiniciamos el servicio OSSEC como usuario root para registrar al nuevo agente
```
/var/ossec/bin/ossec-control restart
```

Al ingresar nuevamente a la interface web de OSSEC (`ossec.red.com`) podemos ver el nuevo agente asociado al server.

## Parte 3

**Generando alertas en el agente**

Iniciamos las directivas de seguridad local ejecutando el comando secpol.msc en 
la consola de Windows
```
secpol.msc
```

Habilitamos la auditoría de acceso para las cuentas de usuarios

Creamos un nuevo usuario y le asignamos una contraseña

Cerramos sesión y accedemos con la cuenta creada

Verificamos que el servidor OSSEC estén llegando las alertas de acceso habilitadas en Windows 7

Para finalizar habilitamos la política de eventos de sistema y modificamos la hora de Windows.

Verificamos que el cambio de fecha sea alertado en OSSEC

## Parte 4

**Desafío**

Agregue un agente Linux a la red e implemente mecanismos de auditoría entre le equipo nuevo y el servidor OSSEC
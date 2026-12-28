# Info

Esta actividad es lo mismo que [[005 - Semestres/4to Semestre/CSY4132 (OC)/Actividades/EX 3/AA1 - HIDS OSSEC|AA1 - HIDS OSSEC]] parte 2 y 3.

Actividad: **Monitoreo de eventos de Seguridad**

**Instalación del servidor**

Utilice una imagen de Ubuntu 18.04, instalado sólo con OpenSSH
```
root@hids:/home/user# lsb_release -a
No LSB modules are available.
Distributor ID: Ubuntu
Description:    Ubuntu 18.04.05 LTS
Release:        18.04
Codename:       bionic
```

Actualizar el repositorio
```
apt-get update
```

Actualizar el Sistema Operativo
```
apt-get upgrade
```

Iniciamos con el tutorial (Requisitos Ubuntu/Debian)
```
apt-get install build-essential make zliblg-dev libpcre2-dev libevent-dev libssl-dev
```

Agregamos el nuevo repositorio
```
wget -q -O - https://updates.atomicorp.com/installers/atomic | sudo bash
```

Actualizamos nuevamente el repositorio
```
apt-get update
```

Instalamos OSSEC server
```
apt-get install ossec-hids-server
```

Iniciamos el servidor
```
/var/ossec/bin/ossec-control start
```

**Instalación del cliente**

Baje la aplicación del agente Windows e instálelo en su servidor Windows 2008 Server

Confirme la instalación del agente

Detalle del diagrama de laboratorio

Realice la sincronización de los agentes con el servidor utilizando las instrucciones detalladas a continuación:

Utilice un cliente ssh para conectarse al servidor y ejecutar el procedimiento de sincronización de clave
```
cd /var/ossec/bin

./manage_agents

(A)dd an agent (A).
```

Ejecute cada uno de los pasos y genere la llave de sincronización
- New agent: Linux2
- IP Address: 192.168.0.103
- ID agent `[002]`: (Default, presiona enter)
```
(E)xtract key for an agent (E).
002
```

Copia la llave

Configure el cliente con la clave generada en el servidor

Compruebe que el agente está en conexión con el servidor, para esto revise el log del agente

**Instalación de interfaz web**

Baje el archivo “ossec-wui-0.3.tar.gz” provisto por su profesor e instale la interfaz web de OSSEC Manager en el servidor Linux, siga las siguientes instrucciones
- `tar -xzvf ossec-wui-0.3.tar.gz`
- `setenforce 0`
- `yum –y install mysql-devel postgresql-devel php php-devel`
- `mv ossec-wui-0.3 /var/www/html/ossec-wui`
- `chown -R ossec.ossec /var/www/html/ossec-wui`
- `cd /var/www/html/ossec-wui`
- `./setup.sh`

Cree el usuario de administración
```
./setup.sh
```
- Username: admin
- New Password: `"La pass que quieres"`
- Re-type new password: `"La pass que quieras"`

Reemplaza el grupo apache para ossec
```
usermod -G ossec apache
```

Modifique los permisos en el directorio tmp/ en el directorio ossec para permitir al usuario apache acceder al contenido de tmp
- `chmod 770 /var/www/html/ossec-wui/tmp`
- `chgrp apache /var/www/html/ossec-wui/tmp`

Reinicie el servicio Apache

Habilite autenticación en el servidor apache

Conéctese a `http://localhost/ossec-wui/` para confirmar su operación

**Auditoria de Seguridad en Servidores**

Inicien su computador en Windows 7.

Configure el ambiente de OSSEC Server y el agente instalado en el Servidor Windows 2008, realizado en el laboratorio anterior.

Configure la dirección IP del servidor OSSEC y la clave de autenticación

> [!TIP] Consigue la llave
> Para obtener la clave de autenticación conéctese vía SSH al servidor y realice el procedimiento visto la clase anterior.

Pegue la clave generada en la interfaz de configuración del cliente Windows
- Ossec Server IP: `<IP_OSSEC>`
- Authentication key: `Llave extraida desde OSSEC`

Reinicie el servidor y el cliente OSSEC

Confirme que tiene conexión revisando los logs de ambos
- Cliente
```
gent: INFO: Started (pid: 3728)
gent(4102): INFO: Connected to the server (172.24.100.178:1514)
gent Sending keep alive message...
get: INFO: System is Vista, Windows 7 or Windows Server 2008.
gent(1951): INFO: Analysing event log: 'Application'
gent(1951): INFO: Analysing event log: 'Security'
gent: INFO: Started (pid: 3728)
```
- Servidor
```
** Alert 1399322633.304370: mail  - ossec,
2014 May 05 16:44:23 localhost->ossec-monitord
Rule: 502 (level 3) -> 'Ossec server started.'
ossec: Ossec started

** Alert 1399322715.304530: mail  - ossec,
2014 May 05 16:45:15 (Windows2008) 172.24.100.173->ossec
Rule: 503 (level 3) -> 'Ossec agent started'
ossec: Agent started: 'Windows2008->172.24.100.173'
```

Configure la auditoria Windows para Inicio de Sesión

Desde una ventana de comando (cmd) ejecute el comando `secpol.msc`

Cree un usuario en la opción de Administración de grupos y usuarios
- Nombre de usuario: prueba1
- Nombre Completo: Usuario de prueba
- Contraseña: duoc
- Confirmar Contraseña: duoc

Agregue el usuario al grupo Administradores

Realice un inicio de sesión con el usuario creado

Revise los logs del servidor OSSEC
```
** Alert 1399335408.495080: mail  - windows,authentication_success,
2014 May 05 20:16:48 (Win2008) 192.168.0.113->WinEvtLog
Rule: 18119 (level 3) -> 'First time this user logged in this system.'
User: prueba1
```

Realice un logoff y conéctese nuevamente como Administrador

**Auditoria de archivos**

Configure la auditoria Windows en el servidor Windows 2008 para acceso a archivos ejecutando los siguientes pasos:

Desde una ventana de comando (cmd) ejecute el comando `secpol.msc`.
- Accede a "Directiva de auditoria" > "Auditar el acceso a objetos"
- Habilite la auditoría de objetos
	- Auditar estos intentos
		- Correcto
		- Erroneo

Cree una carpeta en el Escritorio llamada “noborrar”.

Seleccione la carpeta creada con click derecho > Propiedades > Seguridad > Opciones Avanzadas

Agregue el usuario Administrador a las opciones de Auditoria

Agregue las opciones de Auditoría "Eliminar"
- Eliminar subcarpetas y archivos -> Incorrecto
- Eliminar -> Incorrecto

Defina los permisos del usuario Administrador sobre la carpeta

Seleccione los permisos del usuario Administrador sobre la carpeta

Finalmente configure el control de acceso del usuario Administrador sobre la carpeta

Intente borrar la carpeta y revise los logs del servidor OSSEC
```
** Alert 1399365924.214718: - windows.
2014 May 06 04:45:24 (win2008) 172.24.100.173->WinEvtLog
Rule: 18105 (level 4) -> 'Windows audit failure event.'
User: (no user)
WinEvtLog: Security: AUDIT_FAILURE(4656): Microsoft-Windows-Security-Auditing: (no user): no domain: WIN-2RI44RCU0TC: A handle to an object was requested. Subject: Security-ID: S-1-5-21-2154277744-3003298497-3501993804-500 Account Name: Administrator  Account Domain: WIN-2RI44RCU0TC  Logon ID: 0x19ee1  Object: Object Server:  Security Object Type: File Object Name: C:\Users\Administrator\Desktop\noborrar2 Handle ID: 0x0 Process Information: Process ID: 0x4d0  Process Name: C:\Windows\explorer.exe Access Request Information: Transaction ID: {00000000-0000-0000-0000-000000000000} Accesses: %%1537     %%1538    %%1541    %%4423
Access Mask: 0x130080 Privileges Used for Access Check: Restricted SID Count: 0
```



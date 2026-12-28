# Info

Deberias de ignorar el Nessus, y descargarlo desde la [pagina oficial](https://www.tenable.com/downloads/nessus?loginAttempted=true). Recuerdo cuando hize esta guia, el metodo de licencia habia cambiado, asi que oopsie :P

Fun Fact: Veo en los comandos que el correo es de la UAI (Universidad Adolfo Ibañez). Sera que se intercambian material. Efectivamente es de [Jaime Gomez](https://www.uai.cl/profesores/ingenieria-y-ciencias/jaime-gomez). Donde fue profesor entre 2011 y 2021. Este material es del 2020 :O

**Instalación de NESSUS**

Inicie su máquina Kali

Actualice el repositorio
```
apt-get update && apt-get upgrade
```

Copie los archivos provistos por su profesor al directorio Downloads de su maquina Kali
```
ls
- all-2.0.tar.gz
- Nessus-8.14.0-debian6_amd64.deb
```

Realice la instalación con el siguiente comando
```
dpkg -i Nessus.deb
```

Inicie el servicio Nessus con el siguiente comando
```
systemctl start nessusd
```

Conéctese a la administración web y acepte el certificado digital
```
https://kali:8834
```

Seleccione la opción “Nessus Essentials” y haga click en “Continue”

Complete el formulario y solicite el código de activación por mail
- First: Nombre
- Last: Apellido
- Email: Email Educativo

Seleccione la opción de “Register offline”, puedes obtener el codigo con el siguiente comando
```
nessuscli fetch --challenge
```

Conéctese al generador de [licencias offline de Nessus](https://plugins.nessus.org/v2/offline.php)

Ingrese el código de activación recibido por mail y su codigo de activacion

Haga click en “Submit” para obtener la licencia

Copie la licencia en la interfaz de administración y haga click en “Continue”

Cree el usuario de administración y haga click en “Submit”
- User: `admin`
- Pass: `admin`

Espere a que finalice la compilación de plugins (Recuerda poner mas CPU y Ram para hacer esta espera mas lenta, se demora unos 45 minutos)

Copie el archivo de plugins al siguiente directorio
```
cp all-2.0.tar.gz /opt/nessus/sbin
```

Ve al directorio de Nessus
```
cd /opt/nessus/sbin
```

Realice la actualización de la base de datos de plugins
```
nessuscli update all-2.0.tar.gz
```

Reinicie el servicio de Nessus
```
systemctl stop nessusd

systemctl start nessusd
```

Conéctese nuevamente a la interfaz de administración y espere a que finalice la compilación de plugins (toca esperar aun mas)

Ingrese con las credenciales creadas en la instalación

Realice un análisis de vulnerabilidades a la dirección IP dada por su profesor (Una vez finalizado, revise los resultados)
- ¿Cuántas vulnerabilidades encontró?
	- R:
- ¿De qué tipo?
	- R: 
- ¿Cuál es la clasificación de riesgo que ofrece Nessus?

Ingrese a alguna de las vulnerabilidades críticas y responda
- Descripción: 
- Solución: 
- Fecha de publicación:
- Código CVE:

**Análisis con credenciales**

Realizar un nuevo Scan

Seleccionar el template “Advanced Scan”

Ingresar a la opción “Credentials”

Seleccionar la opción de “Windows”

Ingresar las credenciales del usuario administrador
- Username: Administrador
- Password: `Duoc.2020` (Me la estoy inventando, pon la contraseña correcta)

A continuación, grabe la configuración y complete los datos del Scan
- Name: Scan Windows
- Descripcion: Scan con credenciales
- Folder: My Scans
- Target: `IP_WINDOWS`

Inicie el scan

Espere a que finalice el proceso de scan

Realice el reporte de todas las vulnerabilidades encontradas

**Análisis de Seguridad web con Acunetix**

> [!TIP] El paso del tiempo hace de las suyas
> Acunetix ya no existe, ahora es un producto mas nuevo llamado Invicti. Yo solo digo

Inicie su computador en Windows 7.

Realice la instalación de la aplicación Acunetix provista por su profesor

Ingrese los parámetros para la administración
- Email: `Correo-Personal`
- Password: `<Contraseña>`
- Confirm Password: `<Contraseña>`

Confirme el puerto de administración (13443)

Realice la instalación por defecto

Conéctese a través del browser a la interfaz de administración en: `https://localhost:13443`

Cree la configuración del servidor a analizar
- Address: `http://IP`
- Descripcion: Servidor de pruebas

Haga clilck en “Scan” para iniciar el análisis

Configure las opciones de Scan
- Scan Type: Full Scan
- Report: Affected Items
- Schedule: Instant

Espere a que finalice el análisis

Una vez finalizado el proceso de revisión, genere el reporte
- Generate Report > Template "Affected Items"

**Análisis web con ZAP de OWASP**

Inicie su máquina Kali con la interfaz de red en modo Red NAT

Inicie la aplicación OWAS ZAP siguiendo el menú de la figura
- `owasp-zap`

Seleccione la primera opción y haga click en start
- `Yes, I want to persist this session with name based on the current timestamp`

Ingrese la URL mostrada en la figura utilizando la dirección IP de su servidor Metasploitable
- URL to Attack: `http://{IP_METASPLOITABLE}/multilidae/index.php?page=user-info.php`

A continuación, haga click en “Attack”

Una vez finalizado el análisis revise las alertas en el menú “Alerts”

Realice un reporte con las dos vulnerabilidades de más alto riesgo indicando:
- URL Infectada:
- Nivel de riesgo:
- Descripcion:
- Solucion:


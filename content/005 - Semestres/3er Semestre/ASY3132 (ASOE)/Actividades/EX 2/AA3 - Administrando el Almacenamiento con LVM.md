# Info

Objetivos
- Configura el almacenamiento local usando particiones y volúmenes lógicos persistentes.
- Administra tamaño de volúmenes lógicos, extendiendo y reduciendo estos de acuerdo con lo requerido en un ambiente corporativo.
- Distingue los distintos elementos de conforman un servidor RHEL, desde su inicio hasta su funcionamiento.
- Identifica las herramientas básicas para la Administración de Sistemas Operativos Linux.

Contexto: Usted es contratado por la empresa GamerSoft para cooperar en las configuraciones de los servidores que soportaran las plataformas de videojuegos de la nueva consola Xcaja Serie X, se le solicita encargarse del almacenamiento y particionamiento de este, para obtener los mejores resultados al momento de soportar a los jugadores online.

## Actividad

Para realizar correctamente esta actividad, debe contar con una máquina virtual corriendo el sistema operativo RedHat Enterprise Linux 8.X y agregar dos discos duros de 20gb c/u a la máquina, adicionalmente debe configurar las particiones para que se monten de forma automática al iniciar el S.O.
- Configure estas nuevas particiones como Volumen Físico (PhysicalVolume).
- Cree un VolumeGroup llamado “VolumenACME”, utilizando los Volumen Fisicos creados anteriormente.
- Cree un nuevo Volumen Logico (Logical Volume) de 30 GB llamado “lvDesarrollo” utilizando el VolumeGroup “VolumenACME”.
- Formatee el volumen lógico creado con EXT4 como sistema de archivos.
- Configura el sistema para que este dispositivo se monte de forma automática al momento de inicio del sistema en el directorio /Desarrollos2020.
- Extienda el tamaño del Volumen Lógico en 3GB
- Cree una nueva partición primaria swap de 2.5 GB.

Preguntas
1. ¿Cuáles son los beneficios de Usar LVM?
2. ¿Cuáles son los problemas que puede presentar el uso de LVM?



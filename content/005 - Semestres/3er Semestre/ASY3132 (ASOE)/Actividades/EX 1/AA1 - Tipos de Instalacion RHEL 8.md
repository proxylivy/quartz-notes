# Info

Objetivos
- Instala una distribución de sistema operativo servidor Linux (RedHat Enterprise Linux).
- Comprende la necesidad del correcto levantamiento de requerimientos dentro del diseño de la instalación de un servidor RHEL, para solucionar las problemáticas empresariales.
- Reconoce la diferencia entre un sistema operativo de servidor y uno de escritorio.
- Reconoce el sistema de licenciamiento de RHEL, comprendiendo sus ventajas.
- Identifica los conceptos y características asociadas a sistema Red Hat.
- Distingue los distintos tipos de entorno en el cual el S.O Linux puede ser instalado y genera una instalación adecuada a los requerimientos.
- Recoge información objetiva en base a datos y evidencias facilitando la resolución del problema.

Contexto: La empresa AMONG.US donde usted actualmente se desempeña como Administrador de Sistemas, solicita la instalación de 2 Servidores con S.O Linux RHEL 8. El primer equipo funcionará como servidor Principal de producción, el cual no debe tener interfaz gráfica (GUI), en cambio, el segundo equipo, será utilizado como Servidor de pruebas, para lo cual, se le solicita la instalación de este utilizando GNOME como GUI. 

Instrucciones
1. El/los estudiantes deberán habilitar dos máquinas virtuales con 20GB de almacenamiento, 2gb de memoria ram y 1vCPU.
2. Debe generar evidencias de cada aspecto solicitado por medio de screenshots

**Actividad**: Realizar la instalación de dos S.O RHEL, uno en cada Servidor (Maquinas Virtuales) con las siguientes características

1. VM 1
	- Enfocada en servidor
	- Sin cuenta adicional
	- Particionado:
		- `/boot` 512MB
		- `/home` 5GB
		- `swap` 2GB
		- `/` Resto del disco
	- Nombre de Host: Servidor + Inicial Nombre + Apellido + .Among.US (Ej: *ServidorPSantander.Among.US*)
	- Paquetes a Instalar
		- Servidor FTP
		- Servidor de Respaldo
		- Herramientas de desarrollo
2. VM 2
	- Enfocada en usuario
	- Crear cuenta para usuario (Su Nombre)
	- Particionado por defecto
	- Nombre de Host: Inicial Nombre + Apellido +.Among.US (Ej: *PSantander.Among.US*)
	- Paquetes a Instalar
		- Herramientas de Desarrollo
		- Cliente de Escritorio Remoto
		- Escritorio GNOME

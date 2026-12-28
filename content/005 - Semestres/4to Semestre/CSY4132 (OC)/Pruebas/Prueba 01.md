# Info

Materiales
- VirtualBox
	- Windows 10
	- Kali Linux (Alternativa a CyberOps)
	- Metasploitable

- Las máquinas virtuales deben estar con sus tarjetas de red en modo ADAPTADOR DE PUENTE o Red NAT (esto para lograr que trabajen bajo la misma red)
- Ejemplo de configuración de máquinas virtuales para adaptadores de red en VirtualBox

# Desarrollo

**Fase Grupo** (75%)

**1. Kali Linux**

1. Identificar IP asignada a equipo con Kali 2022 
2. Abrir terminal y ejecutar comando “netstat -tunap” (sin comillas) 
3. Identificar cada puerto a la escucha para el resultado del comando netstat -tunap Y EVIDENCIAR 
4. Descripción de cada puerto a la escucha  
5. Verificar conectividad desde equipo Kali hacia Windows mediante ping. (¿Lo logro?) Documente los pasos necesarios para solucionar los problemas de conectividad. 
6. Ejecutar programa de análisis de red WIRESHARK-GTK en modo superusuario (*DESDE ESTE PUNTO DEBEN EJECUTAR LAS INSTRUCCIONES SOLICITADAS EN SU MAQUINA DE WINDOWS EN PARALELO PARA OBTENER LOS RESULTADOS DESEADOS*)
	1. Analizar tráfico de red aplicando filtro FTP & FTP-data
	2. Identificar acciones realizadas en equipo Windows
		1. Ip de origen de conexión en Windows
		2. Puerto de origen en conexión en Windows
		3. Identificar cada comando realizado en su máquina con Windows desde wireshark.
7. Identificar PID asociado al servicio VSFTPD
8. Detener proceso asociado al servicio VSFTPD
9. Habilitar servicio WEB (apache2) y realizar la captura de tráfico correspondiente
10. Analizar la comunicación de 3 vías (3 way handshake) para la comunicación Web hacia el servidor de la maquina CyberOps explicando cada uno de los pasos de este método de comunicación.

**2. Windows**

1. Identificar IP asignada a adaptador de red Windows  
2. Identificar cada puerto a la escucha para el resultado del comando netstat -tunap 
3. Evidencias del resultado del comando netstat -a 
4. Descargue la suite de Microsoft (SysInternal) y analizar los siguientes requisitos con TCPView. 
5. Abra la pagina www.facebook.com e indique que numero puerto y PID asociado a la conexión y explicar brevemente que observan en la comunicación. 
6. Utilizar Process Explorer y analizar un archivo que estime conveniente con Virus Total y obtenga los IOC correspondientes del file obtenido. 
7. Verificar conectividad desde equipo con Windows a Linux (Kali Linux) (¿Lo logro?) Documente los pasos necesarios para solucionar los problemas de conectividad. 
8. Abrir entorno de comandos (símbolo de sistema o CMD) (*ESTE PROCESO TIENE QUE SER REALIZADO EN PARALELO MIENTRAS ANALIZA LA RED CON WIRESHARK EN SU MAQUINA KALI*)
	1. Crear y editar un archivo “alumnos.txt”, donde el contenido serán los nombres y apellidos del grupo de alumnos que está realizando la solemne.
	2. Realizar conexión FTP a máquina Metasploitable (ftp + ip maquina Linux)
	3. Utilizar credenciales de acceso de MV Metasploitable2
		- User: `msfadmin`
		- Pass: `123456`
	4. Crear un directorio dentro del FTP
	5. Listar carpetas
	6. Visualizar directorio de trabajo
	7. Crear un archivo de texto con el nombre de cada uno de los integrantes y subirlo al servidor FTP con el comando PUT.
	8. Enviar el archivo alumnos.txt al servidor Linux (“put alumnos.txt”)
	9. Verificar que archivo fue enviado

**Fase Individual** (25%)

Para realizar el desarrollo de este punto el grupo de alumnos deberá informar de alómenos 4 técnicas de Hardening para cada una de las arquitecturas trabajadas en esta evaluación,  el porcentaje obtenido en este ítem será promediado a su calificación grupal para obtener la nota final, las técnicas evidenciadas en este ítem deben ser acompañadas de los procedimientos respectivos.

EJEMPLO

Alumno Juan Perez
- Maquina Windows 1 Se sugiere asignar password robusta
	- Ingresar a su máquina de Windows
		- Ir a inicio – panel de control – cuentas de usuario
		- Cambiar contraseña
		- Elegir contraseña segura (entre 8 a 12 caracteres incluyendo Mayúsculas y caracteres especiales #$%&/)
- Maquina Windows - Se sugiere eliminar procesos innecesarios del inicio
- Maquina Kali - Se sugiere limitar puertos de acceso
- Maquina Kali - Se sugiere revisar periódicamente log de registro

# Extra

Por alguna razon, dice esto, pero...

Se indica algunos de los comandos a utilizar en esta evaluación aportando que unos comandos solo sirven para arquitectura en Windows, otros comandos solo para Metasplotable2-NCV y algunos para ambas arquitecturas, además es importante destacar que algunos comandos deben ser utilizados con argumentos para su correcto resultado.

- Ps (más argumentos)
- Mkdir  (más argumentos)
- Ls (más argumentos)
- Pwd
- Top
- Netstat  (más argumentos)
- Put (más argumentos)
- Ftp (más argumentos)
- Ipconfig
- Ifconfig
- Cat (más argumentos)
- Vim o cualquier editor de texto de su preferencia (más argumentos)
- Notepad o cualquier editor de texto de su preferencia (más argumentos)
- Find  (más argumentos)

# Info

**Escenario**

La empresa “CyberOps” es una importante empresa cuyo rubro es la educación superior, la cual se encuentra distribuida geográficamente de Arica a Punta Arenas. Dicha empresa ha decidido nuevamente contratar los servicios especializados de seguridad para implementar una serie de controles de seguridad para la Casa Matriz.

*Topologia*
![](https://slink.proxylivy.work/image/8069251b-fd8f-4920-b143-3d306acabd05.png)

Recuerde de configurar las interfaces de red de la máquina virtual Kali de la siguiente manera.
- Adaptador 1: NAT
- Adaptador 2: Red solo anfitrión
- Adaptador 3: Red Interna

# Desarrollo

**Implementación de Firewall con IPTables (20 puntos)**

- Realice el borrado de las reglas de Iptables de su máquina y realice las configuraciones necesarias para dropear todas las conexiones entrantes, salientes y de reenvío. (CAPTURA DE PANTALLA CON TODO LO SOLICITADO)
- Habilite una regla de NAT (Postrouting) para que la máquina de la red Interna pueda salir a Internet. . (CAPTURA DE PANTALLA CON TODO LO SOLICITADO)
- Configure una regla de Iptables que SÓLO permita el acceso vía SSH hacia su máquina Kali desde la red 192.168.100.0/24 (pruebe desde su máquina Windows) (CAPTURA DE PANTALLA CON TODO LO SOLICITADO)
- Habilitar una política de seguridad “FORWARD)  para que la máquina Kali  permita la comunicación por ICMP desde la red LAN (maquina Windows hacia la DMZ maquina Metasploitable)  (CAPTURA DE PANTALLA CON TODO LO SOLICITADO)

**Análisis de malware con KALI (25 puntos)**

- Realice la creación de un troyano con la herramienta msfvenom y Metaspolit Framewrok como contenedor (utilice como nombre del malware apellidos del grupo. Ejemplo Diaz_Soto.exe) (CAPTURA DE PANTALLA)
- Analice el malware creado en Virustotal para chequear el hash del archivo y el nivel detectado. (CAPTURA DE PANTALLA)
- Ejecute el malware en la máquina víctima (Windows) y visualice el servicio generado (CAPTURA DE PANTALLA)
- Muestre como evidencia la conexión remota realizada por el malware desde KALI mostrando el proceso del malware (diaz_soto.exe) y el ID de proceso. (CAPTURA DE PANTALLA)
- Abra un bloc de notas en la maquina victima donde aparezca el nombre completo y Rut de los integrantes. Luego desde KALI genere una captura de pantalla (CAPTURA DE PANTALLA)

**Implementación de cifrado simétricos y asimétrico con KALI (15 puntos)**

- Genere una llave privada de 2048 bits con los apellidos de los dos integrantes. (CAPTURA DE PANTALLA)
- Cree un archivo de texto ingrese su nombre y RUT como mensaje y calcule los digest de MD5 y SHA1. Debe ser un archivo por cada integrante del grupo. (CAPTURA DE PANTALLA)
- Obtenga la firma digital del archivo creado con el algoritmo de hash SHA1. Debe ser un archivo por cada integrante del grupo. (CAPTURA DE PANTALLA)

**Análisis de un archivo LOG de una maquina Linux en la Red entregado por el docente \[Archivo :  logentrantes.log\]. (15 Puntos)**

- Mostrar los últimos 10 registros del archivo .log . (CAPTURA DE PANTALLA)
- Analizar solamente las IP que han entrado a la maquina y enviarlas a un archivo llamado IPEntrantes-Nombreintegrantes.txt, Ejemplo(IPEntrantes-Diaz-Lopez.txt) . (CAPTURA DE PANTALLA)
- A través de un análisis con herramientas de BigData (db-ip.com) ver ubicación de las IP que han generado acceso a la máquina con las IP que son de origen del continente Asiático.
- Acá se les entrega un ejemplo de lo solicitado con la información de las IP analizadas con el archivo log de la maquina Linux.

Todas las evidencias con . (CAPTURA DE PANTALLA)

**INGENIERIA SOCIAL INVERSA (MAQUINA KALI) 20 puntos**

- Realice a través de Kali un ataque de ingeniería social inversa, en donde deberá utilizar dos herramientas distintas para generar este tipo de técnica de ataque.
- La primera herramienta  es “setoolkit” en donde debe clonar un sitio web para generar el ataque. . (CAPTURA DE PANTALLA)
- La segunda solicitud es investigar la herramienta  “Socialfish” que deben descargar e instalar en Kali 2022 del siguiente sitio [Github - UndeadSec/SocialFish](https://github.com/UndeadSec/SocialFish)
- La idea de esta segunda solicitud es que pueda instalar herramientas de ataques desde sitios como GitHub para utilizarlas en su máquina Kali para su posterior análisis.
- Como evidencia deberá captura alguna clave de uno de los integrantes del equipo, esto como prueba solamente “no ingresar claves personales”.

Cada evidencia con CAPTURA DE PANTALLA


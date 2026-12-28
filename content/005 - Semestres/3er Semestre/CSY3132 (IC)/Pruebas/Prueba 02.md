# Info

Prueba de [[005 - Semestres/3er Semestre/CSY3132 (IC)/CSY3132 (IC)|CSY3132 (IC)]]

## Actividad

I. Entregar ejemplos aplicados a la tríada de la ciberseguridad en servicios de red. Además, deberán listar equipamientos y contramedidas para minimizar los riesgos de un ataque a la red.

R: El equipo de seguridad puede centrar toda su atención en los recursos más importantes, las aplicaciones esenciales, en lugar de dispersar la inversión en toda la infraestructura. También cada una de las aplicaciones necesitan cierta protección por lo que están en una alta vulneración dentro del área de parches dentro de cada aplicación por los que también surgen distintas amenazas las cuales perjudican a cada una de los cifrados vulnerables en distintas aplicaciones.
- Meltdown/Spectre: Acabar con la vulnerabilidad es mediante el parcheado del sistema operativo, parche para Meltdown en OSX. Se crean archivos de códigos de infiltración de vulnerabilidades de ejecuciones otorgadas por el sistema código del kernel.
- Gestión de accesos: Es importante establecer políticas y procedimientos para controlar y gestionar el acceso a los sistemas y recursos de la infraestructura tecnológica. Esto implica la asignación de permisos adecuados a los usuarios y la implementación de controles de acceso basados en roles para limitar el acceso solo a las personas autorizadas.
- Actualizaciones y parches: Mantener todos los sistemas y software actualizados con los últimos parches de seguridad es crucial. Los proveedores de software lanzan regularmente actualizaciones y parches para corregir vulnerabilidades conocidas.
- HTTPS: el tráfico se enviaba por HTTP en texto plano. que no había nada encriptado y si alguien interceptaba el tráfico, todos sus datos quedaban expuestos, Con HTTPS, la versión segura, el tráfico está encriptado lo que el cliente y el servidor pasan por un proceso de comunicación de ida y vuelta para establecer una conexión segura.
- Firewall: NGFW Filtrado de paquetes que Inspeccionar cada paquete individual de datos y bloquear los paquetes peligrosos o inesperados los cuales tienen unas formas más seguras de poder tener segura los paquetes que fueron inspeccionados.

---

II. Explicar los diferentes malwares y códigos maliciosos que afectan en la actualidad a una red de datos, entregando ejemplos prácticos de vulnerabilidades aplicadas a equipamientos utilizados en la industria.

- Ejemplificar técnicamente cómo actúa un rootkit.
	- R: El rootkit primero busca una vulnerabilidad, luego genera un exploit para explotar la vulnerabilidad, despues instala una copia del rootkit dentro de la maquina cliente para tener acceso remotamente, esto permite al atacante conectarse al sistema comprometido de manera encubierta y controlarlo desde una ubicación remota. El rootkit puede utilizar técnicas de cifrado o comunicación a través de protocolos legítimos para evitar la detección.
	- R: En los parches de seguridad que no se actualizan puede quedar una brecha con vulnerabilidades en la cual se pueden conectar, este puede ser un computador final. Para evitar esto, se instala Software de seguridad y herramientas de monitoreo especialidad en rootkit.
- Ejemplificar técnicamente cómo se genera un ataque de tipo backdoor.
	- R: Primero la victima tiene que instalar una aplicación troyana la cual actuara como mediador, esta aplicación puede venir como adjunto en un correo no seguro, o en algun servidor inseguro o con la Ingenieria Social del atacante, ahora que la maquina ya esta infectada, el atacante esta a la escucha de la maquina, el uso que se le da, es hacer una botnet(Un monton de maquinas infectadas) y ejecutar ataques DoS.
- Explicar cómo funcionan los ataques de tipo phishing.
	- R: Lo mas usual es enviar correos electronicos o SMS con mensajes engañosos para hacer que alguna victima pique el anzuelo, el objetivo es conseguir informacion personal confidencial a travez de la Ingenieria Social en la mayoria de los casos. Se hacen mayormente de manera masiva, para que aprete el mas despitado sobre el link, aunque tambien se puede hacer de manera dirigida.
- Explicar la técnica de ingeniería social.
	- R: centran en la explotación de vulnerabilidades técnicas, la ingeniería social se enfoca en aprovechar la naturalezaHumana y su tendencia a confiar, obedecer y responder a ciertos estímulos psicológicos
	- R: Los atacantes se aprovechan de diversos sesgos y vulnerabilidades psicológicas comunes en las personas, Pueden apelar al deseo de ayuda, la curiosidad, el miedo, la necesidad de aprobación o cualquier otro mecanismo psicológico para influir en la conducta de la víctima y lograr sus objetivos.
- Entregar medidas para evitar estos tipos de ataques.
	- R: Mantén tu sistema operativo, navegadores web y aplicaciones actualizadas con los últimos parches de seguridad. Esto ayuda a cerrar vulnerabilidades conocidas que podrían ser explotadas en ataques de ingeniería social.
	- R: Si recibes una solicitud inesperada, especialmente si es urgente o parece demasiado buena para ser verdad, mantén la precaución. Tómate el tiempo para verificar la solicitud antes de tomar alguna acción.
	- R: Si sospechas has que tu proveedor de servicios o a la entidad que se está suplantando. También puedes informar el incidente a las autoridades competentes para ayudar a prevenir futuros ataques.
	- R: Utiliza contraseñas fuertes y únicas para tus cuentas en línea. Evita utilizar contraseñas obvias o fáciles de adivinar. Considera utilizar un administrador de contraseñas para gestionar de manera segura tus contraseñas.

---

III. Generar evidencia práctica a través de Kali Linux de un ataque MitM de ARP spoofing en una red de datos, explicando cómo se producen estas vulnerabilidades y cómo usted, como profesional del área, puede prevenir estos tipos de ataques.

¿Que es un ataque MiTM?

R: El ataque MiTM (Man in the Middle) es un tipo de ataque en donde el atacante se posiciona en el medio del tráfico entre una víctima y el acceso a internet. Esto se realiza con un ataque arp spoofing, el cual consiste en hacer que el atacante pase la nueva puerta de enlace de la víctima, para que esta tenga que pasar primero por la máquina atacante antes de que pueda salir a internet. Con esto, el atacante podría capturar y visualizar todo el tráfico de la víctima. 

Como se realiza el ataque ARP Spoofing

- Primero, levantamos dos máquinas: una máquina Kali y una máquina Windows 7. Las configuramos ambas con red nat con la dirección red 192.168.10.0/24.
	- Kali: `192.168.10.4/24`
	- Win: `192.168.10.5/24`
- En la máquina Windows, ejecutamos el comando netstat para ver la puerta de enlace de donde sale el equipo.
	- `netstat -nr`
	- `arp -a 192.168.10.1` (Obtener MAC del gateway)
- Nos vamos a la máquina Kali. Procedemos a instalar el paquete dsniff para poder tener las herramientas necesarias para realizar el arp spoofing.
	- `apt update`
	- `apt install dsniff`
- Ahora, procedemos a usar el comando arpspoof para suplantar la puerta de acceso la máquina Windows con nuestra máquina Kali.
	- `arpspoof -i eth0 -t 192.168.10.5 192.168.10.1`
- Ejecutamos nuevamente el comando arp en Windows y ahora vemos que la dirección MAC de la puerta de enlace ha cambiado a otra distinta.
	- `arp -a 192.168.10.1`
- Ahora, debemos darle paso a la máquina Windows para que esta pueda salir a internet, ya que en estos momentos no puede. Para esto, ejecutamos el siguiente comando:
	- `echo 1 > /proc/sys/net/ipv4/ip_forward`
- Abrimos Wireshark en Kali y podemos ver que, mediante el protocolo ICMP, podemos interceptar todo el tráfico originado desde la máquina Windows.

¿Cómo podemos protegernos ante este tipo de ataques?
- Utilizar firewall para controlar el tráfico entrante y saliente de la red, para filtrar el tráfico ARP de tal manera que solo puedan pasar ARP legítimas, y a su vez detectar y bloquear actividades maliciosas.
- Mantener dispositivos y sistemas operativos actualizados con los últimos parches de seguridad.
- Usar protocolos seguros y cifrados como HTTPS y ARPSEC, para dificultar la intercepción de tráfico para los atacantes.
- Monitorear la red e implementar herramientas de detección y escaneo, para verificar que no haya suplantación de MAC o IPs
- Implementar políticas de seguridad en la red, como limitar la cantidad de MACs que pueden acceder dentro de esta, configurar segmentación de subredes, vlans y DHCP snooping.

---

IV - Parte 1. Genere un cifrado de tipo 3DES cifrando en un archivo sus apellidos y, posteriormente, descifrarlo con la llave privada correspondiente.

*Cifrado Simétrico de tipo 3DES*
- En esta sección demostraremos el sistema de cifrado simétrico tipo 3DES. Crearemos un mensaje dentro de un archivo de texto y haremos una copia cifrada de este, para luego ser descifrada y comparada con el archivo original.
- Para empezar, usamos el comando openssl para generar una llave de encriptación rsa de 2048 bit, la cual llamaremos private.key.
	- `openssl genrsa -out private.key 2048`
	- `cat private.key`
- Luego, creamos el archivo de texto llamado "`mensaje.txt`", cuyo contenido vamos a cifrar.
	- `cat mensaje.txt`
- Ahora, usaremos el comando openssl enc para crear una versión cifrada del archivo de texto mediante el cifrado simétrico tipo 3DES, usando la llave encriptación creada anteriormente, con el parámetro -des-ede3-cbc.
	- `openssl enc -in mensaje.txt -out mensaje2.enc -e -des-ede3-cbc -k private.key -pbkdf2`
	- `cat mensaje2.enc`
- A continuación, procederemos a descifrar este archivo encriptado, usando los mismos parámetros usados anteriormente, pero ahora cambiando el indicador -e por el -d.
	- `openssl enc -in mensaje.enc -out mensaje2.txt -d -des-ede3-cbc -k private.key -pbkdf2`
	- `cat mensaje2.txt`
- Si lo comparamos con el comando cmp podremos ver que el mensaje original y el mensaje descifrado son iguales.
	- `cmp mensaje.txt mensaje2.txt`

---

IV - Parte 2. Genere un cifrado asimétrico de tipo RSA en donde deberá encriptar un archivo que contenga los nombres de los integrantes y su RUT. Recordar utilizar llave pública y privada para el cifrado del archivo y luego descifre el mensaje obtenido como salida en un segundo archivo y compárelos con el comando `cmp`.

Cifrado Asimétrico de tipo RSA
- Ahora, con la llave de encriptación previamente usada, vamos a crear otra versión encriptada del mensaje.txt. En esta ocasión, usaremos el cifrado asimétrico tipo RSA.
- Primero, usamos el comando openssl rsa para generar una llave pública basada en la llave privada creada anteriormente.
	- `openssl rsa -in private.key -pubout -out public.key`
- Procedemos a crear una versión cifrada asimétricamente del mensaje.txt con esta llave pública, usando el comando openssl rsautl.
	- `openssl rsautl -encrypt -inkey public.key -pubin -in mensaje.txt -out mensaje.enc`
	- `cat mensaje.enc`
- Ahora continuaremos con el proceso de descifrado. Ejecutaremos nuevamente el comando openssl rsautl, agregando el parámetro -decrypt.
- Debido a que se trata de un encriptado asimétrico, necesitaremos utilizar nuestra llave privada para poder descifrar el archivo.
	- `openssl rsautl -decrypt -inkey private.key -in mensaje.enc -out mensaje3.txt`
	- `cat mensaje3.txt`
- Una vez hecho esto, comparamos el mensaje original y el mensaje ya descifrado y verificamos que ambos son idénticos.
	- `cmp mensaje.txt mensaje3.txt`
	- `xxd mensaje.txt`
	- `xxd mensaje3.txt`

---

V. Explicar con sus palabras qué es el cifrado de datos simétrico y asimétrico (3DES, DES y AES), entregando ejemplos de su funcionamiento aplicado a la confidencialidad de la información.

R: El cifrado simétrico es un tipo de encriptación y desencriptación en el cual solo se usa una llave para todo el proceso. Los algoritmos de cifrado estan basados en matematicas booleanas y transposicion, su mayor caracteristica de seguridad es la contraseña en si, por lo que se hacen ataques de fuerza bruta en su mayoria de ataques, la longitud de bits importa, entre mas, mas posibles llaves hay.

R: El cifrado asimétrico se caracteriza por no usar una sola llave, sino que se usan 2, una publica y una privada, al cifrar un archivo, se manda con la llave publica, el receptor al recibirlo, lo cifra otra vez y manda de vuelta para que el primer usuario descifre el mensaje y lo envie para que el receptor ahora lo descrifre y pueda leer el mensaje, de esta forma, ademas de tener seguridad por la contraseña, hay mas elaboracion en el algoritmo, la mayor desventaja de este modo de cifrar es que necesita mas recursos, los mensajes de cifrado son mas largos y el mensaje cifrado es mas pesado que el original, SSH hace uso de estas llaves por ejemplo.

R: Algunos algoritmos de cifrado simetrico son DES, 3DES y AES DES es un algoritmo de cifrado con una longitud de claves de 56 bits, nació en los 70' y es reemplazado en su mayoría con AES. 3DES nació en el 98' como sucesión directa de DES, esta mayormente en desuso, aunque se usa en tarjetas de crédito AES puede encriptar en bloques de 128, 192 y 256 bits, y puede desencriptar por bloques de 128 bits, lo que lo hace mas seguro. Un ejemplo de cifrado simétrico aplicado a la confidencialidad de la informacion es cuando, por ejemplo, la persona 1 quiere enviarle archivos sensibles a la persona 2 pero tiene miedo a que sea intereceptado y leido, por lo que necesita una forma de enviarlo(Transporte) seguro, aquí entra el cifrado, tanto para mantener en la computadora puede cifrarlos y luego al enviarlos, se cifraran otra vez, por lo tanto, la persona 2 se asegura que no hay manera de poder leer el contenido, se respeta la confidencialidad de la informacion en Almacenamiento y transito.

---

VI. Explicar con sus palabras cómo funcionan los hash dentro de la comunicación de datos, diferenciando el algoritmo MD5 y SHA, entregando ejemplos de estos dos tipos de hash.

R: Un hash es un algoritmo matematico que transforma cualquier archivo a una serie de numeros y letras con un largo dinamico o estatico, existen varios algoritmos de hash, pero los mas importantes son MD5 y SHA. El algoritmo MD5 fue usado por un tiempo como encriptacion pero ahora es usado como autenticacion, tiene una longitud de 128 bits aunque usualmente se ven 32 caracteres, si modifica un solo bit, el codigo md5 sera completamente diferente, solo las copias identicas tendran el mismo md5, aunque no es seguro ante la manipulacion profunda de algun archivo, llamado “Colision MD5”, asi que tiene sus mañas.

R: El Algoritmo SHA se origino debido a que en 1996 se encontro vulnerabilidades en MD5, la NSA se puso manos a la obra e hizo SHA-0, luego mejorando a SHA-1 y despues con SHA-2 se extendio a SHA-224, SHA-256, SHA-384 y SHA-512, Funciona de manera Unidireccional por lo que puedes generar hash de todo pero no puedes generar contenido desde los hash, SHA-256 es el mas utilizado, su resultado sera de 256 bits o 34 bytes o 64 numeros y letras.

R: SHA-3 es el nuevo estandar creado en 2015 para ser mas seguro ante fuerza bruta. Los hash se usan para la verificacion y autenticidad de cualquier archivo, si tiene alguna modificacion sera radicalmente diferente al que estaba antes, delatando alguna modificacion, como buenas practicar, se deben verificar con el autor original el md5 y Sha para que no hayan problemas. Tambien se usan listas de por ejemplo, malware en el cual se puede detectar un patron o codigo entero malicioso y avisar cuando coincida, asi es como funcionan antivirus como los de kaspersky. Como ejemplo le enviare este trabajo con una suma de verificacion SHA-256.

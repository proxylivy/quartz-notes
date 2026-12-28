# Info

Se usara un VM Kali Linux y un Windows 7

Los anexos estan disponibles espejados en [Copyparty](https://copyparty.proxylivy.work/Duoc/Conectividad%20y%20Redes/3er%20Semestre/CSY3122%20(IC)/ET/) en caso de que dejen de existir en Google Drive

Instrucciones:
- Deben realizar el informe en Word, describiendo y evidenciando con capturas de pantalla cada punto solicitado. Considere introducción, desarrollo, conclusiones, y fuentes de información. Use Calibri 11, justificado, espaciado de 1,5.
- La interfaz de la máquina virtual de Kali Linux, debe ser puente o Anfitrión cuando se necesite conectividad entre Kali y su equipo Windows e interfaz NAT, Puente o Red NAT cuando sólo se necesite salida a Internet desde la máquina virtual.
- Las capturas de pantalla deben evidenciar que es suyo, y para eso, personalice el fondo de pantalla, por ejemplo, así:
	- Modifica `/etc/hostname` y `/etc/hosts`
	- Utiliza `sudo hostnamectl set-hostname "hostname"`

> [!IMPORTANT]- Evita que Kali se maree
> 0. Instala [Kali Linux](https://www.kali.org/get-kali/#kali-virtual-machines) en su ultima version para virtualbox, recomiendo la version Weekly debido a que los paquetes estan mas actualizados
> 1. Configura las 3 interfaces desde Virtualbox con la configuracion pedida en la tabla
> 2. Enciende la maquina
> 3. La interfaz `Red Interna` es la genera el problema, debes configurarla a mano
> 4. Abre una terminal, ejecuta `dhclient` y luego `ip -br a`, anota la interfaz que no esta configurada
> 5. Busca en el menu `Advanced Network`, Configura la interfaz desde el menu, configura su IP y mascara
> 6. Reinicia la maquina y revisa que consiga sus ip correctamente

Contexto: “**Informe de ciberseguridad empresa “CloudSystems SA**”

La empresa CloudSystems SA, se dedica a brindar servicios TI a varias pymes a través de servicios on-premise y en la nube, lo que le permite cubrir todo el territorio nacional. La empresa ha decidido contratar servicios de ciberseguridad para hacer un estudio de cómo está actualmente y mejorar la seguridad de la información y lo ha contactado para ese servicio. Usted, como experto, debe asesorar, recomendar, investigar, configurar y probar, de tal manera que todo lo que hace funciona y cumple con lo solicitado.

Debe realizar un informe con lo solicitado y ser lo más preciso posible en la metodología, pero no extenso en las descripciones y definiciones. Agregue imágenes y capturas de pantalla de lo realizado.

I. **Investigacion de Ataques**

Debe investigar y documentar qué son los ataques “de cadena de suministro”, y describa uno de ellos. Hay varios de gran envergadura e impacto a nivel mundial. Entregue recomendaciones a la empresa para disminuir el riesgo de ser víctima de alguno de ellos. Describa con sus palabras, agregue imágenes (capturas de pantalla) y no se extienda tanto, sea breve.

II. **Analisis Dinamico de Malware**

Lecturas Recomendadas
- [VirusTotal](https://www.virustotal.com/gui/)
- [Any Run](https://app.any.run/)

Usando las herramientas de Kali Linux (msfvenom) con interfaz Puente o Nat, y una aplicación portable ejecutable (PE), debe crear un malware que genere una shell reversa hacia su equipo atacante. Debe ser para Windows de 32 bits y el payload `windows/shell_reverse_tcp`. Use plataformas de análisis dinámico como virustotal y Any Run para obtener los IoC (Indicadores de Compromiso) y comprobar si es detectado como malware por las diferentes herramientas antimalware. Los IoC deben ser en texto y agregue capturas de lo realizado.

III. **Auditoria Contraseña Windows**

Lecturas recomendadas
- [Github - ncontador/cybersecurityforall - win7](https://github.com/ncontador/cybersecurityforall/blob/main/win7)

Le han solicitado realizar una auditoría a las contraseñas de usuarios de un equipo Windows. Han obtenido los hashs del sistema, y necesitan validar si son robustas o no. Descargue el archivo capturado y analice:
- Debe obtener los usuarios y sus contraseñas. Use las herramientas de Kali (JTR, hashcat). Realice capturas del proceso.
- Entregue 3 recomendaciones de gestión correctas de contraseñas.

IV. **Proteccion del Servidor**

La empresa está muy preocupada por la seguridad de uno de sus servidores Linux. Ese servidor tiene servicios WEB (http, https), FTP y SSH a los cuales desea dar acceso, pero de manera controlada y a ningún otro servicio, sólo a esos 3.

Debe agregar reglas de protección restrictivas al servidor, o sea, que bloqueen todo lo desconocido, y que permitan http (80), https (443), ftp (21) desde cualquier origen y SSH (22) sólo desde su computador personal, además, agregue una regla que permita hacer ping desde su equipo personal hacia el servidor.

V. **Ataques LAN**

Están muy preocupados por posibles ataques en la capa de acceso a la red, y le han solicitado probar si es posible realizar ARP poisoning, MAC spoofing y ataques de hombre del medio (MiTM). Para eso debe realizar un ataque de arp spoofing, suplantando a una víctima de la red y a su gateway, de tal manera de capturar tráfico de la víctima hacia y desde Internet. Si se han aplicado los controles y medidas correctas de seguridad, ese ataque no debería tener éxito.
- Realice el ataque de arp spoofing, el que le permitirá realizar un ataque de hombre del medio.
- Capture tráfico de la víctima, aprovechando el ataque de MiTM.

VI. **Verificacion de Integridad de archivos**

Lecturas Recomendadas
- [Github - ncontador/cybersecurityforall](https://github.com/ncontador/cybersecurityforall)
	- [Desolacion.rar](https://github.com/ncontador/cybersecurityforall/raw/main/Desolacion.rar)
	- [Piececitos.rar](https://github.com/ncontador/cybersecurityforall/raw/main/Piececitos.rar)
	- [Riqueza.rar](https://github.com/ncontador/cybersecurityforall/raw/main/Riqueza.rar)

En la empresa sospechan que algunos archivos han sido modificados, eso puede ser por corrupción, alteración maliciosa, o infección. Por tal motivo le han pedido que verifique la integridad de varios archivos. 

Use la herramienta con la que se sienta más cómo para obtener los hashes MD5, SHA1, y SHA256 de los siguientes archivos. Descargue y obtenga los hashes de cada archivo comprimido y descomprimido y compare ambos.

VII. **Criptografia, Confidencialidad de la informacion**

Lecturas Recomendadas
- [Google Drive - Archivo DEScifrado](https://drive.google.com/file/d/11SF6UcnM6FAcETMhh-k-X1fQos5fZjjA/view?usp=sharing)
- [Google Drive - Archivo AEScifrado](https://drive.google.com/file/d/1FT8dp_lQRTdPe6JIZNOfXzzQWdNeE1DC/view?usp=sharing)
- [Google Drive - Archivo RSAcifrado](https://drive.google.com/file/d/1WFa2f3OMHhz1e7V1cFUuBuA5LXabpagp/view?usp=sharing)
- [Google Drive - privada.key](https://drive.google.com/file/d/1DrMNnLhcG1dtFKDFVKUx4HzQc4AbVv7T/view?usp=sharing)

Proteger la información contra lecturas no autorizadas es una preocupación constante de la empresa, sobre todo porque maneja datos sensibles de los clientes, socios y de ellos mismos. La empresa ha enviado información sensible a sus clientes, pero se cree que las claves son débiles. Su misión es descifrar los archivos. Lo siguiente es lo que le han pedido:
- Descargue el archivo "DEScifrado" con Triple DES, se cree que la contraseña es la mas utilizada en el mundo en 2020
- Descargue el archivo "AEScifrado" con AES-256-CBC, la contraseña es una de las 5 mas usadas durante el 2020 en el mundo
- Descargue el archivo "RSAcifrado", El mensaje fue cifrado con una clave pública, descargue el mensaje y la clave privada para descifrar
- El par privado fue filtrado o compartido por error, uselo

VIII. **Capturas de Trafico**

Lecturas Recomendadas
- [Github - ncontador/cybersecurityforall](https://github.com/ncontador/cybersecurityforall/)
	- [CapturaWEB.pcapng](https://github.com/ncontador/cybersecurityforall/raw/main/CapturaWEB.pcapng)
	- [CapturaFTP.pcapng](https://github.com/ncontador/cybersecurityforall/raw/main/CapturaFTP.pcapng)

Se han descubierto accesos no autorizados a servicios http y ftp, y durante una auditoría ha capturado tráfico que debe analizar. Para comprobar si es efectivo que es posible obtener las credenciales escuchando el tráfico de la red, le han entregado archivos de captura que debe analizar. Obtenga las credenciales de los servicios web y ftp de los siguientes archivos. Use Wireshark para abrirlos y analizar.
- Descargue captura web y obtenga las credenciales de acceso a HTTP
- Descargue captura web y obtenga las credenciales de acceso a FTP


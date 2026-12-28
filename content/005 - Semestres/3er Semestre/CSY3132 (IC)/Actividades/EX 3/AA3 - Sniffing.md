# Info

Deberas utilizar una VM con Kali Linux y otro con Metasploitable II

## Actividad

1. Levante el VM Kali y Metasploitable II, ambas con interfaz de red en modo Red NAT
2. Ingresa a la consola del VM Metasploitable II con las siguientes credenciales
	- User: `msfadmin`
	- Pass: `msfadmin`
3. Ejecuta Wireshark en Kali e inicia la captura de paquetes
4. Realiza una conexion desde Kali a Metasploitable II mediante telnet, usando las credenciales
5. Revisa el trafico de la conexion telnet en Wireshark
6. Revisa las credenciales capturadas con la opcion "Follow -> TCP Stream"
7. Realize la conexion con el comando FTP usando las mismas credenciales
	- `ftp {ip_metasploitable}`
	- `ls`
	- `dir`
8. Ve a Wireshark y otra vez toca un mensaje de FTP y selecciona "Follow -> TCP Stream"
9. Conectate con el navegador de Kali, al sitio web del VM Metasploitable II
10. Ve a "DVWA" e ingresa las siguientes credenciales
	- User: `admin`
	- Pass: `admin`
11. Ve a Wireshark y usa el filtro "`http`", y selecciona un mensaje "POST". Y selecciona "Follow -> TCP Stream". Podrias visualizar las credenciales del usuario
12. Realiza una conexion Metasploitable II usando SSH y ejecuta un par de comandos
	- `ssh msfadmin@{ip_metasploitable}`
	- `ls`
	- `pwd`
13. Visualiza la captura de trafico en Wireshark
14. Intenta capturar las credenciales del usuario, y como puedes ver, el contenido esta cifrado, por lo que no es util la tecnica de sniffing
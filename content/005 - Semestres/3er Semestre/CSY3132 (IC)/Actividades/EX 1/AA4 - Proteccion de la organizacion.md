# Info

Descripcion: Realizar la configuración de un firewall IPTables de acuerdo con los requerimientos de la empresa

Debes utilizan un VM con Windows 7 y otro con Kali Linux

Contexto: Usted ha sido contratado por la empresa “Scan Security” para implementar las siguientes reglas de Ciberseguridad en el firewall IPTables de su máquina Kali

## Actividad

1. Instale el servidor Kali Linux con la interfaz de red en modo puente (no olvide reiniciar la direccion MAC)
2. Ejecute el comando `iptables –L` para ver las reglas configuradas.
3. Prueba una conexión ping permanente a la interfaz eth0 de la máquina virtual y vea que sucede.
4. Ejecute el comando: `iptables -P INPUT DROP` (el ping deberia cortarse)
5. Ejecuta `iptables -L` y revisa el cambio a comparacion del paso 2.

Para que sirve el comando `iptables -F`

6. Configure el firewall IPTables en modo “denegar todo” con los siguientes comandos:
	- `iptables -P INPUT DROP`
	- `iptables -P OUTPUT DROP`
	- `iptables -P FORWARD DROP`
	- Revisa los cambio con `iptables -L`
7. Levante el servicio web en su servidor Kali con el comando: `service apache2 start`
8. Realizar una regla para permitir la conexión web al servidor Kali Linux, ejecute lo siguiente:
	- `iptables -A INPUT -p tcp --dport 80 -j ACCEPT`
	- `iptables -A OUTPUT -p tcp --sport 80 -j ACCEPT`
	- Revisa los cambios con `iptables -L`
9. Intente conectarse vía web al servidor Linux y observe que sucede.
10. Ejecute el comando `iptables –F` en inténtelo nuevamente. ¿Cuál fue el resultado?
11. Permita la ejecución de icmp hacia el servidor Linux, ejecute el siguiente comando:
	- `iptables -A INPUT -p icmp -j ACCEPT`
	- `iptables -A OUTPUT -p icmp -j ACCEPT`
	- Revisa los cambios con `iptables -L`
12. Realice un ping permanente desde su estación de trabajo y observe lo que sucede
13. Inicie el servicio SSH con el siguiente comando: `service ssh start`
14. Configure las reglas necesarias con su compañero para:
	- Impedir el acceso al servicio SSH desde su máquina Kali Linux
	- Impedir el acceso al servicio SSH desde la máquina de su compañero
15. Comprobación de FW de estado
	- Borre las reglas de iptables
	- Realice una conexión ssh al servidor Linux y manténgala abierta
	- Ejecute una regla que impida la conexión ssh hacia el servidor Linux
	- Analice que pasa con la conexión ssh





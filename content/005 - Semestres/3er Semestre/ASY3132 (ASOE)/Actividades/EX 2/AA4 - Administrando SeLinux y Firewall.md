# Info

Objetivos
- Verifica seguridad del sistema operativo, utilizando técnicas de hardening.
- Utiliza herramientas de Seguridad en sistemas operativos RedHat (gestión de Firewall y SELinux).
- Configura herramientas de Seguridad en sistemas operativos RedHat (gestión de Firewall y SELinux).
- Reconoce y valida criterios de integridad y seguridad lógica del sistema operativo linux.

Contexto: La empresa de ciberseguridad TryHackMe le ha solicitado cooperación en la implementación básica de seguridad en los equipos sus clientes, por lo que es contratado para desarrollar dicha actividad. 

## Actividad

Para realizar correctamente esta actividad, debe contar con una máquina virtual corriendo el sistema operativo RedHat Enterprise Linux 8.X.

- SELinux
	- Verifique que SELinux se encuentre en modo enforcing, si no, actívelo.
	- Realizar los pasos necesarios para cambiar el puerto del servicio ssh desde el 22 al 2222 y que SELinux permita su ejecución.
- Firewalld
	- Verificar las reglas actuales del firewall
	- Prohibir todo el tráfico, excepto ICMP y el acceso SSH.
	- Abrir los puertos 139 y 445 del protocolo tcp para la zona publica de manera permanente.
	- Para la zona interna habilitar los puertos de los servicios http, dns y dhcp.
	- Denegar todo tipo de tráfico para el resto de las zonas.

Preguntas
1. ¿Cuáles son las ventajas de las distintas zonas del Firewall?
2. ¿Es recomendable dejar desactivado SELinux? Argumente:


# Info

Los anexos contiene un video sobre Portal Cautivo

Lecturas Recomendadas
- [Xataka - Caos en la seguridad WiFi: un repaso a las vulnerabilidades de WEP, WPA, y WPA2](https://www.xataka.com/seguridad/caos-en-la-seguridad-wifi-un-repaso-a-las-vulnerabilidades-de-wep-wap-y-wap2)

Descripcion: interioricen con el uso de la herramienta Packet Tracer configurando una topología de red corporativa con enlaces inalámbricos.

# Actividad

## Parte 1

**Configuraciones**

Diagrama de topologia

![](https://slink.proxylivy.work/image/554ce7bf-bf1b-4fb2-a988-b0eb863bdc28.png)


- Router
	- Nombres en los equipos
	- MD5 (cisco123)
	- Acceso remoto (telnet y SSH)
	- Configuración del enrutamiento inter-vlan
	- Asignar las direcciones IP según topología
- Switch
	- Configuración de VLANs
	- Asignación de los puertos en sus VLANs respectivas
- Router Linksys WRT300N
	- Cambiar el SSID por defecto por otro (elección del alumno)
	- Establecer la configuración IP para Linksys WRT300N
	- Establecer la configuración DHCP
	- Activar la administración remota
- Habilitar la seguridad de acceso inalámbrico
	- Deshabilitar el encubrimiento SSID
	- Establecer el filtrado MAC para que solo el PC3 pueda acceder a la red y tener conectividad hacía los demás PC
	- Configurar contraseña WPA2 (elección del alumno)
	- Encriptar el tráfico con el hash AES
- Configurar el PC3
	- En la GUI del PC configurar la contraseña WPA2
	- Verificar la configuración DHCP y conectarse al router inalámbrico 
- Verificar la conectividad completa

## Parte 2

Debido a el uso de imagenes, dejare este PDF en los anexos

**Portal Cautivo**

Recursos necesarios para realizar la actividad
- Router Mikrotik
- Aplicación Winbox (la última versión)
- Cable de red derecho

1. **Levantamiento previo de una Red WiFi**

Habilite el router Mikrotik para que obtenga Internet desde la sala y entregue conexión WiFi Use canal 11, SSID: Captive_Portal_TDTx, servidor DHCP: 192.168.1x.100 a 192.168.1x.150, puerta de enlace 192.168.1x.1, donde x= número del grupo de trabajo asignado por el profesor.

2. **Programación y activación del Captive Portal**

Ingrese al Setup del Router Mikrotik, y dentro de este siga la siguiente ruta que se muetra en la figura: IP > Hotspot

Elija la Interfaz que levantará la conexión a Internet. Y presione Next.

Elija la red que programó en el punto1 según su grupo y presione Next. Habilite el rango de IP en que actuará el Hotspot

Desactive certificado SSL y elija IP SMTP

Si ya tuviera configurado el DNS Cache estos valores aparecerán automáticamente, sino, pues lo tendremos que agregar manualmente. Habilite el nombre de los DNS: `http://login.hot.net/`

Defina el User y Password que tendrá el Hot-Spot

Pruebe si el Portal Cautivo está activo accediendo a `http://login.hot.net/login`

3. **Persolización de Hotspot**

Cree 2 redes con sus correspondientes Hot Spot (y Portales Cautivos) Tottus Free y tottus-wl1. Desactive modo WPS y ajuste el perfil de seguridad con los Hotspot

Personalice el Captive Portal (Hot Spot) con imágenes de fondo. Cargalas y prueba su presentación. Defina un usuario para cada integrante del grupo de trabajo.

Pruebe que funciona su captive portal y validación programada.


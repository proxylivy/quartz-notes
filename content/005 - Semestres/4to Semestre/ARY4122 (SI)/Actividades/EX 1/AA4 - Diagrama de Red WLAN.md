# Info

Descripcion: Relacionar los conceptos vistos en clases de los diferentes tipos de enlaces inalámbricas WDS, junto con los elementos y disposición de cada uno en una solución de conectividad usando para ello el diseño de un enlace WDS Repetidor.

# Actividad

## Parte 1

**Red WiFi WLAN**

En esta parte Ud. Debe crear la red WiFi que posteriormente repetirá. Use para ello la siguiente configuración:
- SSID = `TDT6501_Gx`
- DHCP: desde `192.168.1x.100` a `192.168.1x.150`
- Puerta de enlace en `192.168.1x.1` (donde x es el número del grupo de trabajo que le asigne su profesor)

Conecte a la red Interna para obtener conexión Internet, programe según criterios de diseño de su sala, DHCP o IP Fija (en este caso, tome los datos de un PC). Entonces, con estos datos programe un router WiFi y pruebe conexiones con PCs con adaptador WiFi y sí disponen en su grupo Smartphone con WiFi prueben también con ellos.  

## Parte 2

**Red WDS con Repetidor**

En esta parte Ud. deberá asociar un AP o Repetidor como un repetidor de la señal del router WiFi que programó en el punto anterior. En este caso tomaremos como ejemplo la programación de un AP TP-Link, sin embargo, el proceso es semejantes en marcas como Cisco, DLink, Cisco Linksys, salvo Mikrotik.

En TP-Link los AP tiene IP por default en 192.168.0.254, esto cuando se resetea el equipo. En Cisco Linksys es 192.168.1.254, pero conviene verificar en el manual o en las placas de datos impresas en la carcasa de los aparatos.  

Conexión al PC de programación. Luego de resetar el AP, conectamos con un cable de red directo el AP con el PC que usaremos para programarlo. Luego, en el PC debemos usar un direccionamiento IP fijo que esté en el rango del direccionamiento del AP para poder entrar al setup de este. Entonces, para el AP TP-Link, programamos en el PC, tal como muestra la figura, sin puerta de enlace.
- Direccion IP: `192.168.0.100`
- Mascara de subred: `255.255.255.0`
- Puerta de enlace predeterminada: `VACIO`

Abrimos un navegador y en el campo de dirección o url colocamos la dirección IP del AP: `192.168.0.254`

Llegamos a una ventana de validación de credenciales de acceso, las cuales por default son
- User: `admin`
- Pass: `admin`

Luego debes configurar el AP en modo "Repeater", para eso, en la página Quick Setup, buscamos el lugar donde se elige el modo de operación del equipo, en este caso en “Operation Mode” y elegimos el modo “Repeater” 

Cambiamos a la pestaña “Wireless Setting”  y realizamos las siguientes acciones:
1. Botón  “Survey”: presionamos este botón que nos permite escanear el área y encontrar todas las señales WiFi que están en la zona
2. Presionamos “Connect” sobre la red con SSID `TDT6501_G1`, con lo cual, se carga lo siguiente
	- Repeater Mode: `Universal Repeater`
	- Wireless Name of Root AP: `TDT6501_G1`
	- MAC Address of Root AP: `XX-XX-XX-XX-XX-XX` (Tonto el que copia esto, se autorellena...)
3. Seguridad: en la pantalla anterior, se debe activar el mismo tipo de seguridad y la misma clave que se definió en el router WiFi.
4. DHCP desactivado: Se debe desactivar el DHCP del AP para que no existan conflictos y todas las IPs sean administradas desde el Router WiFi.
5. Guardar la configuración y Carga de ella: finalmente presione guardar y el AP entrará en etapa restart para que los cambios tomen efecto. Una vez confirmado esto, el PC deberá volver a ponerse en IP dinámica y liberarlo para que se conecte a la red WiFi.

Finalmente, Para chequear la conexión, deberá conectarse a la red. El dispositivo de conexión siempre buscará aquel con que tiene mejor señal. Verifique a cuál de los aparatos se ha conectado al router o al AP, para ello debe fijarse en la MAC del aparato al que se conectó. 

Cómo en la información de Windows no se entregan muchos datos, es conveniente que use un programa como “inSSIDer-scanner wifi” para chequear la conexión. 

# Linkografia

Links Hacia Material de Proveedores de Sistemas Wireless:

1. [Ubiquiti Store (Equipos Wireless)](https://store.ui.com/us/en/category/all-wifi)
2. [Cisco - Wireless](https://www.cisco.com/site/us/en/products/networking/wireless/index.html)
3. [Mikrotik Products](https://mikrotik.com/products)
4. [Antenas.cl (EN MANTENCION)](https://www.antenas.cl/) (Vendedor para consultar precios)
# Info

**Contexto**

En la empresa “DRY7122 S.A” se encuentran listo con su entrenamiento en redes programables, por lo cual deberán demostrar y exponer las destrezas y habilidades que han adquirido durante todo este proceso pasando por una variedad de tecnología que incluye el uso de lenguaje de programación, lo que permitirá a esta empresa estar a la vanguardia y actualizada en el futuro de las redes.

**Materiales**
- Deberá contar con la máquina virtual DEVASC. 
- Debe tener instalado Postman en su última versión disponible. 
- Debe tener importado en virtualbox el router CSR1000v. 
- Tener instalado Python, además de tener instalado los módulos pip install, requests, tabulate, ncclcient, pyang, netmilo y xmltodict. 
- Tener creada cuenta en GitHub.
- Se utilizará sandbox Cisco SD-WAN a través del sitio web de Devnet de Cisco.

# Requerimientos

**Item 1**

Se solicita crear un repositorio en GitHub y script en Python que cumpla con los siguientes requerimientos.
- Crear un repositorio público con el nombre de Examen Transversal Programación y Redes Virtualizadas – DRY7122
- En la descripción deberá colocar Archivos Examen Transversal DRY7122 
- En directorio crear script en Python que se imprima en una lista los nombres y apellidos de los integrantes del grupo. 
- En directorio crear script en Python que al ejecutar el usuario coloque el número de VLAN, y indique en pantalla si corresponde a una VLAN del rango normal o el rango extendido.
- El directorio debe tener la configuración necesaria para ser iniciado con Git, utilizar Git commit con información a elección y que los scripts desarrollados en Python queden alojados en GitHub.

**Item 2**

Se solicita crear un script en Python que realice lo siguiente:
- Mida la distancia entre una ciudad de Chile y una ciudad de Argentina. 
- Solicitar “Ciudad de Origen” y “Ciudad de Destino”, en español. 
- Mostrar la duración del viaje en millas, kilómetros y la duración del viaje. 
- Mostrar la narrativa del viaje. 
- Que permita elegir tipo de medio de transporte a utilizar. 
- Que permita salir con la letra s.
- El script debe ser subido al repositorio de GitHub con un commit a elección.

**Item 3**

Se solicita crear un script en Python que realice lo siguiente:
- Tener los códigos requeridos que permita importar la gestión de claves y el uso de base de datos SQL. 
- Debe tener los códigos necesarios que permita al archivo crear el sitio web, el cual utilizará el puerto 5800. 
- Ingresar los códigos respectivos para almacenar usuarios y contraseñas en hash. 
- A través de comando respective, validará los usuarios, que en este caso serán los nombres de los integrantes el examen, las contraseñas a utilizar será a elección. 
- Demostrar a través de aplicación DB Browser para SQLite que aparezcan los nombres de los integrantes y el hash de contraseña. 
- El script debe ser subido al repositorio de GitHub con un commit a elección.

**Item 4**

Se solicita las siguientes configuraciones desde DEVASC al router CSR1000v, donde deberá demostrar:
- Demostrar la conexión desde máquina virtual DEVASC al router CSR1000v mediante SSH usando NETCONF.
- Mediante ncclient cambiar el nombre del router. Debe utilizar los apellidos de los integrantes del grupo.
- Crear la interfaz loopback 11 con la dirección IPv4 11.11.11.11/32.

**Item 5**

Se solicita las siguientes configuraciones desde Postman al router CSR1000v, donde deberá demostrar:
- Borrar la interfaz loopback 11 creada anteriormente. 
- Crear la interfaz loopback 22 con la dirección IPv4 22.22.22.22/32 la cual deberá quedar apagada.
- Listar las interfaces del router en formato JSON.

**Item 6**

Se solicita las siguientes configuraciones desde DEVASC al router CSR1000v, donde deberá demostrar:
- A través de Ansible, deberá crear un playbook que permita asignar direccionamiento IPv6 3001:ABCD:ABCD:1::1/128 y link local FE80::1 a la interfaz loopback 33.
- A través de Ansible ,deberá crear un playbook que permita generar un respaldo de la configuración del router con el comando show running-config. 
- A través de Ansible, deberá instalar el servicio Apache, el cual deberá utilizar el puerto 9999 para acceder a dicho servicio.

**Item 7**

Se solicita obtener información del router CSR1000v utilizando netmiko en Python:
- Configurar EIGRP Nombrado a nivel IPv4/IPv6 con AS a elección. Debe configurar interfaces pasivas respectivas y debe mostrar el resultado con el comando show running-config | section eigrp
- Obtener información de las IP y estado de las interfaces usando comando show en el script.
- Obtener el running-config usando un comando show en el script. 
- Obtener el show version usando un comando en el script. 

**Item 8**

Lecturas Recomendadas
- [Cisco Developer](https://developer.cisco.com/)

Se solicita reservar el sandbox SD-WAN en el sitio web de Devnet, además de explicar algunos requerimientos de esta solución:

Utilizando Postman realizar la autenticación a equipo controlador.
- Obtener el token para gestionar el equipo vManage.
- Revisar el estado de los equipos de vManage utilizando `https://10.10.20.90:443/dataservice/device/monitor`
- Revisar las estadísticas de interfaces de los equipos de vManage utilizando: `https://10.10.20.90:443/dataservice/statistics/interface`
- Explicar cómo opera el plano de control y de datos en SD-WAN.
- Explicar que impulso esta tecnología y que evolución puede tener con la Inteligencia Artificial.

Luego deberán preparar una presentación, de acuerdo con las evidencias generadas, el alumno, deberá exponer de forma individual. Para finalmente, responder 4 preguntas que abordan las temáticas de características de SD-WAN, características de las redes programables, los formatos XML, JSON y YAML y explicar características de los scripts realizados en Python. Todo lo relacionado con la presentación será de carácter individual.

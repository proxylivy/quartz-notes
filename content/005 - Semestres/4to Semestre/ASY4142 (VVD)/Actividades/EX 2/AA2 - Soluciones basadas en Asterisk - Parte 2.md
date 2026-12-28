# Info

Los anexos incluyen videos explicativos sobre la clase

Descripcion: Implemente soluciones de comunicaciones utilizando la interfaz gráfica Web Issabel para levantar en forma masiva extensiones (anexos), reconozcas e implementes en Issabel terminales físicos, como son los teléfonos IP y finalmente habilite e implemente Video llamadas en Issabel a través del uso de softphone con la capacidad de video llamadas.

# Actividad

Materiales
- 1 Imagen Exportada de Issabel desde la clase anterior
- Softphones, uno SIP y otro IAX2, instalados en los PCs (X-Lite, Zoiper, 3CX, u otro)
- 2 teléfonos IP SIP compatibles con Asterisk (Cisco Linksys, Digium, Grandstrem, u otros) por grupo.
- 1 router WiFi con un Switch de 4 puertos LAN más 1 WAN (o Switch de 8 o más puertos)
- 4 cables de red Ethernet TIA/ANSI 568.B (aa o bb)

Red de Trabajo
- Topologia: PC1, PC2, 2 telefonos IP conectados al Switch y el Switch conectado a Internet
- Desde el PC 2 ingrese al router WiFi y confirme que esté activado el servidor DHCP sobre las interfaces Ethernet donde están los PCs y que la conexión a Internet este disponible y habilitada en la interfaz Ethernet que conecte a la red de DUOC de su laboratorio.
- En el router WiFi defina un SSID:Grupo-x, donde x es su grupo dentro del laboratorio.
- Si utiliza un Router Mikrotik chequee que el DHCP este activado en la red Interna y no genere IPs para elementos de la red DUOC.

**Realizando Carga Masiva de Extensiones (Batch de Extensiones)**

Este metodo sirve para cargar muchas extensiones a la vez, y no estar una por una

Para crear un archivo de respaldo con todas las extensiones
- Busque la pestaña “Batchs Configurations” y ingrese a “Batch of Extensions”. Baje el archivo CSV con el botón “Dowload the current extensions in CSV format”
- Abran el archivo y separen los datos que están en la columna A, para ello, selecciones la columna A y en Excel vaya a la pestaña “Datos” y dentro de ella a la opción “Texto en columnas”, ingrese allí y siga los pasos para separar el texto que está en columnas.
- Fíjese que en el archivo que descargó aparecen las extensiones que ya tenía creadas.

> [!TIP] Considera lo siguiente
> - La carga exige que la password (secret) sea de al menos de 6 caracteres alfanuméricos con: letras mayúsculas y minúsculas, sino no carga.
> - Cuando termine de crear los datos debe volver a  guardar el archivo como CSV con datos separados por comas. 
> - Revise el archivo abriéndolo con WordPad de Windows, debe fijarse que Windows haya respetado la grabación de los datos separados por “,” y no por “;”. Si ese fuera el caso, seleccione todos los datos (Ctrl+E) y reemplace “;” por “,”, vuelva a guardar el archivo con WorPad, sin cambiar la extensión. 

Cree unas 20 extensiones adicionales, guíese por los datos presentes de los 
otros anexos

Luego, Cargue las extensiones en Issabel por medio de la carga del archivo .CSV que Uds. crearon.

Para ello, vuelva a ingresar en “Batchs Configurations” y en “Batch of Extensions, al lado de “File to Load” presiones el botón para buscar el archivo CSV y presione el botón “Upload CSV file”.

Fíjese en el mensaje luego de finalizado el proceso, le confirmará si todo salió bien o le indicará que cosa se debe corregir.

Vaya a PBX Configuration y revise si en Extensions aparecen las nuevas extensiones añadidas con el archivo CSV.

**Evidencia 1**: Tomen una foto de Issabel con los 20 anexos creados (los 20 creados con excel)

**Levantando Teléfonos IP**

El teléfono IP Cisco SPA504G es un terminal SIP que tiene 4 Líneas y soporta características tales como VoiceView Express y aplicaciones Cisco XML cuando se utiliza con las Comunicaciones Unificadas de Cisco Serie 500 en modo de SPCP. En nuestro caso, lo usaremos para levantar extensiones SIP creadas con Issabel sobre Asterisk.

Los pasos para levantar este teléfono son los siguientes:
1. Conecte el teléfono IP a un puerto LAN del Switch del Router WiFi, y a la fuente de energía. Primero debe determinar cuál es la dirección IP de su dispositivo. Para hacerlo, presiones el “botón” del papel seguido por el número 9. Esto lo llevará a la configuración de la red. La opción 2 de la pantalla le mostrará la dirección IP del teléfono.
2. Use una computadora en su red e ingrese la dirección que obtuvo en el paso anterior: `http://<IP ADDRESS>/` (donde `<IP ADDRESS>` se reemplaza con la dirección que obtuvo en el PASO 1).
3. Haga clic en el botón “Admin Login” cerca de la parte derecha superior de la pantalla, luego haga clic en la pestaña “Ext 1”.
4. Sólo necesitará modificar algunos parámetros establecidos de fábrica. Estos son:
	- SIP Port: 5060
	- Proxy: `IP_ISSABEL`
	- Register Expires: 3600
	- User ID: `ANEXO`
	- Password: `PASSWORD`
	- Preferred Codec: `G711ulaw`
	- Presione la tecla Sumit All Change y espere a que se carguen los cambios.
5. Si necesita la segunda extensión, haga clic en Ext2 y repita el Paso 4. Por favor asegúrese de incrementar el puerto SIP a uno. Por ejemplo, Ext1 SIP port: 5060; Ext2 SIP port: 5061.
6. Comience a hacer llamadas entre diferentes extensiones.

**Evidencia 2**: Tomen fotos a los 2 telefonos levantados y haciendo llamadas

**Como habilitar el soporte de videollamada en Elastix**

> [!TIP] Materiales
> - Debe instalar en 2 PCs softphone que tengan opción de video incorporado en sus formatos free. Por ejemplo, Zoiper, 3CX (versión 6) u otro.
> - Necesita que los PCs tengan cámara o deberá instalar una webcam en ellos.
> - También pueden incorporar APPs de softphones con videollamadas en smartphones.

Para habilitar el soporte de videollamada en Elastix, seguir los siguientes pasos:
1. Desde la Elastix o Issabel, entre en: `PBX` > `Tools` > `Asterisk File Editor` y Busque el archivo: `sip_general_custom.conf`
2. Agregar las siguientes lineas (No borres ninguna variable que esta dentro del archivo)
	- `videosupport=yes` (Habilita el soporte de video)
	- `maxcallbitrate=384` (Limita el ancho de banda)
	- `allow=h263` (Permite el codec H.263)
	- `allow=h264` (Permite el codec H.264)
3. Una vez que agreguen las líneas, hay dar click a “Save” y “Reload Elastix/Issabel” para que se apliquen los cambios.
4. Ingrese a los Softphone con opción de video y revise que esté activada la cámara del PC.

**Evidencia 3**: Tomen un pequeño video con 2 softphones realizando video llamadas

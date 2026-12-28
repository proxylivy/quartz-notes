# Info

Descripcion: Implemente medios enriquecidos en Asterisk /Issabel. En línea con lo anterior, y en forma específica, en esta actividad deberán habilitar en Issabel FOP2 y levantar la solución WebRTC con Issabel.

Materiales
- 2 PCs por Grupo con función de virtualización activada y con VirtualBox (o VmWare) instalado.
- 2 softphones SIP, uno por cada PC.
- 2 teléfonos IP SIP compatibles con Asterisk (Cisco Linksys, Digium, Grandstrem, u otros) por grupo.
- 1 router WiFi (con un Switch de 4 puertos LAN más 1 WAN) o un Switch.
- 4 cables de red Ethernet TIA/ANSI 568.B (aa o bb).

**Instalación de FOP2 en Issabel**

**1. Paso Previo**

- Levante Issabel en uno de los 2 PCs, de forma semejante a las clases previas. Recuerde dejar el adaptador de Red en modo puente y captar la IP asignada por el DHCP del router. Debe asegurarse de que el router WiFi esta conectado a la red del laboratorio (puerto WAN) y que tiene Internet.

**2. Carga de FOP2 en Asterisk**

Lectura Recomendada
- [FOP2](https://fop2.com/download.php)

En la ventana de consola de su servidor Issabel cargue el siguiente comando (asegúrese de tener Internet en la red): 

Ve a la siguiente ruta utilizando el comando: `cd /usr/src`

Instala FOP2
```
wget -O – http://download.fop2.com/install_fop2.sh | bash
```

Verifiquen que la carga se haya realizado correctamente (vea la versión y el estado de la conexión al manager), usen para ello el siguiente comando: 
```
/usr/local/fop2/fop2 _ server --test
```

**3. Habilita Addons para aplicaciones Flash en Issabel**

Ingrese a la interfaz GUI de Issabel y en Addons, busque Flash Operator Panel (segunda página) e instálenlo:

**4. Panel FOP2 Administración y Extensiones**

Reinicie Issabel (desde consola o apague e inicie máquina virtual). Confirme que en los menús de Issabel ahora aparece en PBX el menú FOP2: submenú FOP2 y FOP2 Manager. 

Para ingresar en la interfaz de una extensión, ingrese el número de una extensión y la password por default es el mismo número de extensión. En FOP2 Manager, en Usuarios, elija una extensión y en permisos, dentro de la casilla, habilite all (todos). 

*Evidencia 1*: Tomen 2 fotos (imágenes), una ingresando a FOP2 (extensión) y FOD2 Manager

**Habilitamos el soporte HTTPS y archivos de certificados en Asterisk**

**1. Habilite acceso el acceso a las opciones Unembeded Issabel PBX y SIP anónimas.**

Ingrese al menú Seguridad de Issabel y en Configuraciones Avanzadas active las funciones señaladas:
- Habilitar acesso directo (No embebido) a IssabelPBX: ON
- Activar llamadas SIP anonimas: ON

**2. Active servicios HTTPs**

Una vez hecho lo anterior, se podrá ingresar a las siguientes opciones: “PBX > PBX  Configurations> Unembeded Issabel PBX (en español Issabel sin embeber) y en settings>advance settting”:
- Enable HTTPS support for the mini-HTTP Server: True
- Enable Static Content: True
- Enable the mini-HTTP Server: True
- HTTP Bind Address: 0.0.0.0

**3. Active servicios WebRTC sobre Issabel**

En el Panel FOP2 Manager instalamos el plugins para WebRTC Browser Phone (casi al final de la lista)

**4. Ingresa y utiliza la interfaz WebRTC de Issabel**

Crea una extensión SIP WebRTC desde PXB > PBX Configurations > Extensions. Por ejemplo, la 4200.  

Entre al FOP2 Manager y cargue la configuración (en botón superior Acciones, recargar Panel y Recargar Asterisk)

Abra una pestaña en Google Chrome e ingrese a la URL: `<IP del server>`/fop2

Ingrese el número de la nueva extensión WebRTC SIP que crearon y chequee que le aparece un panel con las extensiones disponibles y un softphone para hacer llamadas.

Levante otra extensión en un softphone (X-Lite, Zoiper u otro) y realice llamadas con la extensión WebRTC

*Evidencia 2*: Capture imágenes que den cuenta de que tiene arriba la extensión WebRTC en la interfaz web de FOP2 y otras haciendo llamadas con otras extensiones
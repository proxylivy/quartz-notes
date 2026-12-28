# Info

Descripcion: Realizar una serie de tareas en Windows y utilizar diversas herramientas de trabajo en el Sistema Operativo, orientadas al reforzamiento del nivel de seguridad y la optimización de recursos.

# Actividad

**Identificar procesos en ejecución**

1. Descargue [Windows Learn - SysinternalsSuite](https://learn.microsoft.com/en-us/sysinternals/downloads/sysinternals-suite)
2. Una vez finalizada la descarga, hagan clic derecho sobre el archivo zip y elijan Extraer todo para extraer los archivos a la carpeta. Elijan el nombre y el destino predeterminados en la carpeta Descargas y hagan clic en Extraer.
3. Diríjanse a la carpeta SysinternalsSuite con todos los archivos extraídos.
4. Abran `Tcpview.exe`. Acepten el Acuerdo de licencia de Process Wxplorer cuando el sistemase lo solicite. Hagan clic en Yes para permitir que esta aplicación realice cambios en sus dispositivos.
5. TCPView incluye en una lista los procesos que se encuentran en este momento en su PC Windows. En este instante, solo se están ejecutando procesos de Windows.
6. Hagan doble clic en lsass.exe. ¿Qué es lsass.exe? ¿En qué carpeta está ubicado?
7. Cierren la venta de propiedades correspondiente a lsass.exe cuando hayan terminado.
8. Miren las propiedades correspondientes a los otros procesos en ejecución.
9. Abra un navegador web, como Microsoft Edge. ¿Qué observaron en la ventana de TCPView?
10. Cierre el navegador web. ¿Qué observaron en la ventana de TCPView?
11. Vuelvan a abrir el navegador web. Estudien algunos de los procesos de la lista de TCPView. Registre sus conclusiones.

**Explorar procesos, subprocesos, controles y el registro de Windows**

1. Diríjanse nuevamente a la carpeta SysinternalsSuite con todos los archivos extraídos.
2. Abran procexp.exe. Acepten el Acuerdo de licencia de Process Explorer cuando el sistema se lo solicite.
3. El Explorador de procesos muestra una lista de los procesos activos actualmente.
4. Para ubicar el proceso del navegador web, arrastre el icono para Buscar proceso de Windows a la ventana abierta del navegador web. En este ejemplo se utiliza Microsoft Edge.
5. El proceso de Microsoft Edge se puede finalizar desde el Explorador de procesos. Hagan clic derecho sobre el proceso seleccionado y elijan Kill Process. ¿Qué sucedió con la ventana del navegador web cuando se finalizó el proceso?
6. Abran un símbolo del sistema (Inicio buscar Símbolo del sistema y seleccionar Símbolo del sistema)
7. Arrastren el icono para Buscar proceso de Windows a la ventana del Símbolo del sistema
8. Localicen el proceso del Símbolo del sistema resaltado en el Explorador de procesos.
9. El proceso correspondiente al Símbolo del sistema es cmd.exe. Su proceso principal es explorer.exe.
10. cmd.exe tiene un proceso secundario: conhost.exe.
11. Diríjanse a la ventana del Símbolo del sistema. Inicien un ping en el cursor y observen los cambios que se producen en el proceso cmd.exe. ¿Qué sucedió durante el proceso de ping?
12. Mientras observan la lista de procesos activos, descubren que el proceso secundario `conhost.exe` puede ser sospechoso. Para buscar contenidos maliciosos, hagan clic derecho sobre conhost.exe y seleccionen Check VirusTotal. Cuando el sistema se los solicite, hagan clic en Yes para aceptar los Términos de servicio de VirusTotal. Luego hagan clic en OK para ver el siguiente mensaje.
13. Expandan la ventana del Explorador de procesos o desplácense hacia la derecha hasta ver la columna de VirusTotal. Hagan clic en el enlace de la columna VirusTotal. Se abre el navegador web predeterminado con los resultados relacionados con el contenido maliciosos de conhost.exe.
14. Hagan clic derecho sobre el proceso cmd.exe y elijan Kill Process. ¿Qué sucedió con el proceso secundario conhost.exe?

**Explorar el Registro de Windows**

1. Para acceder al Registro de Windows, hagan clic en Inicio, busquen regedit seleccionen el Editor del registro. Hagan clic en Sí cuando el sistema les solicite que permitan que esta aplicación efectúe cambios.
2. En un paso anterior había aceptado el acuerdo EULA correspondiente al Explorador de procesos. Diríjanse a la clave del registro EulaAccepted correspondiente al Explorador de procesos.
3. Para seleccionar el Explorador de procesos, haga clic en: HKEY_CURRENT_USER > Software > Sysinternals > Process Explorer. Desplácese hacia abajo para ubicar la clave EulaAccepted. En este momento, el valor correspondiente a la clave de registro EulaAccepted es 0x00000001(1).
4. Hagan doble clic en la clave del registro `EulaAccepted`. En este momento, el dato del valor está definido en 1. El valor de 1 indica que el acuerdo EULA ha sido aceptado por el usuario.
5. Cambien el 1 por un 0 en el dato del Valor. El valor de 0 indica que no se aceptó el EULA. Hagan clic en OK para continuar. ¿Cuál es el valor correspondiente a esta clave del registro en la columna Data?
6. Abran el Explorador de procesos. Diríjanse a la carpeta en la que hayan descargado SysInternals. Abran la carpeta SysInternalsSuite y, luego, abran procexp.exe. ¿Qué vieron cuando abrieron el Explorador de procesos?

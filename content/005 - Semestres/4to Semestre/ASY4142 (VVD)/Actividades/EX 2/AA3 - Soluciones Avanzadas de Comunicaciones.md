# Info

Descripcion: Implementar soluciones indispensables, requeridas en las comunicaciones empresariales como son: IVR, Grupos de distribución de llamadas. Y En una segunda etapa, se busca que implementen y reconozcan el uso de soluciones como salas de chat y video llamadas.

# Actividad

Materiales
- Imagen exportada de Issabel de la clase pasada por grupo de trabajo.
- 1 PC con función de virtualización activada y con VirtualBox (o VmWare) instalado.
- 1 PC con tarjeta de red y Windows y Google Chrome instalados
- 2 teléfonos IP SIP compatibles con Asterisk (Cisco Linksys, Digium, Grandstrem, u otros) por grupo.
- 1 router WiFi con un Switch de 4 puertos LAN más 1 WAN
- 4 cables de red Ethernet TIA/ANSI 568.B (aa o bb)

**GRUPOS ACD**

- Un ACD (“Automatic Call Distributor”) es un sistema Distribuidor Automático de llamadas, por medio del cual se distribuyen las llamadas entrantes (“inbound”) a diferentes extensiones o agentes.
- Los ACD son utilizados en centros de atención a clientes en empresas y organizaciones, sus usos son para atender solicitudes de ventas, atención clientes, soporte técnico, etc.
- Por lo general un ACD está vinculado a un único número telefónico que es publicado o informado por la empresa u organización a sus clientes o asociados.
- Cuando una llamada entra al ACD lo que realmente sucede es que la llamada entra a una cola de espera (“queue”), solo si hay un agente libre esta llamada será atendida, delo contrario se queda en cola hasta que se libere un agente. En teoría, quien llame nunca escuchará tono de ocupado porque entrará a una cola de espera.
- No se debe confundir ACD con Call Center, el ACD es un sistema para el manejo de llamadas entrantes que puede llegar a formar parte de uno de varios recursos de un Call Center.

**Procedimiento esperado**

1. Crear Extensiones que atenderán las llamadas que ingresen al ACD 
2. Crear una Cola (Queue) de llamadas del ACD. Aquí se deben definir entre otras cosas: 
3. Crear Ruta de Entrada hacia el ACD. 

**Caso a desarrollar**

Crear un grupo ACD para distribuir hasta 5 llamadas: 3 atendidas y 2 en espera. Para lo cual necesita crear al menos 4 extensiones, 3 para los agentes del ACD y 1 para llamar.

**1. Crear Extensiones asignadas al ACD**

Crear Extensiones SIP o IAX2 y dentro de las opciones de configuración en “Recording Options” (donde se presentan 3 opciones): “On Demand” (en Demanda), en la cual al digitar \*1 se inicia la grabación, o bien, “Always” (Siempre se graba) o “Never” (Nunca se graba). Estas opciones están disponibles tanto para llamadas entrantes y salientes, en el ACD sólo vamos a recibir llamadas, entonces basta activar sólo “inconming”(entrante).

**2. Crear una Cola (“Queue”) de llamadas del ACD**

La cola (“Queue”) se utiliza para retener y encolar todas las llamadas que ingresen al ACD. El procedimiento es el siguiente:
1. Seleccionamos la opción Colas (“Queues”) en las opciones de la pestaña PBX.
2. Asignamos un Número a la cola (por ejemplo, 500). Este número se comporta como una extensión, pero, este número puede ser usado para logear (log-in) y deslogear (log-out) cuando se asignan agentes en forma dinámica (“Dynamic members”). En este último caso, una extensión se logea llamando al número de la cola más \* (ejemplo, discar 500\*) y se deslogean con el número de la cola más \*\* (por ejemplo, 500\*\*).
3. Asignamos un Nombre a la cola, cualquiera que identifique a la cola.
4. En el campo Agentes fijos, agregamos los números de extensiones que vamos asignar a la cola (formato: XXXX,0).
5. Podemos seleccionar directamente las extensiones en la opción Captura rápida de extensión, indicada en el número 5.
6. Los parámetros más importantes a configurar (sino se asumen por defecto):
	- Hacer sonar en lugar de música en espera: Se escucha tono de marcado mientras se espera ser atendido (ringear). O bien, desmarcar esta opción y colocar e “Clase de música en espera” la opción default.
	- Tiempo máximo de espera: Cuanto tiempo se espera antes de colgar la llamada.
	- Llamantes máximos: Número máximo de llamadas entrantes a la cola
	- Estrategia de Ringado (Ring Estrategy): Estrategia para distribuir las llamadas entre los tele-operadores
	- Tiempo de espera de agente: Tiempo de espera a un agente a contestar la llamada antes de pasarla a otro.
	- Reintentar: Tiempo de espera para reintentar pasar la llamada a un agente.
	- Grabación de llamadas: Formato del archivo de la grabación de llamada de la cola.
	- Nivel de servicio (Service Level): Tiempo en que se espera contestar la llamada (Calidad de la atención)
	- Destino en caso de fallo: Que se hará con la llamada si nadie contesta. Seleccionan “Terminal Call” y “Hangup” la llamada será colgada.

**3. Crear Ruta de Entrada hacia el ACD**

Se debe crear una ruta de entrada para que todas las llamadas entrantes pasen directamente al ACD.

1. Seleccionamos Rutas Entrantes
2. Asignamos un Nombre a la ruta 
3. Si queremos que todas las llamadas que ingresen a Elastix pasen al ACD se dejan estos campos en blanco en "Rutas Entrantes".
	- Description
	- DID Number
	- Caller ID Number
4. En destino de la llamada vamos a definir la cola que hemos creado. Seleccionamos la cola (Queues) creada.
5. Finalmente, presionar en Submit para guardar los cambios.

**4. Prueba del ACD**

Para probar podemos marcar directamente desde cualquier extensión a la extensión 500, que corresponde al número asignado a la cola, deberán sonar cualquiera de las extensiones que se configuraron para la cola. Otra manera es realizando una llamada desde un teléfono externo, marcando el número telefónico de las troncales que recibe Elastix.

Cuando la cantidad de llamadas sobrepasa la demanda de lo que se puede cubrir, los tiempos de espera pueden ser mayores a los estimados, eso provoca abandonos, una buena costumbre es que en las horas pick se incrementen la cantidad de teleoperadores o al exceder el tiempo de espera, mandar al llamante a un buzón de voz para que se deje un mensaje.

Repita lo anterior, pero haga los siguientes cambios:
- Cambie las extensiones desde Agentes Fijos a Agentes Dinámicos. Pruebe logeando y deslogeando anexos.
- Cree un anuncio (announcement) y selecciónelo para que se reproduzca cuando una llamada entre al grupo.
- Para logear los agentes a la Cola debe hacerlo con: (n°cola)\*, por ejemplo: 500\*
- Para deslogear: (n°cola)\*\*, por ejemplo: 500\*\*

*Evidencia 1*: Con su celular tome un pequeño video de 1 minuto donde se aprecie el grupo que creó funcionando

**Creación de un IVR**

Descripcion: Un IVR (“Interactive Voice Response”) es un sistema que actúa como una grabación que responde una llamada entrante y que guía a la persona que llama en la elección de varias opciones hacia donde puede ser derivada su llamada. Todas estas opciones son elegidas presionando alguna tecla del teclado telefónico.

**Procedimiento de Configuración de un IVR en Elastix**

**1. Creación de grabaciones (anuncios) que usaremos en el IVR**

Usando la opción de grabaciones del sistema (“System Recording”) cree los anuncios (Annoucements) que se reproducirán durante la ejecución de su IVR. 

1. En Step1 introduzca el número de la extensión asociada con el teléfono que usará para realizar las grabaciones, y luego presione GO.
2. Llame desde esta extensión al \*77 y después de escuchar un “bip” comience a grabar. Para terminar, presione #. Para volver a escuchar llame a \*99.
3. Finalmente, en el Step 2 de un nombre a la grabación y presiones el botón SAVE.

Repita los pasos 1, 2, 3, para cada archivo que necesite grabar.

Grabación Principal: cree una pauta de lo que debería decir su IVR considerando
1. Bienvenida y presentación de la empresa
2. Al menos unas 3 opciones de derivación de la llamada asociadas con la presión de números (por ejemplo, 1 al 3)
3. Una opción de salida o alternativa no cubierta por las anteriores opciones (por ejemplo, presione 4 para dejarnos un mensaje).
4. Llame a esta grabación ivr_audio1.
5. Grabación Opción no válida: cree una grabación para en el caso de que la persona presiones una opción incorrecta que no está en el menú (por ejemplo, que presione 7) y llámela ivr_error.
6. Grabación time-out: finalmente, cree una grabación en el caso de que la persona se le acabe el tiempo y no haya elegido ninguna opción, llámela ivr_tiempo1.
7. Con lo cual, deberán aparecer registrados estos 3 anuncios

**2. Cree una Recepcionista Digital (IVR)**

Ingrese al menú IVR y comience a crear su recepcionista digital
- Aquí asigne el nombre: IVR1 ASV4501 base1
- En Annoucement (Anuncio) elija el mensaje principal: ivr_audio1
- Timeout: 10, que significa que le está dando 10 segundos a la persona para que elija una opción. 
- En Timeout Message elija ivr_tiempo1
- En Invalid Message elija ivr_error
- En Repeat Loops se indica el número de veces que se repetirá la grabación principal, déjelo en 3.

**3. Crear una Extensión Asociada al IVR**

Levantamos una extensión que no esté usada por algún teléfono y que asignemos al IVR, por ejemplo, creemos la extensión 2500: Luego de grabar la extensión, selecciónela para editar y en la parte superior elija la opción para agregar un Follow Me. Vaya al final y elija en “Destination If no Answer” la opción IVR y busque el IVR que creo en la lista, salve y cargue la actulaización de la configuración.

**4. Pruebas de IVR**

Llame desde cualquiera extensión al anexo de 2500 y revise si las grabaciones y opciones numéricas, como los tiempos asignados, se cumplen.

*Evidencia 2*: Tomen con un celular un pequeño video con el IVR funcionando, pruebe las 3 grabaciones

**Como habilitar el soporte de videollamada en Elastix**

Materiales
- Debe instalar en 2 PCs softphone que tengan opción de video incorporado en sus formatos free. Por ejemplo, Zoiper, 3CX (versión 6) u otro.
- Necesita que los PCs tengan cámara o deberá instalar una webcam en ellos.
- También pueden incorporar APPs de softphones con videollamadas en smartphones.

Para habilitar el soporte de videollamada en Elastix, seguir los siguientes pasos:
1. Desde la Elastix o Issabel, entre en: `PBX` > `Tools` > `Asterisk File Editor`, Busque el archivo: `sip_general_custom.conf`
2. Agregar las siguientes lineas (No borres ninguna variable que este en el archivo)
	- `videosupport=yes`
	- `maxcallbitrate=384`
	- `allow=h263`
	- `allow=h264`
3. Una vez que agreguen las líneas, hay dar click a “Save” y “Reload Elastix/Issabel” para que se apliquen los cambios.
4. Ingrese a los Softphone con opción de video y revise que esté activada la cámara del PC.

*Evidencia 3*: Tomen pequeño video con 2 softphones realizando video llamadas.
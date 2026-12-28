# Info

Este examen es mucho mas largo y dificil de lo que me podria imaginar en un primer momento

Topologia
![](https://slink.proxylivy.work/image/19cbe168-baff-4bc4-a74d-481fa512a131.png)

**Contexto**

La Empresa de desarrollo Web ALFA SPA está ubicada en la calle Providencia 1203 de la ciudad de Santiago. Esta empresa se dedica al negocio de prestación de servicios informáticos para lo cual cuenta con 4 departamentos:
- Departamento de Gerencia
- Departamento de Contabilidad
- Departamento de Marketing
- Departamento de Desarrollo Web

Al mismo tiempo, la empresa al mismo tiempo cuenta con una sucursal en la calle Pedro de Valdivia 500 de la ciudad de Santiago. En esta sucursal cuenta con 2 departamentos:
- Departamento de Desarrollo móvil
- Departamento de Desarrollo Cloub

**Requerimientos**

**Análisis de tráfico telefónico**

Para la realización de los cálculos, ocupe solo 2 decimales en todas las operaciones matemáticas.

El comportamiento del uso del servicio telefónico en el horario más utilizado del día es de 1230 llamadas, las cuales se distribuyen de la siguiente forma:
- 530 llamadas tienen una duración de 145 segundos.
- 290 llamadas tienen una duración de 420 segundos.
- 10 llamadas tienen una duración de 630 segundos.
- 400 llamadas tienen una duración de 180 segundos.

Con estos datos, debe realizar:
- Cálculo de AHT (Average Hold Time).
- Cálculo de BHT (BusyHour Traffic).
- Conversión del tráfico en Erlang a CCS.

*Evidencia*
- Debe presentar cada cálculo y describir el desarrollo de este.
- Debe evidenciar el procedimiento mediante capturas de pantalla.

**Instalación de PBX-IP gráfica Issabel y configuración básica**

Cree una máquina virtual llamada EXAMEN-PBX-HQ, utilizando un hypervisor disponible (VMware oVirtualBox), con las siguientes configuraciones:
- 2 vCPU.
- Memoria RAM 4GB (condicionante)
- Disco duro 40GB
- Adaptador de red: solo anfitrión.
- Hostname= PBX-HQ

Realice las siguientes configuraciones básicas:
- Dejar la PBX en idioma español.
- Activar los Códec h263 y h264 para que se puedan realizar videollamadas.

> [!TIP] Ahorra tiempo
> Para la segunda máquina virtual llamada EXAMEN-PBX-BR, realice una clonación de la primera máquina virtual creada.

**Creación de extensiones en la PBX-IP llamada EXAMEN-PBX-HQ**

Los números de telefonía son 15 líneas. Las extensiones deben ser cargadas mediante configuración por lotes (archivo CSV). La contraseña de las extensiones es asy-2023.


| Area           | Departamento | Anexo |
| -------------- | ------------ | ----- |
| Gerencia       | Gerencia 1   | 6001  |
|                | Gerencia 2   | 6002  |
|                | Gerencia 3   | 6003  |
|                | Gerencia 4   | 6004  |
|                | Gerencia 5   | 6005  |
| Contabilidad   | Conta 1      | 6006  |
|                | Conta 2      | 6007  |
|                | Conta 3      | 6008  |
|                | Conta 4      | 6009  |
|                | Conta 5      | 6010  |
| Marketing      | Mark 1       | 6011  |
|                | Mark 2       | 6012  |
| Desarrollo Web | RRHH 1       | 6013  |
|                | RRHH 2       | 6014  |
|                | RRHH 3       | 6015  |

**Creación de extensiones en la PBX-IP llamada EXAMEN-PBX-BR**

Los números de telefonía son 10 líneas. Las extensiones deben ser cargadas mediante configuración por lotes (archivo CSV). La contraseña de las extensiones es "**asy-4142**".


| Area             | Nombre  | Anexo |
| ---------------- | ------- | ----- |
| Desarrollo Movil | Móvil 1 | 7001  |
|                  | Móvil 2 | 7002  |
|                  | Móvil 3 | 7003  |
|                  | Móvil 4 | 7004  |
|                  | Móvil 5 | 7005  |
| Desarrollo Cloud | Cloud 1 | 7006  |
|                  | Cloud 2 | 7007  |
|                  | Cloud 3 | 7008  |
|                  | Cloud 4 | 7009  |
|                  | Cloud 4 | 7010  |

**Configuración de una solución de telefonía IP, considerando los requerimientos del usuario**

1. Configure las extensiones según la numeración y realice la configuración de anexos utilizando Microsip, 3cx, Linphone, Ekiga o símil (2 extensiones por cada PBX-IP).
2. Habilite al menos un par de softphone para realizar video llamadas.
3. Habilite el buzón de voz de las extensiones y con una contraseña ASY4142.

**Opciones avanzadas de telefonía IP**

1. Configura la PBX-HQ, para que al llamar al número 5000 desde la extensión 6001, llame a la extensión 6002. Si esta no contesta a los 4 segundos, llame al número 6003. Si esta no contesta a los 4 segundos, llame al número 6004. Si esta no contesta a los 4 segundos, llame al número 6005.
2. Configura la PBX-HQ con un IVR con numeración 4000, para el departamento de Gerencia, con las siguientes opciones:
	- Opción 1 va a la extensión 6001
	- Opción 2 va a la extensión 6002
	- Opción 3 va a la extensión 6003
	- Opción 4 va a la extensión 6004
	- Opción 5 va a la extensión 6005

*Debe crear una grabación con el siguiente Script llamado “Bienvenida para el IVR”. El cual debe decir lo siguiente:*

```
"Bienvenido a la Empresa de desarrollo Web ALFA. Para comunicarse con:
- Gerente, marque 1
- Subgerente, marque 2
- Supervisor, marque 3
- Secretaría, marque 4
- Portería, marque 5”
```

Configura la PBX-HQ para crear una condición horaria que permita derivar las llamadas entrantes de la empresa en el horario de atención de lunes a viernes desde las 09:00 hasta las 17:00 horas hacia el IVR. Si la llamada se genera fuera del horario establecido, deberemos indicar mediante anuncio de voz los horarios disponibles de atención.

*Debe crear una grabación con el siguiente Script llamado “Horario de Atención”. El cual debe decir lo siguiente:*

```
“Bienvenido a la empresa de desarrollo Web ALFA. Nuestro horario de atención es desde 9:00 horas hasta las 17:00 HORAS. Si desea comunicarse con nuestra empresa, por favor comuníquese en nuestros horarios de atención y lo atenderemos con todos nuestros servicios”
```

**Configuración de troncal SIP**

Configurar un Troncal SIP entre PBX-HQ y PBX-BR, según direccionamiento IP con una contraseña secreta, la cual debe ser ASY.2023

Configurar rutas salientes según la siguiente figura:

| PBX | Trunk Name | Match Patter |
| --- | ---------- | ------------ |
| HQ  | PBX-HQ     | 7            |
| BR  | PBX-BR     | 8            |

Realizar las pruebas de llamadas con los códigos de área entre ambas PBX-IP. Capture pantallazos con evidencia de la actividad realizada.

**WebRTC**

Utilizar la aplicación WebRTC para la configuración de servicios de medios enriquecidos. Para esto, realice lo siguiente en la interfaz FOP2 en la PBX-BR:
1. Activar el uso de terminales telefónicos (Softphones) en navegadores de Internet.
2. Habilitar llamadas entre terminales Web browser.
3. Instalar WebRTC Browser Phone.
4. Crear las extensiones 7030 y 7031, actíveles todos los permisos (all).
5. Realizar llamadas entre los teléfonos WebRTC y Softphone de ambas PBX-IP.
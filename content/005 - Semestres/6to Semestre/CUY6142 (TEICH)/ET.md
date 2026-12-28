# Info

**Topologia**

Parte 1
![1000](https://slink.proxylivy.work/image/eb631fa2-c457-4d1f-86cc-2237c6e0e83a.jpg)

Parte 2
![1000](https://slink.proxylivy.work/image/c6727f81-75ca-446d-9833-c4d1ff191d51.jpg)

## Contexto

En la empresa Constructora Palmatoria necesitan que su solución Cisco basado en CUCM de telefonía IP, logre la integración de Cisco Unified Presence con Cisco Unified Communications Manager y habilitar los usuarios finales para presencia. Además, se debe agregar la característica de integración con buzón de voz.

Al consultar a expertos en el tema, se recomendó agregar a la solución un servidor Cisco Unity Connection (CUC) y configurar la integración con el Cisco Unified Communications Manager (CUCM) a través de los protocolos SCCP y SIP.

Para complementar las soluciones de comunicaciones y presencia, deberá implementar Jitsi meet y Webex como herramientas de colaboración, además en esta última herramienta deberá insertar un bot.

Finalmente deberá incrustar un widget de video en el sitio web corporativo de la empresa.

## Requerimientos

**Parte 1**

Revisa "Topologia - Parte 1"
- Agregue dos usuarios localmente en su servidor CUCM además de los roles para poder ser asociados con el cliente Jabber y poder utilizar la característica de presencia.
- Configure CUCM para registrar los clientes Jabber asociados a los clientes agregados anteriormente. Para eso cree en el CUCM dos nuevos teléfonos con el Phone Type correspondiente y con el número x456 asociada a line 1, para el segundo teléfono debe asociarle el número x457 y configúrelo para un cliente Cisco Jabber en Android.
- Prepara Cisco Unified Management para el soporte de Jabber, para servicios y perfiles. Luego configure un troncal SIP entre CUCM y el CUP.
- Habilite los servicios del servidor CUP, habilite un Gateway SIP con CUCM.
- Registre dos clientes Jabber con los datos de usuarios creados, realice una comunicación por mensajería instantánea.

**Parte 2**

Revisa "Topologia - Parte 2"

- Ustedes como consultores en este tema deberán implementar la integración entre los servidores mencionados anteriormente, mediante SCCP y SIP.
- Deberán configurar dos teléfonos (softphone o hardware) conectados a la casa matriz de la empresa, con los números x001 y x002, además para estos números debe usar la opción de reenvío si no responde o si está ocupado y no olvide habilitar los servicios necesarios en el CUCM según corresponda.
- Luego deben preparar en el server Cisco Unified Communications Manager la integración con Cisco Unity Connection a través del protocolo SCCP. 
- Debe usar el número hunt pilot x500, el número para voice-mail x501. El MWI "on" el número x511 y MWI "off" número de la guía es x512.
- A continuación, recuerde configurar el servidor Cisco Unity Connection para la integración con Cisco Unified Communications Manager y finalmente realice la integración entre los servidores via SIP.
- Para complementar la solución de comunicaciones implementará una reunión virtual, usando la plataforma de servicios de reunión Jitsi Meet. Deben crear una conferencia virtual usando la plataforma de servicios de reunión Jitsi Meet habilitando las opciones de seguridad, tanto protección por contraseña como cifrado entre los extremos, debe compartir pantalla e interactuar con otro usuario.
- Una vez que en la empresa utilizan las herramientas implementadas, le solicitan integrar un widget al sitio web corporativo y un bot a la herramienta de colaboración. Para esto último, le solicitan conocer la herramienta de colaboración Webex y hacer un piloto integrando un bot a esta plataforma.
- Para crear el bot debe usar Webex Developer, debe realizar consultas de mensajes al bot, envíar y recibir mensajes desde y hacia el bot.
- Primero cree el bot, luego lo agrega a Webex, pruebe enviar mensajes al bot y desde el bot. Use Postman para enviar mensajes al bot y también envíe consultas desde un IDE de Python.
- Para incrustar un widget de espacio en la página web corporativa, utilice un proyecto básico de HTML / CSS para la empresa Constructora Palmatoria. (puede clonar o descargar cualquier sitio que le sirva para este propósito desde Github).
- Debe probar una videollamada de widget 1 a 1, para lo cual debe utilizar dos cuentas de usuario de Webex Teams.

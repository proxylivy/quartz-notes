# Info

Objetivo: Resolver problemas de comunicaciones unificadas asociadas a la mensajería instantánea, usando los servidores CUCM y CUP.

Actividades
1. Habilite tanto en el servidor Call Manager como en el servidor de presencia CUP, las configuraciones necesarias para la integración de los servicios, incluyendo la habilitación de servicios, generación de troncales y todo lo necesario para el correcto funcionamiento de la integración.
2. Genere los tipos de servicio y perfil necesarios para que los usuarios puedan ocupar correctamente los sistemas; estos son servicio CTI, Directorio, Mensajería Instantánea entre otros y aplíquelo a un perfil que sea el defecto del sistema. Debe configurar un troncal entre el servidor CUCM y CUP, activar los servicios del CUP y agregar un gateway SIP entre ambos servidores.
3. Debe agregar un usuario en el servidor AD para la sincronización, agregarlo al grupo administrador, con nombre CCMadmC y la contraseña Cisco2024. En el servidor CUCM active el servicio necesario para sincronizar con el servidor AD, habilite la sincronización agregando lo necesario para sincronizar con LDAP Directory, ejecute la sincronización para recibir los usuarios desde LDAP y configure la autenticación de usuarios LDAP. La X debe ser remplazada por el número de su POD.
4. Realice los pasos necesarios para crear los usuarios, ya sean localmente y en Active Directory según corresponda en la tabla adjunta, las contraseñas de todos los usuarios deben ser Cisco2024, recuerde reemplazar la X por el número de POD donde trabaja. Recuerde agregar los permisos necesarios a cada usuario
5. Realizar resolución de problemas y comprobar todo desde mensajes de un equipo a otro, mediante el software de Cisco Jabber, debe usar por lo menos un usuario montado en BlueStacks.
6. Crear usuarios basados en la siguiente tabla


| ID (User) | Apellido        | Nombre         | Numero de Directorio | Tipo de Usuario | Jabber en: | OS      |
| --------- | --------------- | -------------- | -------------------- | --------------- | ---------- | ------- |
| napellido | Paterno Materno | Integrante POD | X210                 | Local           | Escritorio | Windows |
| napellido | Paterno Materno | Integrante POD | X211                 | LDAP            | Movil      | Android |
| napellido | Paterno Materno | Integrante POD | X212                 | Local           | Escritorio | Windows |
| napellido | Paterno Materno | Integrante POD | X213                 | LDAP            | Movil      | Android |
| napellido | Paterno Materno | Integrante POD | X214                 | Local           | Escritorio | Windows |
| napellido | Paterno Materno | Integrante POD | X215                 | LDAP            | Movil      | Android |


Las evidencias estan como anexo
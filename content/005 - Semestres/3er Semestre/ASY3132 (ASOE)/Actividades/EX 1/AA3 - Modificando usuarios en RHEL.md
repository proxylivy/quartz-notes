# Info

Descripcion: Comprender y gestionar las herramientas de administración de usuarios, comandos asociados a estas actividades y archivos que almacenan la información correspondiente a los usuarios, considerando los niveles de seguridad necesarios según los estándares internacionales.

Objetivos: 
- Utiliza herramientas esenciales para administrar archivos, directorios, entornos de comandos en línea y documentación.
- Crea atributos y privilegios para cuentas de usuarios y grupos según requerimientos de la organización. (adduser, passwd, chmod, chown, chgrp, chage, etc)
- Identifica la importancia de los distintos tipos y atributos de usuarios y grupos en la administración del S.O.
- Presenta diferentes opiniones alternativas de solución ante un mismo problema y evalúa sus posibles riesgos y ventajas.
- Comprende los riesgos del uso de cuentas privilegiadas en sistemas empresariales.

Instrucciones
- Deberá gestionar un sistema operativo RedHat 8 y administrar las cuentas de usuarios según los parámetros establecidos.
- debe incluir screenshots a modo de ejemplo y explicación junto con las definiciones que estime necesarias para generar un documento lo más práctico y entendible posible.

Contexto: La empresa shingeki lo ha contratado para realizar la implementación de sus servidores locales, los cuales gestionarán el acceso a todo el personal de las nuevas instalaciones ubicadas en Chile. Para esto, se le solicita gestionar una correcta administración de cuentas de usuario, las cuales serán clave en el desarrollo interno de las actividades comerciales de esta empresa. 

**Actividad**

1. Creacion de Usuarios simple

Cree los usuarios de la siguiente tabla vía línea de comandos (Genera una contraseña segura de 9 caracteres minimos)

| Usuario    | Contraseña        | Comentario          | Shell       |
| ---------- | ----------------- | ------------------- | ----------- |
| rhurtado   | Contraseña Segura | Rodrigo Hurtado     | `/bin/bash` |
| csanchez   | Contraseña Segura | Carolina Sanchez    | `/bin/sh`   |
| erodriguez | Contraseña Segura | Elizabeth Rodriguez | `/bin/bash` |
| jpalma     | Contraseña Segura | Juan Palma          | `/bin/sh`   |
| jluna      | Contraseña Segura | Jorge Luna          | `/bin/bash` |
| icubillos  | Contraseña Segura | Ignacio Cubillos    | `/bin/bash` |

2. Creacion de grupos simple

Basado en la siguiente tabla, cree los grupos y agregue cada uno de los usuarios al grupo correspondiente vía línea de comando.


| Grupo          | Usuario                    |
| -------------- | -------------------------- |
| Ayudantes      | rhurtado                   |
| Diseñadores    | csanchez, jluna, icubillos |
| Administracion | erodriguez, jpalma         |

3. Creacion Avanzada de Usuarios y Grupos

Se le ha pedido optimizar el proceso de creación de usuarios, por lo cual en una sola línea deberá crear los usuarios con todas las características solicitadas (Considerando las opciones Posibles). 


| Grupo     | Usuario     | Contraseña    | Comentario         | Shell       | Grupo Secundario |
| --------- | ----------- | ------------- | ------------------ | ----------- | ---------------- |
| Sistemas  | ncaceres    | Acme.1234!!nc | Nicolas Caceres    | `/bin/bash` | Administracion   |
| Sistemas  | jcisneros   | Acme.1234!!jc | Julio Cisneros     | `/bin/sh`   | Administracion   |
| Redes     | gvalenzuela | Acme.1234!!gv | Gillermo Valezuela | `/bin/bash` | N/A              |
| Redes     | projas      | Acme.1234!!pr | Patricio Rojas     | `/bin/bash` | N/A              |
| Seguridad | echahuan    | Acme.1234!!ec | Eduardo Chahuan    | `/bin/bash` | Administracion   |
| Seguridad | asegura     | Acme.1234!!as | Arturo Segura      | `/bin/sh`   | N/A              |

4. Seguridad en las cuentas

El oficial de seguridad informática de la empresa le solicito cambiar la política de seguridad de las cuentas de los usuarios basado en el grupo Primario en que se encuentren.

- Grupo Administración, Sistemas y Seguridad
	- Aviso de cambio de contraseñas: 7 días
	- Mínimo de días entre cambios: 20 días
	- Expiración de las contraseñas 20 de septiembre 2021
	- Expiración de la cuenta: Nunca
- Grupo Diseñadores y Redes
	- Todas las cuentas deben cambiar su contraseña en el próximo login
	- Aviso de cambio de contraseñas: 5 días
	- Mínimo de días entre cambios: 15 días
	- Expiración de las contraseñas 20 de diciembre 2020
	- Expiración de la cuenta: Nunca
- Grupo Ayudantes
	- Aviso de cambio de contraseñas: sin aviso
	- Mínimo de días entre cambios: sin cambio
	- Expiración de las contraseñas Nunca
	- Expiración de la cuenta: 5 de junio 2020

Preguntas
1. ¿Cuál es el contenido del archivo /etc/passwd al final de la actividad?
2. ¿Considera Importante el manejo de cuentas y su caducidad? Argumente:


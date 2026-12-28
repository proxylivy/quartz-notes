# Info

Lecturas Recomendadas
- [Youtube - Christian Romero - PT - Implement REST APIs with an SDN Controller](https://youtu.be/gk2TanYjX7I?si=_5O9Uz3BJJSPH0HB)

## Contexto

La empresa “DRY7122 S.A” se encuentra en proceso de evaluación tecnológica, donde buscará migrar equipos de conectividad antiguos por versiones más actualizadas. Por otro lado, se han enterado de que muchos de estos cambios involucran la automatización y la integración de la programación, por lo cual antes de hacer este cambio necesitan nivelar el conocimiento de los administradores de red en esta temática para luego proceder con el cambio respectivo.

# Requerimiento

**Consumo de API en Red Programable**

> [!NOTE] PT Funcionamiento
> Se debe modificar una opcion de Packet Tracer 8.2.2 para habilitar el mapeo al mundo real de la controlara cisco, las cuales se encuentra en la ruta “Options > Preferences > Miscellaneous > External Network Access” y habilitar ambos puntos como muestra la imagen

Utilizando archivo Cisco Packet Tracer "Implement REST APIs with an SDN Controller" y deberá realizar consumo de API a una controladora utilizando 
Postman, donde deberá lograr lo siguiente:
- Obtener token de la red programable, el cual deberá quedar almacenado en un ambiente llamado Prueba2
- Utilizar API que permita consultar por la red física.
- Utilizar API que permita crear usuario Prueba2 y clave SDN.2023. Deberá demostrar el acceso al dashboard de la controladora.

**Consumo de API Pública**

Utilizando el sitio de MapQuest y el token generado en laboratorio respectivo, deberá crear un código en VisualStudio Code de la máquina virtual DEVASC, donde el programa realice lo siguiente:
- Medir la distancia en kilómetros entre Santiago y Ovalle.
- Solicitar “Ciudad de Origen” y “Ciudad de Destino"
- Mostrar la duración del viaje en horas, minutos y segundos
- Mostrar el combustible requerido para el viaje representado en litros
- Todos los valores deben utilizar dos decimales.
- Debe imprimir la narrativa del viaje.
- Agregar una salida del programa con la letra “q”
- Subir el script creado en un repositorio público en GitHub con el nombre de “Evaluación N°2 DRY7122” y en la descripción los nombres de los integrantes. Debe incluir un commit con el nombre de “Consumo de API Pública”

**Docker y CI/CD**

Utilizando máquina virtual DEVASC deberá realizar lo siguiente:
- En el directorio Jenkins/sample-app deberá utilizar comando respectivo para almacenar todos los archivos en el actual directorio.
- Generar un git commit Docker y CI/CD
- Realizar la instalación del Docker Jenkins y configuración inicial de la aplicación respectiva.
- Generar un trabajo con el nombre Trabajo-Eva2, el cual debe estar asociado al repositorio de GitHub.
- Deberá cambiar el puerto de aplicación web de muestra, el cual deberá ser el 9999
- Configurar el trabajo creado que permita ejecutar y compilar el script para la puesta en funcionamiento de la página web de muestra.
- Validar que la página web de muestra esté disponible utilizando el puerto solicitado.
- Revisar que los archivos del directorio actual en que trabajó con Jenkins se encuentren respaldado en repositorio de GitHub.

**Control de Credenciales**

Utilizando máquina virtual DEVASC deberá realizar lo siguiente:
- Crear un script con el nombre de claves.py
- Agregar Código que importe los paquetes requeridos para la gestión de claves y el uso de la base de datos SQL.
- Debe agregar el código de Flask que permita al archivo crear la primera fase del contenido web de la ruta raíz. El sitio web utilizará el puerto 5000.
- Validar que el servidor Flask esté operativo utilizando comando curl.
- Agregar código para almacenar nombres de usuarios y contraseñas en texto plano.
- El código deberá verificar las nuevas credenciales.
- El código deberá en cada intento de sesión leer los parámetros de una solicitud HTTP y verificar la cuenta.
- A través del comando curl validará dos usuarios, en este caso los nombres de los integrantes de la evaluación. Las contraseñas para utilizar son a elección.
- Utilizando la aplicación DB Browser para SQLite, deberá abrir el archivo que contiene los usuarios y contraseñas utilizados en el paso anterior.


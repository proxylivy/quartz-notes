# Info

Objetivos
- Configura el almacenamiento local usando particiones y volúmenes lógicos persistentes.
- Distingue los distintos elementos de conforman un servidor RHEL, desde su inicio hasta su funcionamiento.
- Identifica las herramientas básicas para la Administración de Sistemas Operativos Linux.

Contexto: Una famosa empresa de almacenamiento lo contrata con la finalidad de que ud administre el sistema de archivos de los nuevos servidores adquiridos por la empresa. 

## Actividad

Debe contar con una máquina virtual corriendo el sistema operativo RedHat Enterprise Linux 8.X y agregar dos discos duros de 20gb c/u a la máquina, adicionalmente debe configurar las particiones para que se monten de forma automática al iniciar el S.O.


| Disco      | Particion       | Punto de Montaje | Tamaño |
| ---------- | --------------- | ---------------- | ------ |
| `/dev/sdb` | Principal, swap | `swap`           | 4gb    |
| `/dev/sdb` | Principal, ext4 | `/documentos`    | 10gb   |
| `/dev/sdb` | Extendida, ext4 | `/musica`        | 6gb    |
| `/dev/sdc` | Principal, swap | `swap`           | 5gb    |
| `/dev/sdc` | Principal, xfs  | `/peliculas`     | 8gb    |
| `/dev/sdc` | Principal, xfs  | `/respaldo`      | 7gb    |

Responde
1. ¿Cuál es la diferencia entre los sistemas de archivos swap, ext4 y xfs?
2. ¿Cuál es el beneficio de crear particiones?


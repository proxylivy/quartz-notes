# Info

Descripcion: Utilicen  los principales aspectos de seguridad normativas y políticas que permiten proteger los activos de una organización

Utiliza un VM con Windows 7 y otro con Kali Linux

## Actividad

Durante la siguiente actividad el estudiante deberá crear tres usuarios en un sistema operativo Windows y sus respectivas contraseñas, luego medir que tan robustas son.

1. Inicie su computador en Windows 7
2. Inicie la máquina virtual de Windows 7 provista en su VirtualBox con la interfaz de red en modo Red NAT.
3. En “Panel de Control” > “Cuentas de usuario” de Windows 7 cree los siguientes tres usuarios, según el ejemplo de la figura
	- user: test1 | pass: 1234
	- user: test2 | pass: abc12345
	- user: test3 | pass: 2017abcduoc123
4. Valida la "fortaleza" de cada contraseña utilizando [Kaspersky Password Checker](https://password.kaspersky.com/) y completa el siguiente recuadro

| User  | Contraseña     | Fortaleza | Tiempo de Cracking |
| ----- | -------------- | --------- | ------------------ |
| test1 | 12345          |           |                    |
| test2 | abc12345       |           |                    |
| test3 | 2017abcduoc123 |           |                    |


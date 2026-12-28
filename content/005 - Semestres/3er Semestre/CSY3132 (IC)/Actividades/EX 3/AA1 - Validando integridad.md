# Info

Descripcion: Realizar el paso a paso que se describe en la actividad que se relaciona con cálculo de HASH, cálculo de HASH con aplicaciones online, Validación de integridad y Cracking de HASH con herramientas.

Debes tener un VM con Kali Linux

## Actividad

**Calculo de Hash**

1. Levanta tu VM Kali Linux
2. Crea un archivo llamado `mensaje.txt`
3. Verifica la funcion MD5
	- `openssl dgst -md5 mensaje.txt`
	- `md5sum mensaje.txt`
4. Calcula la funcion SHA-1
	- `openssl dgst -sha1 mensaje.txt`
	- `sha1sum mensaje.txt`
5. Calcula la funcion SHA-256
	- `openssl dgst -sha256 mensaje.txt`
	- `sha256sum mensaje.txt`

**Calculo de Hash con aplicaciones Online**

Escribe un mensaje en calculadoras de hash, y revisa las salidas
- https://www.pelock.com/products/hash-calculator
- https://opensourcetoolkit.com/hash-generator
- https://toolsops.dev/en/tools/hash-calculator

**Validacion de Integridad**

1. Calcula la funcion SHA-256
	- `openssl dgst -sha256 mensaje.txt`
	- `sha256sum mensaje.txt`
2. Edita el archivo cambiando un solo caracter y guarda el archivo
3. Calcula nuevamente la funcion SHA-256 y compara los resultados
	- `openssl dgst -sha256 mensaje.txt`
	- `sha256sum mensaje.txt`
4. Ve a [Kali Linux - Get Kali VM](https://www.kali.org/get-kali/#kali-virtual-machines) y presiona "sum" para obtener el sha-256
5. Descarga esa imagen, una vez que termine, verifica el valor sha-256 de tu imagen descargada y comparala
	- `sha256sum kali-linux-2026.3-virtualbox-amd64.7z`
6. Compara el resultado local con el entregado por la descarga, deben ser los mismos

**Cracking de Hash con herramientas**

1. Obten el digest con MD5 de la palabra "`password`" y "`abc123`"
	- "`password`": `5f4dcc3b5aa765d61d8327deb882cf99`
	- "`abc123`": `e99a18c428cb38d5f260853678922e03`
2. Pon ambos valores MD5 dentro de un archivo llamado "`hash1.txt`"
3. Utiliza "John The Ripper" para realizar el crack de los digest
	- `john hash1.txt --format=Raw-MD5 --show`
4. Utiliza "Hashcat" para el mismo fin
	- `hashcat -m 0 hash1.txt /usr/share/wordlists/rockyou.txt --force`

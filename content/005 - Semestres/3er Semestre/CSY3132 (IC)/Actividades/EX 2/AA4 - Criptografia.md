# Info

# Actividad

**Criptografia**

1. Inicie su máquina Kali con la interfaz de red en modo NAT en modo Live.
2. Una vez que inicie, configura el teclado en formato Latinoamericano
	- `setxkbmap -layout latam`
3. Cree un directorio de trabajo, siguiendo el ejemplo
	- `mkdir cripto && cd cripto`
4. Ejecute el siguiente comando para revisar los algoritmos soportados por openssl
	- `openssl help`

Ejemplo del paso 4 (No es cannon)
```
Cipher commands (see the `enc' command for more details)
aes-128-cbc       aes-128-ecb       aes-192-cbc       aes-192-ecb       
aes-256-cbc       aes-256-ecb       aria-128-cbc      aria-128-cfb      
aria-128-cfb1     aria-128-cfb8     aria-128-ctr      aria-128-ecb      
aria-128-ofb      aria-192-cbc      aria-192-cfb      aria-192-cfb1     
aria-192-cfb8     aria-192-ctr      aria-192-ecb      aria-192-ofb      
aria-256-cbc      aria-256-cfb      aria-256-cfb1     aria-256-cfb8     
aria-256-ctr      aria-256-ecb      aria-256-ofb      base64            
bf                bf-cbc            bf-cfb            bf-ecb            
bf-ofb            brotli            camellia-128-cbc  camellia-128-ecb  
camellia-192-cbc  camellia-192-ecb  camellia-256-cbc  camellia-256-ecb  
cast              cast-cbc          cast5-cbc         cast5-cfb         
cast5-ecb         cast5-ofb         des               des-cbc           
des-cfb           des-ecb           des-ede           des-ede-cbc       
des-ede-cfb       des-ede-ofb       des-ede3          des-ede3-cbc      
des-ede3-cfb      des-ede3-ofb      des-ofb           des3              
desx              idea              idea-cbc          idea-cfb          
idea-ecb          idea-ofb          rc2               rc2-40-cbc        
rc2-64-cbc        rc2-cbc           rc2-cfb           rc2-ecb           
rc2-ofb           rc4               rc4-40            seed              
seed-cbc          seed-cfb          seed-ecb          seed-ofb          
sm4-cbc           sm4-cfb           sm4-ctr           sm4-ecb           
sm4-ofb           zlib              zstd              
```

**Generacion de llave privada**

1. Genere una llave privada de 2048 bits, con el siguiente comando `openssl genrsa -out private.key 2048`
2. Visualiza el archivo con el siguiente comando: `cat private.key`
3. Cree un archivo de texto llamado "`mensaje.txt`" con algún mensaje usando el editor nano
	- Pon un mensaje como "`Este esun archivo con un mensaje secreto`"


**Cifrado con el algoritmo DES**

1. Realice el cifrado DES
	- `openssl enc -in mensaje.txt -out mensaje.enc -e -des-cbc -k private.key -pbkdf2`
2. Visualiza el contenido del archivo cifrado
	- `cat mensaje.enc`
3. Descifra el mensaje utilizando el siguiente comando
	- `openssl enc -in mensaje.enc -out mensaje2.txt -d -des-cbc -k private.key -pbkdf2`
4. Visualiza el contenido del archivo descifrado
	- `cat mensaje2.txt`

**Cifrado con el algoritmo 3DES**

1. Realiza el cifrado 3DES
	- `openssl enc -in mensaje.txt -out mensaje2.enc -e -des-ede3-cbc -k private.key -pbkdf2`
2. Visualice el contenido del archivo cifrado
	- `cat mensaje2.enc`
3. Descifre el archivo
	- `openssl enc -in mensaje2.enc -out mensaje2.txt -d -des-ede3-cbc -k private.key -pbkdf2`
4. Visualiza el contenido del archivo descifrado
	- `cat mensaje2.txt`

**Cifrado con el algoritmo AES**

1. Realiza el cifrado AES
	- `openssl enc -in mensaje.txt -out mensaje3.enc -e -aes-256-cbc -k private.key -pbkdf2`
2. Visualiza el contenido
	- `cat mensaje3.enc`
3. Descrifra el mensaje
	- `openssl enc -in mensaje3.enc -out mensaje2.txt -d -aes-256-cbc -k private.key -pbkdf2`
4. Visualiza el contenido
	- `cat mensaje2.txt`

**Cifrado con el algoritmo AES usando semilla**

1. Cifra el mensaje e ingresa una contraseña
	- `openssl enc -in mensaje.txt -out mensaje4.enc -e -aes-256-cbc -pbkdf2`
2. Visualiza el contenido
	- `cat mensaje4.enc`
3. Descrifra el mensaje
	- `openssl enc -in mensaje4.enc -out mensaje2.txt -d -aes-256-cbc -pbkdf2`
4. Visualiza el contenido
	- `cat mensaje2.txt`

**Cifrado Asimetrico**

1. Genera la llave publica para el usuario
	- `openssl rsa -in private.key -pubout -out public.key`
2. Cifra el mensaje con la llave publica del usuario
	- `openssl rsautl -encrypt -inkey public.key -pubin -in mensaje.txt -out mensaje.enc`
3. Descifre el archivo usando la llave privada del usuario
	- `openssl rsautl -decrypt -inkey private.key -in mensaje.enc -out mensaje2.txt`
4. Compara ambos archivos
	- `cmp mensaje.txt mensaje2.txt`
	- `xxd mensaje.txt`
	- `xxd mensaje2.txt`

**Cifrado con el algoritmo Diffie-Hellman**

1. Crea un directorio de trabajo
	- `mkdir dh && cd dh`
2. Crea los parametros DH
	- `openssl genpkey -genparam -algorithm DH -out dhp.pem`
3. Visualiza la llave DH
	- `cat dhp.pem`
4. Genera las llaves privadas de ambos usuarios
	- `openssl genpkey -paramfile dhp.pem -out private1.key`
	- `openssl genpkey -paramfile dhp.pem -out private2.key`
5. Genera las llaves publicas de ambos usuarios
	- `openssl pkey -in private1.key -pubout -out public1.key`
	- `openssl pkey -in private2.key -pubout -out public2.key`
6. Genera el secreto compartido para ambos usuarios
	- `openssl pkeyutl -derive -inkey private1.key --peerkey public2.key -out secret1.bin`
	- `openssl pkeyutl -derive -inkey private2.key --peerkey public1.key -out secret2.bin`
7. Compara que ambos archivos son exactamente iguales
	- `cmp secret1.bin secret2.bin`
8. Revisa el contenido de ambos archivos
	- `xxd secret1.bin`
	- `xxd secret2.bin`

**Funciones HASH**

1. Crea un archivo de texto llamado `mensaje.txt`
2. Calcula la funcion HASH utilizando MD5 y guardala temporalmente
	- `openssl dgst -md5 mensaje.txt`
	- `md5sum mensaje.txt`
3. Modifica una sola letra del archivo y guardalo
4. Calcula nuevamente la funcion HASH utilizando MD5 y compara los resultados
	- `openssl dgst -md5 mensaje.txt`
	- `md5sum mensaje.txt`
5. Calcula esta vez la funcion HASH utilizando el algoritmo SHA-256
	- `openssl dgst -sha256 mensaje.txt`
	- `sha256sum mensaje.txt`
6. Modifica otra vez el archivo y guardalo
7. Calcula nuevamente la funcion HASH utilizando SHA-256 y compara los resultados
	- `openssl dgst -sha256 mensaje.txt`
	- `sha256sum mensaje.txt`

**Firma digital con RSA**

1. Crea un archivo de texto y llamalo "`mensaje.txt`"
2. Genera una llave privada con el algoritmo RSA
	- `openssl genrsa -out private.key 2048`
3. Genera la llave publica del usuario
	- `openssl rsa -in private.key -pubout -out public.key`
4. Genera la firma digital del archivo con el siguiente comando
	- `openssl dgst -sha1 -sign private.key -out signed.sha1 mensaje.txt`
5. Valida la firma digital con el siguiente comando (Deberia aparecer `Verified OK`)
	- `openssl dgst -sha1 -verify public.key -signature signed.sha1 mensaje.txt`
6. Realiza una modificacion al documento firmado (`mensaje.txt`)
7. Realiza la validacion de firmas otra vez (Deberia aparecer `Verification Failure`)
	- `openssl dgst -sha1 -verify public.key -signature signed.sha1 mensaje.txt`

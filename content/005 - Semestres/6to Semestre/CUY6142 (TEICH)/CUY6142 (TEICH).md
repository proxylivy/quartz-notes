# Info

Profe: Oscar Soto Orellana

> [!NOTE] Buuu
> Debido al escaso esfuerzo dedicado al desarrollo de este material, se ha decidido dejar sin transcribir aquellas actividades correspondientes al ramo de Telefonía. Estas pueden descargarse directamente desde los anexos del ramo.

## Descripcion del ramo
Las comunicaciones se trata de conectar personas mediante diferentes tecnologias

**Contenido**
- Pruebas
	- [[005 - Semestres/6to Semestre/CUY6142 (TEICH)/Pruebas/Prueba 01|Prueba 01]]
	- [[005 - Semestres/6to Semestre/CUY6142 (TEICH)/Pruebas/Prueba 02|Prueba 02]]
	- [[005 - Semestres/6to Semestre/CUY6142 (TEICH)/Pruebas/Prueba 03|Prueba 03]]
- [[005 - Semestres/6to Semestre/CUY6142 (TEICH)/ET|ET]]

## Info Sala 212
Equipos Fisicos:
- Servidores [Cisco - Unified Presence](https://www.cisco.com/c/en/us/products/unified-communications/unified-presence/index.html)
- Call Manager

Las credenciales de las maquinas son estas para que no se equivoquen, si se equivocan 5 veces, el CUCM se bloquea por 30 minutos

Topologia CUCM

![](https://slink.proxylivy.work/image/0c76a8c6-5240-4c17-802f-eaf3b3a58d90.png)

Credenciales CUCM Administration
- IP: 10.4.1.1
- User: `ccmadmin`
- Pass: `adpa$$1`

Credenciales CUCM Presence
- IP: 10.4.1.4
- User: `ccmadmin/cucmadmin`
- Pass: `adpa$$1`

Credenciales Acceso Windows Server
- IP: 10.4.1.10
- User: `ADMINISTRADOR`
- Pass: `Cisco,12345`

Maquina Base VMWare
- IP: 10.4.1.254
- User: root (no se exactamente)
- Pass: (No se exactamente)

# Uso de CUCM

Complementando la guia de portafolio que compartio el profe(De hace 10 años), no necesitan una cuenta previamente pero pueden usar la de CISCO ID (Netacad), esta herramienta permite hacer sandbox del CUCM a travez de [devnet](https://devnetsandbox.cisco.com/DevNet), pueden autenticarse con CISCO ID (Netacad), les permite reservar una instancia en linea, esta se llama "Collaboration 14.0", no hay otra disponible, el cual trae:
- Call Manager Publisher v14.0
- Call Manager Subscriber v14.0
- Cisco Instant Messaging an Presence (IM&P) v14.0
- Cisco Unity Connection Voicemail v14.0
- Windows 2022 Active Directory and DNS server

Lo importante es el tiempo que se puede mantener la instancia, estas se llaman politicas, las cuales dicen cuanto tiempo pueden mantenerse las instancias encendidad y todo lo demas, aqui esta listado


El funcionamiento es que cisco les permite una VPN, la comparten entre sus dispositivos y pueden hacer el enlace punto a punto para poder acceder a la red

Todo lo demas deberia de ser igual a la que dice el profe, yo llevo 2 dias esperando poder reservar, no me fiaria de nada de el sitio de devnetr
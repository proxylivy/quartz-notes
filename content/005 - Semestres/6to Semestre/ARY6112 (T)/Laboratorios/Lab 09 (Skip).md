# Info

Laboratorio de [[005 - Semestres/6to Semestre/ARY6112 (T)/ARY6112 (T)|ARY6112 (T)]]

## Topologia
![](https://slink.proxylivy.work/image/50503c7e-767d-487c-94ae-7f019e8bedc4.png)

## Contexto

Usted como Ing. De Networking deberá resolver el problema de funcionamiento de la empresa “TSHOOT S.A” la cual ha sido intervenidas por “especialistas”, pero el resultado solo fue la pérdida de conectividad. Su labor será resolver todos los inconvenientes presentados mediante una serie de tickets a resolver.

## Requerimientos

**Ticket 1: Protocolos IGP**
- El cliente ha mencionado que ha tenido perdida de conectividad al interior de ambas sucursales que utilizan EIGRP y OSPF a nivel de IPv4/IPv6.
- Se  ha solicitado detectar, resolver y documentar todos los problemas detectados.
- Una vez resuelto los problemas, se ha solicitado que a nivel de EIGRP, el PC cuando quiera llegar a Internet, utilice todo los enlaces disponibles a nivel de IPv4.
- Una vez resuelto los problemas, se ha solicitado que a nivel de OSPF, pueda reducir los temporizadores a nivel de IPv6, dejándolo a la mitad.

**Ticket 2: Protocolo EGP**
- El cliente ha solicitado que el protocolo MP-BGP no ha funcionado de manera correcta, y ha pedido revisar las relaciones de vecindad que estén en modalidad de full-mesh, con IP de siguiente salto en eBGP y loopback a nivel iBGP.
- El cliente ha pedido énfasis en la sucursal que tiene AS 65532 para que los routers iBGP tenga rutas validad según sus next-hop alcanzables.
- Se ha solicitado que R3 y R6 a nivel IPv4 prefiera ISP-1, en caso de no cumplirse condición deberá realizar las correcciones pertinentes.
- Todo el tráfico IPv6 a nivel de BGP debe pasar por el ISP-2. 

**Ticket 3: Redistribuciones**
- La redistribución a nivel de IPv4 es mediante route-map. Si estos no están operativos u erróneos deberán ser corregidos.
- La redistribución a nivel de IPv6 será de manera directa.
- Comprobar conectividad completa entre los PC a nivel de IPv4/IPv6 y mediante trazas.

# Configuracion

...
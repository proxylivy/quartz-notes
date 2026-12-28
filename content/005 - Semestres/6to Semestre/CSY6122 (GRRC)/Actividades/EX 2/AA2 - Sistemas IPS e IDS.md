# Info

# Actividad

## Parte 1

Esta actividad en realidad no la realizamos, asi que salta a la parte 2

**Instalación de herramienta IDS y monitoreo de eventos de seguridad**

> [!TIP] Nota sobre las versiones
> [EasyIDS](https://sourceforge.net/projects/easyids/files/EasyIDS/) es una distribucion linux basada en CentOS, su ultima version es la 0.4 del 2009, asi que no sera comoda de trabajar... Su chiste es que trae [Snort](https://www.snort.org/) preinstalado, pero supongo que seria mas comodo igual instalar Snort3 es un sistema mas moderno de todas formas.

Instrucciones
- Inicie su computador en Windows 7
- Cree una máquina virtual en Virtual Box con
	- Sistema Operativo: Linux, Other
	- Memoria RAM: 512 MB
	- Disco duro: 8GB
- Instale la máquina virtual Easy IDS provista por su profesor
- Ejecute la instalación por defecto
- Cree la password de root
- Una vez finalizada la instalación, apague la máquina virtual y habilite las dos interfaces de red como se muestra en la figura:
	- Adaptador 1: modo puente
	- Adaptador 2: modo anfitrión, modo promiscuo: permitir todo
- Inicie la máquina virtual con boot desde el disco duro, utilice la contraseña de root creada en el proceso de instalación.

Verifique que ambas interfaces están operativas, tal como se muestra en la figura:
```
ip -br a
eth0         UP             192.168.0.109/24
eth1         UP             ???
```

Conectate mediante el navegador a la interfaz eth0 de EasyIDS, las credenciales son:
- User: `admin`
- Pass: `password`

Haga click en la opción "Analysis" > "BASE" para visualizar el tráfico monitoreado por el IDS.

**Creación de la máquina "victima"**

Cree una nueva máquina virtual en Virtual Box, con Sistema Operativo Linux, Ubuntu y 512 MB de RAM.

Instale la máquina virtual "Metasploitable" provista por su profesor.

Configure la interfaz de red en modo “anfitrión”, el inicio (boot) desde el disco duro y en la opción Sistema > Procesador, habilite la opción PAE/NX.

Inicie la máquina virtual e ingrese con:
- User: `msfadmin`
- Pass: `msfadmin`

**Instalación de la maquina "atacante"**

Instale la máquina virtual Kali Linux, provista por su profesor, con la interfaz de red en modo anfitrión.

**Inicio de la sesión de monitoreo**

Ejecute desde la maquina Kali Linux el siguiente comando para realizar un barrido de puertos a la maquina víctima:
```
nmap <IP_VICTIMA>
```

Revise la interfaz de administración de EasyIDS para ver las alertas generadas.

**Creación de reglas de seguridad**

En el directorio de reglas /etc/snort/rules, cree un archivo de texto

Cree una regla dentro del archivo creado para detectar tráfico FTP, use el siguiente ejemplo:
```
alert tcp any any -> any 21 (msg:”hola”; sid:1000000; rev:1;)
```

Edite el archivo de configuración de snort a través de la interfaz gráfica:

Agregue la línea: include `$RULE_PATH/”_nombre archivo”_`

Agregue el archivo a la configuración de "Snort RuleSets"

Grabe el archivo de configuración y reinicie snort.

Genere el tráfico FTP desde su Kali Linux según la regla configurada y compruebe que el contador de alertas se incremente.

Configure una regla para:
- Tráfico icmp desde Kali Linux hacia el servidor Metasploitable
- Tráfico http desde el Kali Linux hacia el servidor Metasploitable
- Tráfico ssh con login de usuario "msfadmin"
- Identificar cuando un usuario baja un archivo de nombre “miarchivo.txt” vía FTP
- Generar una regla para detectar un ataque de SQL Injection desde Kali Linux utilizando el siguiente ejemplo:
```
alert tcp any any -> $HOME_NET $PORT_HTTP (msg: "SQL Injection Attempt - and 1=1"; content: "GET"; http_method; uricontent: "and 1=1"; nocase; classtype:web-application-attack; sid:3000001; rev:1;)
```

## Parte 2

> [!TIP] Lecturas Recomendadas
> - https://blog.wireshark.org/2023/09/the-evolution-of-system-introspection-from-bpf-to-wireshark-to-falco/
> - https://www.redhat.com/sysadmin/security-intrusion-detection

Esta es la parte que si realizamos

Investiguen y respondan

- ¿Qué es un IDS y cómo funciona?
	- R: Un IDS es una herramienta de seguridad que permite el monitoreo y detección de intrusos, permite generar alertas.
	- En su funcionamiento, casi todos funcionan con [TCPDump](https://www.tcpdump.org/index.html) y [Libpcap](https://github.com/the-tcpdump-group/libpcap) (linux), esta librería en Windows se llama “[npcap](https://npcap.com/)”, las cuales están basadas y desarrollabas en conjunto con cBPF y eBPF o XDR, estos paquetes permiten la captura de datos en una red.
- Tipos de IDS: basado en host (HIDS) vs. basado en red (NIDS)
	- R: Cada tipo de IDS son
		- HIDS: Es usado como punto final en los dispositivos, analiza la integridad de los archivos, logs y captar paquetes (OSSEC es un ejemplo)
		- NIDS: Es usado como punto medio, analizando el trafico que pasa por el como van a los demás dispositivos en la red
- Diferencia entre IDS e IPS (Intrusion Prevention System)
	- R: Un IDS se encarga de monitorear y dar aviso. Un IPS se encarga de monitorear, dar aviso y tener contramedidas ante diferentes tipos de ataques
- Ejemplos de herramientas IDS más utilizadas (Snort, Suricata, Ossec, Samhain, Bro o Kismet.)
	- R: [Falco](https://falco.org/) es una herramienta Open Source desarrollada y mantenida por la [CNCF](https://www.cncf.io/), permite analizar comportamientos, trafico de datos y protocolos en tiempo real como otros IDS, pero también permite analizar llamadas del sistema a través del Kernel (eBPF) y es nativo con la existencia de la nube (Docker o Kubernetes) por lo que es aún más flexible.
- Beneficios y limitaciones de los IDS
	- R: Los beneficios de los IDS es su disponibilidad, debido a que hay un abanico más grande de opciones, pero ante un ataque, solo podrá avisar y no dar respuestas contundentes ante un ataque

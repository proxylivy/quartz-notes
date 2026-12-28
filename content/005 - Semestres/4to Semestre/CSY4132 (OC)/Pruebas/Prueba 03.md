# Info

Se utilizaran los VMs
- Kali Linux (Reemplazo a CyberOps Workstation) o CentOS 7 (nah)
- Metasploitable
- Windows 7 (IE8-Win7) o Windows Server

Recuerde de configurar las interfaces de red de la máquina virtual en MODO HOST ONLY o RED NAT según corresponda

# Desarrollo

**Implementación de Sistema de Detección de Intrusos Basado en Host (25 puntos)**

Realice la instalación de la solución OSSEC de tipo agente y servidor en los respectivos equipos, donde deberá demostrar:
- Instalación del servidor OSSEC en CentOS 7
- Instalación del agente OSSEC en equipo Windows
- Sincronización entre el agente OSSEC Windows y el servidor OSSEC
- Evidencia de mensaje generado en servidor OSSEC, en donde se detecte el cambio de hora realizada en equipo Windows.
- Agregue dos usuarios con los integrantes del equipo y evidencie los cambios informados por el agente.

**Análisis de vulnerabilidades (20 puntos)**

En una sección de esta evaluación deberá ocupar las máquinas virtuales Kali Linux y Metasploitable y Ambas máquinas virtuales deberán estar en adaptador solo anfitrión o modo puente.

- Demostrar a través de un dork, sitios con dominio .gov que contengan archivos .csv
- Demostrar a través de herramienta respectiva, servidores web en Santiago con el puerto 80. Realice escaneo con NMAP.
- Demostrar a través de herramienta respectiva los servidores ftp en Argentina. Realice escaneo con NMAP.

Instalación de NESSUS en KALI 2022.
- Instalar Nessus Essential en Kali 2022 para su posterior uso, evidencie el proceso de instalación
- Demostrar a través de herramienta **NESSUS** las vulnerabilidades detectadas en máquina virtual Metasploitable, en este ítem deberá utilizar MV instalada en los laboratorios de la sala.
- Indicar una vulnerabilidad con nivel CVSS más alta detectada.
- Explicar técnicamente como solucionar la vulnerabilidad encontrada y que controles de acceso son necesarios para proteger el dispositivo.

**Análisis de vulnerabilidades (15 puntos)**

Respecto de las siguientes vulnerabilidades, responda:
- CVE-2019-0708
- CVE-2017-7670
- CVE-2021-42013
- MS17-010

1. Descripcion de cada una
2. Sistemas afectados
3. Score CVSS
4. Atributos de la Seguridad de la información afectados
5. Si es explotable o no

**Captura de tráfico, obtención de información interesante y crack de password. 20 pts. (wireshark)**

Descargue el siguiente archivo de captura y obtenga la información filtrada por un protocolo de transferencia de archivos. (10 pts)
- https://github.com/ncontador/captura1

Obtenga la contraseña de Juanito y Fabiola. (10 pts)

**Captura de tráfico, encontrar malware y obtener los IOC de él. (20 pts)**

Descargue el siguiente archivo de captura, busque y obtenga el malware que viaja por algún protocolo https://github.com/ncontador/captura-malware (10 Puntos).

Suba el malware a virus total y app.any.run obtenga los IoC. (10 puntos)


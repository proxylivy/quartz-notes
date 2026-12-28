# Info

Caso de Estudio de [[005 - Semestres/7mo Semestre/DRY7112 (DAR)/DRY7112 (DAR)|DRY7112 (DAR)]], continuacion de [[005 - Semestres/7mo Semestre/DRY7112 (DAR)/Casos de Estudio/Caso 9 - Politicas de seguridad|Caso 9 - Politicas de seguridad]]

Objetivo: Se presentarán diferentes consideraciones con respecto a la implementación de Data Center para la red de la clínica

> [!NOTE] Misma Topologia
> No se modificará el diagrama de topología confeccionado en el caso 6, por lo que se recomienda verificar su diseño y mejorarlo si fuese el caso

## Topologia (Mia)

Para comparacion, te comparto mi topologia, se desarrollo hasta el Caso 7 y luego simplemente se agregaron los informes, convenci a mi profesor de utilizar [Excalidraw](https://excalidraw.com/). Lo que me permite guardar los dibujos originales (Guardados como anexos) y exportarlo directamente como SVG

![1000](https://slink.proxylivy.work/image/e575a05c-cf9f-44a9-8a38-e4285899c6e0.svg)

![1000](https://slink.proxylivy.work/image/c9078a73-9d19-41ed-b5f0-d6792f710460.svg)

**Contexto**

De acuerdo con lo revisado anteriormente, en los recintos de las clínicas se han ido diseñando conforme a la Arquitectura Empresarial de Cisco, definiendo módulos y submódulos de red. Cada uno de ellos, tienen una función específica dentro de la red hospitalaria.

Además, se definió una propuesta de conectividad y direccionamiento escogiendo el mejor protocolo de enrutamiento como IGP, además de la integración de servicios de telefonía, inalámbrica y seguridad en la red convergente.

Para finalizar el proyecto de red de la Clínica “Los Olmos”, es necesario definir las directrices para la implementación de un pequeño Data Center que servirá para albergar los 70 servidores actuales, además, de los dispositivos críticos que componen el perímetro WAN.

En las clínicas existen 70 servidores, de los cuales uno es un servidor web que ofrece servicios a los pacientes mediante “Mensajería en texto” y otro servidor para la WEB corporativo.

Dichos servidores estarán implementados en la zona Desmilitarizada, con el fin de que puedan ser accedidos desde redes remotas.

Los servidores restantes, componen parte de las bases de datos internas del hospital, como base de datos de fichas médicas, almacenamiento de exámenes médicos, información financiera de cada cliente, así como también, información respecto a la previsión de salud de cada uno de ellos.

Todo Data Center, debe tener consideraciones sobre seguridad, definir un método restringido de acceso, para que solo el personal autorizado pueda acceder a los equipos físicos, para eventuales mantenimientos o remplazos de equipos.

Además, otro aspecto importante es la climatización que debe tener el lugar para garantizar un correcto funcionamiento de los equipos. Se debe contar con un sistema de ventilación adecuado, con el fin de mantener una temperatura constante en los equipos, para así garantizar la máxima eficiencia de ellos.

Todos y más de estos aspectos, están definidos en el estándar TIA 942, que establece y proporciona una serie de recomendaciones y directrices para la instalación de sus infraestructuras.

# Instrucciones

**Paso 1**

Detallar las características y funciones de un centro de datos para la red de las clínicas, es preciso en este punto, explicar la importancia de tener aislados y protegidos los equipos que servirán de base para el funcionamiento de las aplicaciones necesarias para la operación de todas las clínicas

**Paso 2**

Determinar los aspectos físicos que deberás considerar para la implementación del centro de datos en la red hospitalaria, incluyendo los materiales y cableado estructurado, en este punto es importante detallar los tipos de rack que comúnmente se utilizan, junto con el tipo de piso estándar que deberá tener el centro de datos. (Cableado estructurado – CAT6a equipo de red – Cat8 para los servidores), tipo de rack y detalle del piso que se implementará) de acuerdo con el estándar TIA942

**Paso 3**

Detallar los sistemas de energía de respaldo necesarios para soportar los 70 servidores, suponiendo que cada uno consuma aproximadamente 850 Watts y los equipos críticos de la red, deberán explicar los cálculos que utilizaran para la determinación de la cantidad de Volts-Amperes y para la definición de la energía auxiliar necesaria e indispensable para mantener una continuidad operacional del centro de datos. (UPS – Generador eléctrico), especificar el equipamiento requerido.

Ejemplo de cálculo: 1150W/0,8=1437,5VA, por lo que deberán calcular la necesidad de VA en función de las cantidades de servidores actuales, junto con los equipos de red críticos y determinar la cantidad y potencia de cada UPS o generador eléctrico necesario 

**Paso 4**

Incorporar en el informe, los aspectos de seguridad para el acceso al centro de datos, es importante contemplar, mecanismos de seguridad para el acceso y control del ingreso del personal especializado al lugar donde se encontrarán el equipamiento.


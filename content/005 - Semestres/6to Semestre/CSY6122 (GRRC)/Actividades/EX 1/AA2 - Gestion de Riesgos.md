# Info

**Descripcion del Caso**

Un minorista importante se vio comprometido, lo que resultó en la pérdida de aproximadamente 45 millones de registros de tarjetas de crédito y débito. Las estimaciones de los costos totales finales para el minorista fueron de hasta US $ 18 mil millones, incluidos los costos incurridos por los bancos al tener que reemplazar las tarjetas y cubrir los cargos fraudulentos resultantes. También incluyó los posibles costos de demandas, sanciones gubernamentales y multas impuestas por la principal organización de tarjetas de crédito por no cumplir con PCI. El minorista también sufrió una disminución del 46 por ciento en las ventas navideñas cuando se hizo pública la infracción.

Tras el análisis del incidente, se descubrió que la infracción fue facilitada inicialmente por un correo electrónico de phishing a uno de los proveedores de servicios del minorista, una pequeña empresa de HVAC. El minorista tenía un proveedor de servicios y un portal de proveedores para facilitar las compras y la facturación. Una vez que los piratas informáticos obtuvieron acceso a la empresa de servicios, utilizaron el portal del minorista para acceder a la red del minorista. Aunque el portal estaba en una parte segmentada de la red, los intrusos lograron unir el segmento y obtener acceso a la red interna. Desde allí, obtuvieron acceso al sistema de punto de venta (POS) donde instalaron malware en los terminales POS que capturaron transacciones de tarjetas de crédito y débito porque el tráfico de POS estaba en texto sin cifrar para evitar la sobrecarga del sistema asociada con el cifrado.

La información no cifrada de la cliente interceptada se almacenó en el servidor del minorista comprometido y luego se exfiltró a una serie de proveedores de servicios de Internet antes de finalmente enviarse al extranjero en un esfuerzo por ocultar el rastro. Para enmascarar la exfiltración, los datos se enviaron solo durante el horario comercial normal. El análisis descubrió que la exfiltración no comenzó hasta varias semanas después de la instalación del malware.

El minorista había contratado previamente a FireEye para monitorear sus sistemas en busca de intrusiones y malware. Casi de inmediato, FireEye envió varias alertas al departamento de seguridad del minorista indicando cuáles de los servidores estaban comprometidos según el acuerdo con el minorista. El grupo de seguridad no tomó ninguna medida inmediata. No se tomó ninguna medida hasta varias semanas después, cuando el minorista recibió una notificación de una agencia gubernamental de que se había comprometido.

**Preguntas**

1. Desde el punto de vista de la gestión de riesgos, ¿quién en la organización debería asumir la responsabilidad principal de este evento? Justifique su respuesta
	- R: El departamento de seguridad del minorista, debido a que les aviso FireEye sobre la filtración de datos, pero no hicieron nada al respecto, lo que hizo escalar la situación.
2. ¿Qué se podría haber hecho para asegurar que se tomara la acción más efectiva cuando FireEye notificó al departamento de seguridad de la compañía que los servidores se habían comprometido?
	- R: Hacer una comprobación interna según el informe que entrego FireEye para poder encontrar el malware instalado
3. ¿Qué podría sugerir el gerente de seguridad de la información desde el punto de vista de la gestión de riesgos para evitar que ocurra un incidente similar en el futuro?
	- R: Se deberian tomar las siguientes medidas
		- Encriptar todas las comunicaciones
		- Separar la red realmente, para que no con un acceso, se consiga acceder al área interna
		- Seguir el estándar PCI DSS para evitar problemas con los bancos y emisores de tarjetas de Credito/Debito
		- Orientar a los empleados sobre la seguridad y no caer en los mensajes de Phishing
		- Tomar acción inmediata antes los ataques informaticos


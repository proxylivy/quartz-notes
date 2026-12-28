# Info

Los Anexos contienen videos sobre la instalacion de RadioMobile, no te lo pierdas

Descripcion: interioricen con la determinación de una infraestructura Wireless con antenas, planos y ubicación de sitios, junto con sus características en un entorno corporativo, esta actividad se realizará utilizando la herramienta Radio Mobile

> [!NOTA] Disponibilidad
> La actividad esta disponible como PDF debido al uso de Imagenes de Radiomobile

# Actividad

Debes tener Radiomobile instalado y funcionando

1. Identificación de Coordenadas en Google Earth
	1. Los puntos que definió en el enlace anterior traspáselos a Google Earth. En el ejemplo, Duoc Plaza Oeste y Gimnasio Municipalidad de Cerrillos
2. Traspaso de coordenadas a Radio Mobile e Ingreso de datos y parámetros de Enlace
	- Arranque Radio Mobile, ingrese a la pestaña “Archivo” y elija “Nuevas Redes”, deje el número de redes, unidades, sistemas y memoria por defecto y presione OK.
	- Ingrese a la pestaña “Propiedades del Mapa”, y en “Seleccionar nombre de ciudad” elija la ciudad en donde está su enlace. Presione “Extraer” y espere que cargue desde Internet.
	- Finalmente, ingrese a “Propiedades de Unidades” y pegue las coordenadas desde Google Earth cada una en una unidad diferente.
3. Elija la pestaña “Propiedades de Redes” y defina en la “Red 1” los datos de nuestro enlace:
	- En la Pestaña “Parámetros”: Nombre de la Red, por ejemplo DUOC-Cerrillos. Coloque los valores de frecuencia mínima y máxima que anotó en el punto 1, a); Difusión con % por default, clima: continental templado (si corresponde en su caso)
	- En la pestaña “Topología” elija “Red de datos, cluster (Nodo/Terminal)”
	- En la pestaña “Miembros” elija las 2 Unidades grabadas anteriormente, en donde una (la primera) debe definirla como “Nodo” y la otra como “Terminal”.
	- En la pestaña “Sistemas” coloque los datos de potencia y ganancia de antena que anotó en el punto 1,a), por ejemplo:
		- Sensibilidad (Umbral): -95dBm
		- Potencia Tx: 23 dBm 
		- Antena: 13dBi
		- Altura que definimos en el punto 1, b) último párrafo (3m)
		- Tipo de antena: cardio.net (???)
4. Resultados
	- Entramos a la pestaña “Enlace de Radio” y observamos los resultados
	- Finalmente, desde la pestaña “Editar” elija la opción “Exportar…” y exporte el archivo con la opción Google Earth.
	- Entre a Google Earth y cargue el archivo guardado. Observe el enlace y use Street view para acercarse a algún punto.

# Info

Descripcion: Identifique características de la digitalización de llamadas, realice cálculos sobre la digitalización, además de dimensionar recursos telefónicos necesarios para una organización.

# Actividad

**Cálculos Nyquist**

A partir del teorema de Nyquist, y sabiendo que la señal de voz en un canal telefónico se envía a un máximo de 4000Hz, indique la velocidad mínima para transmitir la señal por un canal de voz digital (explique). Además, si esas muestras se cuantifican en 128 niveles, qué velocidad de flujo de datos se requiere en el canal para poder transmitir las muestras.  

El teorema de Nyquist, nos indica que una señal f(t) mostrada a intervalos periódicos, necesita una señal del doble de la frecuencia máxima para poder ser muestreada.

*Ejemplo*:
- Frecuencia máxima: 4000 Hz.
- Frecuencia de muestreo por el Teorema de Nyquist: 4000 hz * 2: 8000Hz: 8Khz
- 256 niveles en digital:(11111111) u 8 bits. (2 elevado a 8)
- Velocidad de flujo de datos: 8 bits * 8000 Hz: 64.000Hz 
 
Velocidad Mínima:  
- 2 * Nro. de Bit de Codificación * Ancho de Banda:  
- 2 * 8 bit * 4000 Hz = 64.000 bit/seg

A partir del teorema de Nyquist una señal de voz en un canal telefónico con frecuencias máximas de 4000 Hz tiene 64.000 bit/seg como velocidad mínima para transmitir la señal por un canal de voz digital. Si esas muestras se cuantifican en 256 niveles la velocidad de flujo de datos que requiere el canal para transmitir las muestras es de 64.000 Hz

Por lo tanto, para cada uno de los ejercicios obtenga la frecuencia de muestreo, la velocidad en el flujo de datos y la velocidad mínima para el envío de la señal telefónica:

Ejercicio 1
- Frecuencia máxima: 3550 Hz.  
- Frecuencia de muestreo por el Teorema de Nyquist:  
- Niveles en digital: 3 bits 
- Velocidad de flujo de datos:
- Velocidad Mínima:

Ejercicio 2
- Frecuencia máxima: 15000 Hz.  
- Frecuencia de muestreo por el Teorema de Nyquist:  
- Niveles en digital: 12 bits 
- Velocidad de flujo de datos:  
- Velocidad Mínima:

Ejercicio 3
- Frecuencia máxima: 5200 Hz.  
- Frecuencia de muestreo por el Teorema de Nyquist:  
- Niveles en digital: 6 bits 
- Velocidad de flujo de datos:  
- Velocidad Mínima:

Ejercicio 4
- Frecuencia máxima: 2750 Hz.  
- Frecuencia de muestreo por el Teorema de Nyquist:  
- Niveles en digital: 9 bits 
- Velocidad de flujo de datos:  
- Velocidad Mínima:

Ejercicio 5
- Frecuencia máxima:8456 Hz.  
- Frecuencia de muestreo por el Teorema de Nyquist: 
- Niveles en digital: 7 bits. 
- Velocidad de flujo de datos:  
- Velocidad Mínima:

**Cálculos Principios de tráfico**

Dados los siguientes casos:
a) 29 llamadas de las cuales 15 tienen una duración promedio de 750 segundos y 14 de 80 segundos. 

b) 650 llamadas de las cuales 330 tienen una duración promedio de 135 segundos, 290 de 420 segundos y 30 de 230 segundos. 

c) 115 llamadas de las cuales 60 tienen una duración promedio de 600 segundos, 30 de 500 segundos, 15 de 970 segundos y 10 de 1150 segundos. 

d) 145 llamadas de las cuales 70 tienen una duración promedio de 428 segundos, 40 de 397 segundos, 30 de 742 segundos y 5 de 850 segundos. 

e) 175 llamadas de las cuales 90 tienen una duración promedio de 530 segundos, 70 de 400 segundos, 10 de 570 segundos y 5 de 1130 segundos.

- Calcule el AHT (Average Hold Time).
- Calcule el BHT (Busy Hour Traffic).
- Convierta el tráfico en Erlang a CCS.

Obtenga la cantidad máxima de Erlangs en la hora más ocupada (BHT)
- Líneas = 135 y probabilidad de bloqueo = 1%
- Líneas = 125 y probabilidad de bloqueo = 5%
- Líneas = 83 y probabilidad de bloqueo = 7%
- Líneas = 122 y probabilidad de bloqueo = 9%
- Líneas = 72 y probabilidad de bloqueo = 11%

Obtenga la cantidad de líneas necesarias para:
- BHT = 67 Erlang y probabilidad de bloqueo = 2%
- BHT = 75 Erlang y probabilidad de bloqueo = 4%
- BHT = 37 Erlang y probabilidad de bloqueo = 3%
- BHT = 125 Erlang y probabilidad de bloqueo = 7%
- BHT = 112 Erlang y probabilidad de bloqueo = 5%

# Linkografia
- [Westbay - ERLANG B Calculator](https://www.erlang.com/calculator/erlb/)
- [Wikipedia - Tabla de multiplos y submultiplos](https://es.wikipedia.org/wiki/Sistema_Internacional_de_Unidades#Tabla_de_m%C3%BAltiplos_y_subm%C3%BAltiplos)


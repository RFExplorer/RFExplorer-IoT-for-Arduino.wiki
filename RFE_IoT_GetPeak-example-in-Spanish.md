Este es un ejemplo muy simple. Es un "Hello World" para entender cómo funciona la biblioteca RF Explorer 3G + IoT.

## ¿Qué es lo que hace?

Inicializa el módulo de RF, luego solicita los detalles de configuración y comprueba el valor de señal de pico en Amplitud y Frecuencia dentro del rango de exploración de RF por defecto.

## ¿Cómo ejecutarlo?

Cargue el ejemplo RFE_IoT_GetPeak en el Arduino DUE y vea los resultados en el Serial Monitor del entorno de Arduino.

_Optional_: Una fuente de señal como RF Explorer Signal Generator, sintonizado a 1,2 GHz será útil para mostrar la actividad real de la señal.
## Resultados esperados

Como se muestra a continuación, la salida en el Monitor serie incluye la siguiente información:

* IoT Library encabezado y versión
* Un print _New Config_ que indica mientras el módulo está reportando la configuración actual
* Un par de detalles de impresión con rango de exploración de frecuencia de inicio / parada según lo definido por los ajustes predeterminados actuales en el módulo RF. En aras de la simplicidad, este ejemplo no cambia la configuración predeterminada establecida como 1,180 - 1,200 MHz.
* Escaneo continuo de este rango, con informe de valor de señal de pico detectado en tal rango.
* En el informe a continuación, podemos ver el escaneado normal es el nivel de ruido durante un tiempo (no se detecta actividad de RF real). Los niveles en el rango de -98 a -100dBm son el nivel de ruido, no se detecta ninguna señal real.
* En algún momento una clara y potente señal de 1 GHz comienza a transmitir cerca y por lo tanto se detecta, como señal de -20dBm.
![]()

## Descripción detallada del código fuente

Como se describe en la [referencia de la biblioteca] (https://github.com/RFExplorer/RFExplorer-IoT-for-Arduino/wiki/Library-reference-in-spanish), la función `setup ()` configura la comunicación requerida, con algunos retrasos intermedios Para garantizar la correcta inicialización del hardware.

Después, el boceto de Arduino ejecutará la función `loop ()` capturando continuamente todas las análisis del módulo RF Explorer 3G + IoT.
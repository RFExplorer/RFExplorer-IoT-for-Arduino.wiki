Este es un ejemplo más complejo usando RF Explorer 3G+ IoT, basado en[ejemplo RFE_IoT_GetPeak](https://github.com/RFExplorer/RFExplorer-IoT-for-Arduino/wiki/RFE_IoT_GetPeak-example-in-Spanish).

La principal limitación de RFE_IoT_GetPeak es la selección del rango de frecuencia, utilizado por defecto y no seleccionado en realidad por el boceto de Arduino.

## ¿Qué es lo que hace?

Inicializa el módulo de RF, luego solicita los detalles de configuración y comprueba el valor de señal de pico en Amplitud y Frecuencia dentro del rango del analizador por defecto.

## ¿Cómo ejecutarlo?

Cargue el ejemplo RFE_IoT_SweepAndChangConfig en el Arduino DUE y vea los resultados en el Serial Monitor del entorno de Arduino.

_Opcional_: Utilice una fuente de señal como RF Explorer Signal Generator, sintonizado a 1,2 GHz. El generador será útil para mostrar la actividad real.

## Resultados esperados

Como se muestra a continuación, la salida en el Serial Monitor incluye la siguiente información:

* Encabezado y versión de la librería IoT
* Un print _New Config_ que indica cuando el módulo envía la configuración actual
* Un par de detalles de impresión sobre el rango del analizador de frecuencia. Muestra la frecuencia de inicio y parada según lo definido por los ajustes predeterminados actuales en el módulo RF. Por simplicidad, este ejemplo no cambia la configuración predeterminada establecida como 1,180 - 1,220 GHz.
* Escaneo continuo sobre ese rango. Se muestra en pantalla el valor de pico de la señal detectada.
* En la imagen siguiente, podemos ver primero un análisis durante un tiempo del nivel de ruido. Los niveles en el rango de -98 a -100dBm son dicho nivel de ruido, no se detecta ninguna señal real.
* En algún momento una clara y potente señal de 1,2 GHz comienza a transmitir cerca y por lo tanto se detecta. Es una señal de -20dBm.

## Detailed source code description

A couple of constant #define symbols allows different configuration of the same sketch:

* _SPAN_KHZ: span scan in MHZ to use in the code
* _SWEEPS: Number of sweeps for each configuration

The main difference (in code) with the simpler example is this new _if clause_ where we end up changing the configuration by using the `g_objRF.sendNewConfig(nStartFreqKHZ, nEndFreqKHZ)` function:

>             if (bChangeConfig == true)
>             {
>                 //Get configuration from RF module and add to constant defined values
>                 unsigned long int nStartFreqKHZ = g_objRF.getConfiguration()->getStartKHZ() + _SPAN_KHZ;
>                 unsigned long int nEndFreqKHZ = nStartFreqKHZ + _SPAN_KHZ;
>                 if (nEndFreqKHZ > g_objRF.getConfiguration()->getMaxFreqKHZ()) 
>                 {
>                     //Frequency limit, reconfigure with minimum value of RF module
>                     nStartFreqKHZ = g_objRF.getConfiguration()->getMinFreqKHZ();
>                     nEndFreqKHZ = nStartFreqKHZ + _SPAN_KHZ;
>                 }
>                 //Send Command to change RF module configuration
>                 g_objRF.sendNewConfig(nStartFreqKHZ, nEndFreqKHZ);
>             }

## Further changes

Simple code changes will allow you to make this code work in very different and useful ways:

* Change _SPAN_KHZ to other values in valid range to suit your needs. The wider the span, the lower the resolution but the faster will the full range will be covered.
* Change _SWEEPS to report more or less sweep scans. You may also replace with a variable to remain scanning on a particular range for longer if no signal is detected above certain threshold, etc.
* Change the start/stop ranges, for that the line with `if (nEndFreqKHZ > g_objRF.getConfiguration()->getMaxFreqKHZ())` would change to something like `if (nEndFreqKHZ > nMyValue)`. An example on how to scan the FM broadcast range only:

>                 if (nEndFreqKHZ > 108000) 
>                 {
>                     //set new start frequency in FM broadcast range
>                     nStartFreqKHZ = 87500;
>                     nEndFreqKHZ = nStartFreqKHZ + _SPAN_KHZ;
>                 }

# Ejemplo RFE_IoT_SweepAndChangeConfig

Este es un ejemplo más complejo usando RF Explorer 3G+ IoT, basado en[ejemplo RFE_IoT_GetPeak](https://github.com/RFExplorer/RFExplorer-IoT-for-Arduino/wiki/RFE_IoT_GetPeak-example-in-Spanish).

La principal limitación de RFE_IoT_GetPeak es la selección del rango de frecuencia, utilizado por defecto y no seleccionado en realidad por el boceto de Arduino.

## ¿Qué es lo que hace?

Inicializa el módulo de RF, luego solicita los detalles de configuración y comprueba el valor de señal de pico en Amplitud y Frecuencia dentro del rango del analizador por defecto.

## ¿Cómo ejecutarlo?

Este sketch  configura varios rangos de análisis en  frecuencia. Diferente frecuencias de inicio y parada de exploración, mostrando iterativamente el resultado de señal pico capturado en cada uno de ellos.

Utilizará la configuración por defecto del analizador. Tras ello incrementará dicho rango en los barridos

Comienza en la gama de frecuencia más baja posible de 15MHz y, usando un span de 10MHz, hará algunos barridos configurables, después incrementará a la ranura siguiente (15 + 10 = 25MHz) que comienza otra vez hasta que consigue hasta la frecuencia apoyada máxima de 2700MHz

## Resultados esperados

Como se muestra a continuación, la salida en el Serial Monitor incluye la siguiente información:

* Encabezado y versión de la librería IoT
* Un print _New Config_ que indica cuando el módulo envía la configuración actual
* Un par de detalles de impresión sobre el rango del analizador de frecuencia. Muestra la frecuencia de inicio y parada según lo definido por los ajustes predeterminados actuales en el módulo RF. Por simplicidad, este ejemplo no cambia la configuración predeterminada establecida como 1,180 - 1,220 GHz.
* Una gama reconfigurada que reutiliza la misma frecuencia de inicio predeterminada, pero limitada a 10Mhz span para que la exploración sea ahora 1.190 - 1.200MHz.
* Un par de exploraciones en este nuevo rango
* Una gama reconfigurada que reutiliza la última frecuencia de parada y la usa como nueva frecuencia de inicio, por lo que la nueva exploración será de 1.200 a 1210MHz
* Repita este esquema de reconfiguración hasta llegar a 2.700 Mhz y luego comenzar a 15MHz que es la frecuencia más baja soportada.
* Etc.

## Descripción detallada del código fuente

Un par de símbolos #define constantes permite diferentes configuraciones del mismo boceto:

* _SPAN_KHZ: exploración de extensión en MHZ para usar en el código
* _SWEEPS: Número de barridos para cada configuración

La principal diferencia (en código) con el ejemplo más simple es esta nueva cláusula _if en la que terminamos cambiando la configuración usando la función `g_objRF.sendNewConfig (nStartFreqKHZ, nEndFreqKHZ)`:

```C++
        if (bChangeConfig == true)
        {
            //Get configuration from RF module and add to constant defined values
            unsigned long int nStartFreqKHZ = g_objRF.getConfiguration()->getStartKHZ() + _SPAN_KHZ;
            unsigned long int nEndFreqKHZ = nStartFreqKHZ + _SPAN_KHZ;
            if (nEndFreqKHZ > g_objRF.getConfiguration()->getMaxFreqKHZ()) 
            {
                //Frequency limit, reconfigure with minimum value of RF module
                nStartFreqKHZ = g_objRF.getConfiguration()->getMinFreqKHZ();
                nEndFreqKHZ = nStartFreqKHZ + _SPAN_KHZ;
            }
            //Send Command to change RF module configuration
            g_objRF.sendNewConfig(nStartFreqKHZ, nEndFreqKHZ);
        }
```

## Otros cambios

Los simples cambios de código le permitirán hacer que este código funcione de formas muy diferentes y útiles:

* Cambie _SPAN_KHZ a otros valores en un rango válido para satisfacer sus necesidades. Cuanto más ancho sea el span, menor será la resolución pero más rápido se cubrirá el rango completo.
* Cambiar _SWEEPS para reportar más o menos exploraciones de barrido. También puede reemplazar con una variable para permanecer explorando en un rango particular durante más tiempo si no se detecta ninguna señal por encima de cierto umbral, etc.
* Cambiar los rangos de inicio / parada, para que la línea con `si (nEndFreqKHZ> g_objRF.getConfiguration () -> getMaxFreqKHZ ())` cambiaría a algo como `if (nEndFreqKHZ> nMyValue)`. Un ejemplo de cómo escanear sólo el rango de transmisión FM:

>                 if (nEndFreqKHZ > 108000) 
>                 {
>                     //set new start frequency in FM broadcast range
>                     nStartFreqKHZ = 87500;
>                     nEndFreqKHZ = nStartFreqKHZ + _SPAN_KHZ;
>                 }

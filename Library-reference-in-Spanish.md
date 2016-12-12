# Referencia de la librería RF Explorer IoT para Arduino

Version: 1.0.1612.1

## Descripción

Para un uso sencillo y potente de los módulos RF Explorer IoT en Arduino, se ha creado una librería nativa organizada en clases y funciones. El uso en Arduino es muy intuitivo y fácil de utilizar.

Recomendamos el uso de los ejemplos para entender mejor el uso de la librería.

* Ejemplo RFE_IoT_GetPeak
* Ejemplo

La estructura de funcionamiento sigue el mismo sistema que todos los sketch para Arduino: el uso de las funciones estándar `setup()` y `loop()`. 

Tradicionalmente, en `setup()` se realiza la configuración del Arduino, por ejemplo, se dice que pines son de entrada y cuales son de salida. En nuestro caso particular se configura el módulo RF Explorer 3G+ IoT. Por otro lado, el loop es el código que se estará ejecutando continuamente, por ejemplo obtener el máximo de una señal.

Para el caso específico de la librería RF Explorer 3G+ IoT, usando como base el ejemplo RFE_IoT_GetPeak en un Arduino DUE, la estructura del sketch es la siguiente:

* **`setup()`**:
 * Inicializa el Hardware y las comunicaciones UART
 * El módulo MWSUB3G se conecta a 115200bps
 * El Monitor Serial (UART3 secundaria a través del Puerto USB) se configura a 57600bps
 * Se llama la función `requestConfig()` para recibir la configuración del módulo MWSUB3G

* **`loop()`**:
 * Escanea continuamente el espectro de frecuencia para detectar el pico de señal
 * Cada vez que se recibe un escaneo (sweep) el Serial Monitor mostrará el máximo de potencia de la señal así como la frecuencia a la que se encontró dicho máximo

## Descripción del bucle de captura

Probablemente el aspecto mas importante es entender cómo se capturan los datos continuamente desde el módulo analizador RF Explorer 3G+ IoT.

## Class RFExplorer_3GP_IoT

### Funcion `void changeBaudrate(uint32_t nbaudrate)`

| Parámetro | Tipo | Descripción |
|---|---|---|
| Retorno | void | - |
| nbaudrate | uint32_t | Nueva velocidad (bps) para la comunicación asíncrona con la UART. Las velocidades de transmisión disponibles para Arduinos de 8 bit (como Seeeduino) son: 2400, 4800, 9600, 19200, 38400, 57600. Para Arduino DUE (u otros modelos basados en ARM) es posible alcanzar una velocidad de 115200 |

## Documentación:
Para recibir la señal proveniente del microcontrolador, se usó la libreria **_"Serial"_** suministrada por Processing que cuenta con funciones especificas para realizar la comunicación serial entre el microcontrolador y el computador.

El algoritmo creado interpreta los parámetros recibidos y procede a mostrar estos en su lugar correspondiente en la interfaz. Ya que los parámetros obtenidos llegan como un bloque de datos, es necesario decodificar estos.

El protocolo de información utilizado, envía un bloque de datos, en el que se encuentra una cabecera, seguida de pares de bytes correspondientes a cada señal analógica envíada por el microcontrolador. Para la decodificación de este bloque se creó una maquina de estados que comienza a funcionar a partir de que se detecta el inicio de un bloque de datos **_(Estado 1: Cabecera)_**. Luego se guarda el byte siguiente en la variable `con1`, correspondiente a los 8 bits menos significativos del primer dato recibido **_(Estado 2: Byte 1)_**, posteriormente, se guarda el byte siguiente en la variable `con2`, correspondiente a los 8 bits más significativos del primer dato recibido **_(Estado 3: Byte 2 y Decodificación)_**, en este estado como ya se tienen los 2 bytes correspondientes al dato, estos son enviados a la función `int decode(byte con1, byte con2)`, donde se procede a decodificar el protocolo para así obtener el dato recibido para ser usado en la interfaz. Así mismo, en los siguientes estados se realiza el mismo procedimiento explicado hasta que el bloque de datos ha sido decodificado por completo. El código se muestra a continuación:

![Decode Function](https://github.com/japroyectos-2/software/blob/master/Images/CodeWarrior/Decode_Function.PNG)

La interfaz creada cuenta con una brújula, un indicador de velocidad, un termómetro y una alerta de sismos. 

### Brújula:

Se encarga de mostrar la dirección del viento detectado por los sensores de ultrasonido, sea Norte, Sur, Este, Oeste o cualquier combinación entre ellos, se tomó el [algoritmo de un prototipo](https://forum.processing.org/one/topic/artificial-horizon-compass-18-4-2013.html) de brújula ya implementado en Processing y se le hizo el ajuste pertinente para los objetivos del proyecto. 

Este cuenta con las funciones: `void Compass()`, `void CompassPointer()`, `void CircularScale()`, `void showDegreesB()`. Donde las tres primeras se encargan de dibujar la estructura de la brújula y la cuarta de mostrar los valores en grados de la dirección del viento y la velocidad de este.



En este lenguaje de programación, se programa todo el funcionamiento del microcontrolador DEMOQE128. Este es utilizado para generar ráfagas de 8 pulsos PWM, necesarias para el funcionamiento del sensor de ultrasonido (Emisor). Además, el microcontrolador recibe los valores de las señales analógicas que vienen de los bloques de adquisición de los sensores de ultrasonido (Receptor) y del sensor acelerómetro y se realiza la conversión analógico-digital. Esta señal es procesada y codificada con el protocolo de información que se está utilizando para luego ser enviado por vía puerto serial hacia Processing donde se harán los correspondientes ajustes de la señal para posteriormente ser mostrada en la interfaz.

# Documentación:

## Generación de PWM para sensor ultrasonido (Emisor):

Para el correcto funcionamiento de los sensores de ultrasonido (Emisor), fue necesario generar 8 pulsos a una frecuencia de 40 kHz, frecuencia a la que trabajan estos sensores. Los pulsos son generados gracias al microcontrolador y el componente de Processor Expert llamado `PWM`. Cada emisor necesita dos de estos componentes, con el objetivo de aumentar la amplitud de salida de la ráfaga para que el recepetor pueda detectar esta señal de emisión efectivamente. Así, se hizo uso de cuatro PWM's donde el 1 y el 3 se usaron para el Emisor Norte, el 2 y el 4 para el Emisor Sur. La configuración de los componentes PWM utilizados se muestra a continuación:

![PWM_N-S](https://github.com/japroyectos-2/software/blob/master/Images/CodeWarrior/PWM_N-S.png)
![PWM_E-O](https://github.com/japroyectos-2/software/blob/master/Images/CodeWarrior/PWM_E-O.png)

Cada PWM debe entrar en una etapa de espera para que la ráfaga de emisión llegue al sensor de ultrasonido usado como receptor, que es un tiempo aproximado de 758 uSeg, tomando como referencia la velocidad del sonido en 343 m/s. El tiempo de espera para las ráfagas de emisión se situó en 4 mSeg, valor necesario para que tanto la etapa de emisión del sensor Norte, como la del sensor Este no causen conflicto entre ellas.

El tiempo de espera y el tiempo en que se genera o deja de generarse la ráfaga de pulsos de cada emisor, se logró haciendo uso del componente de Processor Expert llamado `TimerInt`, que fue configurado para generar una interrupción cada 200 uS, tal como se muestra a continuación:

![TimerInt](https://github.com/japroyectos-2/software/blob/master/Images/CodeWarrior/TI2_TimerInt.PNG)

En esta interrupción se empleó un contador `countPWM`, encargado de llevar un control de la cantidad de interrupciones generadas al momento de tomar decisiones. Además de una serie de condicionales, que dependiendo del valor del contador se generarán o no ráfagas de pulsos 
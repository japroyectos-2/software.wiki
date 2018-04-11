En este lenguaje de programación, se programa todo el funcionamiento del microcontrolador DEMOQE128. Este es utilizado para generar ráfagas de 8 pulsos PWM, necesarias para el funcionamiento del sensor de ultrasonido (Emisor). Además, el microcontrolador recibe los valores de las señales analógicas que vienen de los bloques de adquisición de los sensores de ultrasonido (Receptor) y del sensor acelerómetro y se realiza la conversión analógico-digital. Esta señal es procesada y codificada con el protocolo de información que se está utilizando para luego ser enviado por vía puerto serial hacia Processing donde se harán los correspondientes ajustes de la señal para posteriormente ser mostrada en la interfaz.

# Documentación:

## Generación de PWM para sensor ultrasonido (Emisor):

Para el correcto funcionamiento de los sensores de ultrasonido (Emisor), fue necesario generar 8 pulsos a una frecuencia de 40 kHz, frecuencia a la que trabajan estos sensores, estos son generados gracias al microcontrolador y el componente de Processor Expert llamado "PWM". Luego de esta ráfaga, el componente debe entrar en una etapa de espera para que la ráfaga de emisión llegue al sensor de ultrasonido usado como receptor. El tiempo de espera para las ráfagas de emisión se situó en 4 mSeg, valor necesario para que tanto la etapa de emisión del sensor Norte, como la del sensor Este no causen conflicto entre ellas. La configuración de los componentes PWM se muestra a continuación.

![PWM_N-S](https://github.com/japroyectos-2/software/blob/master/Images/CodeWarrior/PWM_N-S.png)
![PWM_E-O](https://github.com/japroyectos-2/software/blob/master/Images/CodeWarrior/PWM_E-O.png)

El tiempo de espera se logró

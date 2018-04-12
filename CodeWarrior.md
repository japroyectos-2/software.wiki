En este lenguaje de programación, se programa todo el funcionamiento del microcontrolador DEMOQE128. Este es utilizado para generar ráfagas de 8 pulsos PWM, necesarias para el funcionamiento del sensor de ultrasonido (Emisor). Además, el microcontrolador recibe los valores de las señales analógicas que vienen de los bloques de adquisición de los sensores de ultrasonido (Receptor) y del sensor acelerómetro y se realiza la conversión analógico-digital. Esta señal es procesada y codificada con el protocolo de información que se está utilizando para luego ser enviado por vía puerto serial hacia Processing donde se harán los correspondientes ajustes de la señal para posteriormente ser mostrada en la interfaz.

# Documentación:

## Generación de PWM para sensor ultrasonido (Emisor):

Para el correcto funcionamiento de los sensores de ultrasonido (Emisor), fue necesario generar 8 pulsos a una frecuencia de 40 kHz, frecuencia a la que trabajan estos sensores. Los pulsos son generados gracias al microcontrolador y el componente de Processor Expert llamado `PWM`. Cada emisor necesita dos de estos componentes, con el objetivo de aumentar la amplitud de salida de la ráfaga para que el recepetor pueda detectar esta señal de emisión efectivamente. Así, se hizo uso de cuatro PWM's donde el 1 y el 3 se usaron para el Emisor Norte, el 2 y el 4 para el Emisor Sur. La configuración de los componentes PWM utilizados se muestra a continuación:

![PWM_N-S](https://github.com/japroyectos-2/software/blob/master/Images/CodeWarrior/PWM_N-S.png)
![PWM_E-O](https://github.com/japroyectos-2/software/blob/master/Images/CodeWarrior/PWM_E-O.png)

Cada PWM debe entrar en una etapa de espera para que la ráfaga de emisión llegue al sensor de ultrasonido usado como receptor, que es un tiempo aproximado de 758 uSeg, tomando como referencia la velocidad del sonido en 343 m/s. El tiempo de espera para las ráfagas de emisión se situó en 4 mSeg, valor necesario para que tanto la etapa de emisión del sensor Norte, como la del sensor Este no causen conflicto entre ellas.

El tiempo de espera y el tiempo en que se genera o deja de generarse la ráfaga de pulsos de cada emisor, se logró haciendo uso del componente de Processor Expert llamado `TimerInt`, que fue configurado para generar una interrupción cada 200 uS, tal como se muestra a continuación:

![TimerInt](https://github.com/japroyectos-2/software/blob/master/Images/CodeWarrior/TI2_TimerInt.PNG)

En la interrupción `void TI2_OnInterrupt(void)`, se empleó un contador `countPWM`, encargado de llevar un control de la cantidad de interrupciones generadas al momento de tomar decisiones. Además de una serie de condicionales, que dependiendo del valor del contador se generarán o no ráfagas de pulsos. Si el contador es igual a 1, se activarán los PWM correspondientes al Emisor Norte (PWM1 y PWM3), como un valor de contador son 200 uSeg, esto significa que basta con una interrupción para generar 8 pulsos de 25 uSeg, es decir, en la siguiente interrupción se desactivan los PWM que fueron activados. Luego de 10 interrupciones, es decir, 2 mSeg, se activan los PWM correspondientes al Emisor Este (PWM2 y PWM4) y en la 12va interrupción son desactivados. Este contador es reiniciado en la interrupción 20, es decir, a los 4 mSeg.

A su vez, en esta misma interrupción, se maneja una máquina de estados, es decir, cuando debe cambiar cada estado de la máquina, además de activar el componente `FreeCntr`, componente encargado de medir los tiempos de vuelo de los canales Norte-Sur y Este-Oeste. El código utilizado se muestra a continuación:

``` C
void TI2_OnInterrupt(void)
{
  /* Write your code here ... */
	countPWM++; // Contador de interrupciones.
		
	if(countPWM==1){  // Para activar PWM's Emisor Norte.
		pwm1Error = PWM1_Enable(); 
		pwm3Error = PWM3_Enable();
	}
	if(countPWM==2){ // Para desactivar PWM's Emisor Norte.
		pwm1Error = PWM1_Disable();
		pwm3Error = PWM3_Disable();
		if(dato == esperar){
			FC1_Enable();  // Activar contador para el tiempo de vuelo.
			dato = ultrasonido1; // Cambio de estado de la máquina de estados.
			Bit3_SetVal(); // Se coloca una señal de salida en "1" Para saber donde se hizo el cambio de estados en el Osciloscopio.
		}
	}
	if(countPWM==11){  // Para activar PWM's Emisor Este.
		pwm2Error = PWM2_Enable();
		pwm4Error = PWM4_Enable();
	}
	if(countPWM==12){  // Para desactivar PWM's Emisor Norte.
		pwm2Error = PWM2_Disable();
		pwm4Error = PWM4_Disable();
		if(dato == esperar){
			FC1_Enable(); // Activar contador para el tiempo de vuelo.
			dato = ultrasonido2; // Cambio de estado de la máquina de estados.
			Bit4_SetVal(); // Se coloca una señal de salida en "1" Para saber donde se hizo el cambio de estados en el Osciloscopio.
		}
	}
	if(countPWM==20){ // Reincio de contador y cambio de estado de la máquina de estados.
		if(dato == esperar){
			dato=medir;
		}
		countPWM = 0;
	}		
}
```

además del envío por comunicación serial al Processing, donde este ocurre cada 4 mSeg 
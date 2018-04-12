En este lenguaje de programación, se programa todo el funcionamiento del microcontrolador DEMOQE128. Este es utilizado para generar ráfagas de 8 pulsos PWM, necesarias para el funcionamiento del sensor de ultrasonido (Emisor). Además, el microcontrolador recibe los valores de las señales analógicas que vienen de los bloques de adquisición de los sensores de ultrasonido (Receptor) y del sensor acelerómetro y se realiza la conversión analógico-digital. Esta señal es procesada y codificada con el protocolo de información que se está utilizando para luego ser enviado por vía puerto serial hacia Processing donde se harán los correspondientes ajustes de la señal para posteriormente ser mostrada en la interfaz.

# Documentación:

Los pines utilizados del microcontrolador para el desarrollo de este código, se muestran en el siguiente esquema:

![Pines DEMOQE128](https://github.com/japroyectos-2/software/blob/master/Images/CodeWarrior/Pines%20DEMOQE128.png) 

## Generación de PWM para sensor ultrasonido (Emisor):

Para el correcto funcionamiento de los sensores de ultrasonido (Emisor), fue necesario generar 8 pulsos a una frecuencia de 40 kHz, frecuencia a la que trabajan estos sensores. Los pulsos son generados gracias al microcontrolador y el componente de Processor Expert llamado _**"PWM"**_. Cada emisor necesita dos de estos componentes, con el objetivo de aumentar la amplitud de salida de la ráfaga para que el recepetor pueda detectar esta señal de emisión efectivamente. Así, se hizo uso de cuatro PWM's donde el 1 y el 3 se usaron para el Emisor Norte, el 2 y el 4 para el Emisor Sur, donde cada par de PWM's eran inversos entre sí, es decir, uno se inicia con polaridad "High" y el otro con polaridad "Low". La configuración de los componentes PWM utilizados se muestra a continuación:

![PWM_N-S](https://github.com/japroyectos-2/software/blob/master/Images/CodeWarrior/PWM_N-S.png)
![PWM_E-O](https://github.com/japroyectos-2/software/blob/master/Images/CodeWarrior/PWM_E-O.png)

Cada PWM debe entrar en una etapa de espera para que la ráfaga de emisión llegue al sensor de ultrasonido usado como receptor, que es un tiempo aproximado de 758 uSeg, tomando como referencia la velocidad del sonido en 343 m/s. El tiempo de espera para las ráfagas de emisión se situó en 4 mSeg, valor necesario para que tanto la etapa de emisión del sensor Norte, como la del sensor Este no causen conflicto entre ellas.

El tiempo de espera y el tiempo en que se genera o deja de generarse la ráfaga de pulsos de cada emisor, se logró haciendo uso del componente de Processor Expert llamado _**"TimerInt"**_, que fue configurado para generar una interrupción cada 200 uS, tal como se muestra a continuación:

![TimerInt](https://github.com/japroyectos-2/software/blob/master/Images/CodeWarrior/TI2_TimerInt.PNG)

En la interrupción `void TI2_OnInterrupt(void)`, se empleó un contador `countPWM`, encargado de llevar un control de la cantidad de interrupciones generadas al momento de tomar decisiones. Además de una serie de condicionales, que dependiendo del valor del contador se generarán o no ráfagas de pulsos. Si el contador es igual a 1, se activarán los PWM correspondientes al Emisor Norte (PWM1 y PWM3), como un valor de contador son 200 uSeg, esto significa que basta con una interrupción para generar 8 pulsos de 25 uSeg, es decir, en la siguiente interrupción se desactivan los PWM que fueron activados. Luego de 10 interrupciones, es decir, 2 mSeg, se activan los PWM correspondientes al Emisor Este (PWM2 y PWM4) y en la 12va interrupción son desactivados. Este contador es reiniciado en la interrupción 20, es decir, a los 4 mSeg.

A su vez, en esta misma interrupción, se maneja una máquina de estados, es decir, cuando debe cambiar cada estado de la máquina, además de activar el componente _**"FreeCntr"**_, componente encargado de medir los tiempos de vuelo de los canales Norte-Sur y Este-Oeste. El código utilizado se muestra a continuación:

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

## Máquina de estados:

La máquina de estados utilizada, sigue el diagrama mostrado a continuación.

![Máquina de estados](https://github.com/japroyectos-2/software/blob/master/Images/CodeWarrior/M%C3%A1quina%20de%20estados.png)

Como se dijo anteriormente, los cambios de estados de esta máquina son generados en la interrupción que ocurre cada 200 uSeg, en el tiempo indicado.

* Para el caso **_Esperar_**, es un estado en el que se espera hasta que este cambie para tomar alguna acción especifica, es decir, estaremos en este estado mientras las ráfagas de pulsos son envíadas y ningún dato es enviado a la PC. Además, se colocan en "0" las señales de salida, para indicar que nos encontramos en el estado esperar.

* Para el caso **_Ultrasonido1_** y **_Ultrasonido2_**, en estos estados se calculan los tiempos de vuelo para los canales Norte-Sur y Este-Oeste, la idea en este caso, es encontrar el primer cambio en la señal recibida en el microcontrolador para, en este momento, medir el tiempo de vuelo, tiempo que tardó la onda emitida en llegar al receptor. Para evitar falsos cambios de la señal recibida, se crea una especie de filtro digital, con el que se filtran los pulsos recibidos que tengan un período menor a los esperados. Lo cual se muestra en el CH2 correspondiente al osciloscopio en la siguiente figura:

![Pruebas](https://github.com/japroyectos-2/software/blob/master/Images/CodeWarrior/Pruebas.jpeg)

* Para el caso **_Medir_**, en este estado, se procede a separar los enteros de 16 bits en 2 bytes para el caso de los tiempos de vuelo. Además de recibir el valor proveniente del canal de adquisición del acelerómetro, gracias al componente de Processor Expert llamado _**"ADC"**_ y a este valor recibido se le aplica el protocolo de comunicación. La configuración de este componente se muestra a continuación:

![ADC](https://github.com/japroyectos-2/software/blob/master/Images/CodeWarrior/AD1_ADC.PNG)

Finalmente, los bytes son almacenados en un bloque de datos, que sigue la convención del protocolo de comunicación. Este bloque de datos es enviado a la PC a través de comunicación asíncrona, gracias a la función `AS1_SendBlock()` que nos proporciona el componente de Processor Expert llamado _**"AsynchroSerial"**_, que se configuró de la manera siguiente:

![AsynchroSerial](https://github.com/japroyectos-2/software/blob/master/Images/CodeWarrior/AS1_AsynchroSerial.PNG)

El código utilizado para la máquina de estados:
``` C
  for(;;){
	  
	  switch (dato){  // Máquina de estados.
	    	  		    		
	  	  case esperar:
	  		  Bit3_ClrVal(); // Se coloca una señal de salida en "0" Para saber donde se hizo el cambio de estados en el Osciloscopio.
	  		  Bit4_ClrVal(); // Se coloca una señal de salida en "0" Para saber donde se hizo el cambio de estados en el Osciloscopio.
	  		  break;
	  		  
	  	  case ultrasonido1: // Canal Norte-Sur
	  		  Bit3_ClrVal(); // Se coloca una señal de salida en "0" Para saber donde se hizo el cambio de estados en el Osciloscopio.
	  		  do{  // do while usado para filtrar los falsos positivos en el canal Norte-Sur que se puedan generar debido al ruido.
	  			  while(echo1 == 0){ // while para encontrar el primer "1" de la señal de entrada.
	  				  echo1 = Bit1_GetVal();
	  			  }
	  			  Bit3_SetVal(); // Se coloca una señal de salida en "1" Para saber donde se hizo el cambio de estados en el Osciloscopio.
	  			  FC1_GetCounterValue(&timea); // Se captura el primer tiempo de vuelo.
	  			  while(echo1 == 1){ // while para saber el ancho que tuvo el "1" encontrado en el pasado while y saber si este es un falso positivo o no.
	  				  echo1 = Bit1_GetVal();
	  			  }
	  			  Bit3_ClrVal(); // Se coloca una señal de salida en "0" Para saber donde se hizo el cambio de estados en el Osciloscopio.
	  			  FC1_GetCounterValue(&timeb); // Se captura el segundo tiempo de vuelo.
	  		  }while((timeb-timea)<10);
	  		  time1 = timea; // Se usa el primer tiempo de vuelo obtenido.
	  		  Bit3_SetVal(); // Se coloca una señal de salida en "1" Para saber donde se hizo el cambio de estados en el Osciloscopio.
	  		  echo1 = 0;
	  		  FC1_Disable(); // Se desactiva el componente.
	  		  FC1_Reset(); // Se resetea el componente.
	  		  dato = esperar;
	  		  
	  	  case ultrasonido2: // Canal Este-Oeste
	  		  Bit4_ClrVal(); // Se coloca una señal de salida en "0" Para saber donde se hizo el cambio de estados en el Osciloscopio.
	  		  do{ // do while usado para filtrar los falsos positivos en el canal Este-Oeste que se puedan generar debido al ruido.
	  			  while(echo2 == 0){ // while para encontrar el primer "1" de la señal de entrada.
	  				  echo2 = Bit2_GetVal();
	  			  }
	  			  Bit4_SetVal(); // Se coloca una señal de salida en "1" Para saber donde se hizo el cambio de estados en el Osciloscopio.
	  			  FC1_GetCounterValue(&timea); // Se captura el primer tiempo de vuelo.
	  			  while(echo2 == 1){ // while para saber el ancho que tuvo el "1" encontrado en el pasado while y saber si este es un falso positivo o no.
	  				  echo2 = Bit2_GetVal();
	  			  }
	  			  Bit4_ClrVal(); // Se coloca una señal de salida en "0" Para saber donde se hizo el cambio de estados en el Osciloscopio.
	  			  FC1_GetCounterValue(&timeb); // Se captura el segundo tiempo de vuelo.
	  		  }while((timeb-timea)<100);
	  		  time2=timea; // Se usa el primer tiempo de vuelo obtenido.
	  		  Bit4_SetVal(); // Se coloca una señal de salida en "1" Para saber donde se hizo el cambio de estados en el Osciloscopio.
	  		  echo2 = 0; 
	  		  FC1_Disable(); // Se desactiva el componente.
	  		  FC1_Reset(); // Se resetea el componente.
	  		  dato = esperar;
	  		
	  	  case medir:
	    	  
	  		  // Tiempo de vuelo Norte-Sur. Se separa el entero de 16 bits en 2 bytes.
	  		  ADC1.u16 = time1 & 0x00FF;
	  		  ADC2.u16 = time1 >> 8;
	  		  ADC2.u16 = ADC2.u16 & 0x00FF;
	  		  
	  		  // Tiempo de vuelo Este-Oeste. Se separa el entero de 16 bits en 2 bytes.
	  		  ADC3.u16 = time2 & 0x00FF;
	   		  ADC4.u16 = time2 >> 8;
	   		  ADC4.u16 = ADC4.u16 & 0x00FF;
	   		  
	   		  // Adquiriendo señal de sismo.  Se separa el entero de 16 bits en 2 bytes.
	  	   	  AD1_Measure(TRUE);
	  	  	  AD1_GetValue16(&Aux.u16);
	  	   	  Aux.u16 = Aux.u16 >> 4; // Protocolo de comunicación.
	  	   	  ADC5.u16 = Aux.u16 & 0x7F; // Protocolo de comunicación.
	  		  ADC6.u16 = Aux.u16 >> 7; // Protocolo de comunicación.
	  	 	  ADC6.u16 = ADC6.u16 & 0x1F; // Protocolo de comunicación.
	  		  
	  	 	  // Se llena el arreglo que se enviará.
	  	   	  env[0] = 0xF2;  // Cabecera.
	      	  env[1] = ADC2.u16; // Byte más significativo de tiempo de vuelo 1.
	  		  env[2] = ADC1.u16; // Byte menos significativo de tiempo de vuelo 1.
	  	   	  env[3] = ADC4.u16; // Byte más significativo de tiempo de vuelo 2.
	      	  env[4] = ADC3.u16; // Byte menos significativo de tiempo de vuelo 2.
	  		  env[5] = ADC6.u16; // Byte más significativo de señal de acelerómetro.
	  		  env[6] = ADC5.u16; // Byte menos significativo de señal de acelerómetro.
	  		  
	    	  // Envío de datos por comunicación serial.
	    	  AS1_SendBlock(&env,7,&envioP);    // Mandar valor con protocolo
	    	  dato = esperar;
	    	  		  		  
	      default:
	    	  break;	  		    	
	  }  
  }
```
## Protocolo de comunicación:

El protocolo de comunicación implementado, se basa en un bloque de datos de 7 bytes. El encabezado y los 3 valores envíados. Donde, 

* El primer byte, se refiere al encabezado, denotado por 0xF2, que es usado para reconocer cuando comienza la comunicación.

* El segundo y tercer byte, corresponde al valor del tiempo de vuelo del canal Norte-Sur.

* El cuarto y quinto byte, corresponde al valor del tiempo de vuelo del canal Este-Oeste.

* El sexto y séptimo byte, corresponde a la señal obtenida por el acelerómetro, el cual lleva la codificación del protocolo.

Inicialmente, se realiza un shift a la derecha de 4 bits, debido a que la señal recibida por el ADC tiene un corrimiento hacia la izquierda, teniendo en los 4 bits menos significativos "0". Luego, se toman los 8 bits menos significativos a partir de una máscara y lo resultante es guardado en una variable (este será el byte menos significativo). A partir del valor obtenido al hacer el shifteo de 4bits, este es shifteado 7 bits a la derecha para luego obtener los 8 bits menos significativos de este a través de una máscara y poder ser almacenados en otra variable (este será el byte más significativo). Esta conversión se realiza para poder enviar en solo dos bytes lo correspondiente al valor de un analógico y dos digitales para así disminuir la frecuencia de envío, aunque para nuestro caso no se estén enviando señales digitales a la PC.

### Señales de entrada:

Para recibir en el microcontrolador la señal obtenida por el canal de adquisición del sensor de ultrasonido Receptor, se hizo uso del componente **_BitIO_**, y se configuró como entrada para poder detectar los cambios en la señal, para poder medir los tiempos de vuelo. La configuración utilizada se muestra a continuación:

![Señales de entrada](https://github.com/japroyectos-2/software/blob/master/Images/CodeWarrior/Se%C3%B1ales%20de%20entrada.png)

### Señales de prueba:

Las señales para probar que el filtro digital estuviese funcionando correctamente, se generaron con el usó del componente **_BitIO_**, configurado como salida para así, este ser "1" o "0" en los momentos necesarios, para la comprobación. La configuración utilizada se muestra a continuación:

![Señales de prueba](https://github.com/japroyectos-2/software/blob/master/Images/CodeWarrior/Prueba%20de%20salida.png)

Para descarga del algoritmo empleado en CodeWarrior. [**Click Aquí**](https://github.com/japroyectos-2/software/tree/master/CodeWarrior/EstMeteor/Sources).
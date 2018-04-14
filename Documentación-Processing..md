# Interfaz:

![Interfaz](https://github.com/japroyectos-2/software/blob/master/Images/Processing/Interfaz.PNG)

## Documentación:
Para recibir la señal proveniente del microcontrolador, se usó la libreria **_"Serial"_** suministrada por Processing que cuenta con funciones especificas para realizar la comunicación serial entre el microcontrolador y el computador, se tiene problemas a la hora de recibir el tiempo de vuelo de cada canal, ya que este no es un valor constante y varía más de 100 u Seg entre cada valor, teniendo como consecuencia la no precisión de la brújula a la hora de medir el viento, aunque realizando pruebas para valores fijos, se comprobó que la brújula tiene un correcto funcionamiento.

El algoritmo creado interpreta los parámetros recibidos y procede a mostrar estos en su lugar correspondiente en la interfaz. Ya que los parámetros obtenidos llegan como un bloque de datos, es necesario decodificar estos.

El código en Processing se maneja con el uso de dos funciones `void setup()` y `void draw()`, en la primera se declara el tamaño de la pantalla de la interfaz y se crean las variables para trabajar con la comunicación serial junto al microcontrolador. El código utilizado, se muestra a continuación:

``` Java
void setup()
{
    size(800,650);  // TAMAÑO DE VENTANA GRÁFICA.
    Port = new Serial(this, Serial.list()[0], 115200);
} // setup()
```
En la función ` void draw()` se decide que pintar en la interfaz gráfica, es por esto que aquí se indican los procesos encargados de pintar la interfaz, que se explicarán más adelante en esta wiki. El código utilizado, se muestra a continuación:

``` Java
void draw(){
    
    background(0);
    if(sismo){
      backgroudRed();
    }else
    {
      backgroudBlue();
    }
    fill(255);
    textSize(30);
    text("Estación Meteorológica", 230, 35);    
    thermometer();
    Compass(); 
        
} // draw()
```

El protocolo de información utilizado, envía un bloque de datos, en el que se encuentra una cabecera, seguida de pares de bytes correspondientes a cada señal analógica enviada por el microcontrolador. Para la decodificación de este bloque se usó la función `void serialEvent(Serial Port)`, que funciona como un loop infinito, cada vez que este reciba comunicación serial se va a ejecutar. 

Dentro de esta función se usa un ciclo do-while para localizar la cabecera del bloque de datos, ya que el primer byte que entra no suele ser la cabecera, es por esto que se necesita comprobar. Luego de ser encontrada la cabecera, se guardan el resto de bytes en un arreglo para hacer la conversión de cada uno de ellos a los valores de tiempo de vuelo y amplitud de la señal de entrada. Para la conversión del tiempo de vuelo, se usa una suma de bytes y luego esta es llevada a su equivalente en uSeg para su correcto funcionamiento, donde `buffer1` corresponde al tiempo de vuelo Norte-Sur y `buffer2` al tiempo de vuelo Este-Oeste. También, se realiza un promedio para tener más precisión a la hora de calcular los parámetros requeridos. Luego el 5to y 6to byte obtenido son enviados a la función `int decode(byte con1, byte con2)`, donde se procede a decodificar el protocolo para así obtener el dato recibido del acelerómetro, para ser usado en la interfaz. El código se muestra a continuación:

``` Java
// Loop infinito.
void serialEvent(Serial Port) {
  byte[] in = new byte[6];   // Tamaño del arreglo de bytes de entrada. 
  byte[] dummy = new byte[1];

  do {  // Para obtener la cabecera del bloque de datos.
    Port.readBytes(dummy);
  } while (dummy[0]!=-14);

  Port.readBytes(in);        // Leer paquete de bytes de entrada.

  // Para obtener el tiempo de vuelo Norte-Sur.
  con1 = in[0];   // Se obtiene Byte 1.
  con2 = in[1];   // Se obtiene Byte 2.
  buffer1 = (256*con1)+con2;  // Conversión de valor.
  buffer1 = (buffer1*59/1000)/1000000;  // Ajuste a microsegundos, es decir, algo de la forma 0.000758.

  // Para obtener el tiempo de vuelo Este-Oeste.
  con3 = in[2];   // Se obtiene Byte 3.
  con4 = in[3];   // Se obtiene Byte 4.
  buffer2 = (256*con3)+con4;  // Conversión de valor.
  buffer2 = (buffer2*59/1000)/1000000;  // Ajuste a microsegundos, es decir, algo de la forma 0.000758.

  // Para obtener un promedio de los tiempo de vuelo.
  sumBuffer1 = sumBuffer1+buffer1; // Buffer para obtener promedio del tiempo de vuelo Norte-Sur.
  sumBuffer2 = sumBuffer2+buffer2; // Buffer para obtener promedio del tiempo de vuelo Este-Oeste. 
  countProm++;  // Contador que define cuantos valores de tiempo de vuelo se sumaran para sacar el promedio de estos.
  if (countProm>=30) {  // Si ya se tienen 30 valores de tiempo de vuelo, se calcula el promedio.
    buffer1 = sumBuffer1/30;
    buffer2 = sumBuffer2/30;
    parameters(time, buffer1, buffer2);
    sumBuffer1=0;
    sumBuffer2=0;
    countProm=0;
  }

  // Para obtener el valor del acelerómetro, usando la decodificación del protocolo.
  con5 = in[4];   // Se obtiene Byte 3.
  con6 = in[5];   // Se obtiene Byte 4.
  buffer3 = decode(con5, con6);
  if (buffer3<2300 || buffer3>3000) { // Si el valor de entrada varía de los valores de estado estacionario, se producirá el sismo.
    sismo=true;
  }
}  // serialEvent();
```
``` Java
// Decodificar protocolo.
int decode(byte con1, byte con2){
  int aux1, aux2, aux3, aux4, code;
  
  aux1 = con1 & 0x1F;
  aux2 = con2 << 1;
  aux3 = aux1 << 8;
  aux4 = aux2 & 0x00FF;
  aux4 = aux3 | aux4;
  code = aux4 >> 1;

  return code;
}// decode()
```
En el momento que ya se han recibido los valores de tiempo que llegan del microcontrolador, se llama a la función `void parameters(float tiempo, float tiempo1, float tiempo2)`, donde se realiza el procesamiento de los tiempos recibidos, `float tiempo` se refiere al tiempo de vuelo de referencia, que es la diferencia de tiempo observada en el osciloscopio entre la entrada y la salida de este cuando el sistema se encuentra sin ningún tipo de viento en ninguna dirección, `float tiempo1` se refiere al tiempo de vuelo recibido de los ultrasonidos Norte-Sur y `float tiempo2` se refiere al tiempo de vuelo recibido de los ultrasonidos Este-Oeste. Entre los parámetros que se cálculan en esta función estan: velocidad y dirección del viento, temperatura y velocidad del sonido. El código se muestra a continuación:
``` Java
// Calculo de parámetros.
void parameters(float tiempo, float tiempo1, float tiempo2){
  
  // Para cálculo de la velocidad del viento.
  vx = (distance*(tiempo1-tiempo))/(2*tiempo1*tiempo);
  vy = (distance*(tiempo2-tiempo))/(2*tiempo2*tiempo);
  v = sqrt(pow(vx,2)+pow(vy,2));
  
  // Para cálculo de la dirección del viento.
  if(tiempo1>tiempo && tiempo2<tiempo){  // Tiempo Norte-Sur mayor a la referencia & Tiempo Este-Oeste menor a la referencia.
    angle = ((180*(atan(vy/vx)))/PI) + 180;
  }
  if(tiempo1<tiempo && tiempo2>tiempo){  // Tiempo Norte-Sur menor a la referencia & Tiempo Este-Oeste mayor a la referencia.
    angle = ((180*(atan(vy/vx)))/PI);  
  }
  if(tiempo1>tiempo && tiempo2>tiempo){  // Tiempo Norte-Sur mayor a la referencia & Tiempo Este-Oeste mayor a la referencia.
    angle = ((180*(atan(vy/vx)))/PI) + 180;  
  }
  if(tiempo1<tiempo && tiempo2<tiempo){  // Tiempo Norte-Sur menor a la referencia & Tiempo Este-Oeste menor a la referencia.
    angle = ((180*(atan(vy/vx)))/PI);  
  }
  if(tiempo1>tiempo){                    // Tiempo Norte-Sur mayor a la referencia.
    angle = ((180*(atan(vy/vx)))/PI) + 180;
  }
  if(tiempo1<tiempo){                    // Tiempo Norte-Sur menor a la referencia.
    angle = ((180*(atan(vy/vx)))/PI);
  }else{                                 // Tiempo Este-Oeste mayor a la referencia ó Tiempo Este-Oeste menor a la referencia.
    angle = ((180*(atan(vy/vx)))/PI) + 180;
  }  
  
  // Para el cálculo de la temperatura.
  temperature = (pow((distance*(tiempo1+tiempo))/(40*tiempo1*tiempo),2)) - 273;
  
  // Para el cálculo de la velocidad del sonido.
  sound = (distance*(tiempo1+tiempo))/(2*tiempo1*tiempo);
} // parameters()
```
La interfaz creada cuenta con una brújula junto un indicador de velocidad, un termómetro y una alerta de sismos. 

Además de esta tener un color degradado, de color azul, logrado gracias al código que se muestra a continuación:

``` Java
// Degradado de fondo Azul, para situación normal.
void backgroudBlue()
{
  for (int k=255; k>0; k=k-1) 
  { 
    noStroke(); 
    fill(0, 0, 255-k); 
    ellipse(400, 310, 3.5*k, 3.5*k);
  }
} // backgroudBlue()
```

### Brújula:

Se encarga de mostrar la dirección del viento detectado por los sensores de ultrasonido, sea Norte, Sur, Este, Oeste o cualquier combinación entre ellos, se tomó el [algoritmo de un prototipo](https://forum.processing.org/one/topic/artificial-horizon-compass-18-4-2013.html) de brújula ya implementado en Processing y se le hizo el ajuste pertinente para los objetivos del proyecto. 

Este cuenta con las funciones: `void Compass()`, `void CompassPointer()`, `void CircularScale()` y `void showDegreesB()`. Donde las tres primeras se encargan de pintar la estructura de la brújula en la interfaz y la cuarta de mostrar los valores en grados de la dirección del viento y la velocidad de este. 

Ya que es un código de muchas lineas, se recomienda verlo en el código de Processing, adjunto al final de esta wiki.

La lógica para marcar la dirección del viento en esta brújula, sigue con lo indicado en el siguiente diagrama:

![Dirección del viento](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Direcciones%20del%20viento.JPG)

### Termómetro:

Se encarga de mostrar la temperatura del clima, luego de ser calculada gracias a los valores obtenidos por los sensores. Este cuenta con las funciones: `void thermometer()` y `void ShowDegreesT()`. Donde la primera función se encarga de pintar un termómetro en la interfaz, usando las funciones `rect()` y `ellipse()` que se encuentran disponibles en la [documentación](https://processing.org/reference/) de Processing y la segunda función muestra el valor en grados centígrados que se muestra en el termómetro. El código utilizado se muestra a continuación:
``` Java
// Interfaz del termómetro.
void thermometer()
{
 int i;
 int N = (int)map(temperature,-59,86,380,0);
 
 scale(ThermometerMagnificationFactor); 

 // Relleno de gris
 fill (120,120,120);

 // Creación del termostato.
 rectMode(CORNER);
 rect(680, 60, 70, 392);
 ellipse (715, 500, 120, 120);
  
 // Reservorio de color azul.
 fill(0, 0, 100);
 ellipse (715, 500, 100, 100);
 rect(690,450,50,10); // RELLENO
 
 // Reservorio a llenarse dependiendo de los grados.
 rect(690, 70+N, 50, 380-N);  // PINTA EL VALOR EN GRADOS.
 
 // Lineas de medida. 
 fill(0);
 for(i=1;i<=13;i++){
   rect(700,(i*30+40),40,3); // RELLENO
 }
 
 ShowDegreesT();
}

// Valor a mostrar debajo del termómetro en °C
void ShowDegreesT() 
{ 
  int temperature1=round(temperature); 
  textAlign(CORNER);   
  textSize(21); 
  fill(255); 
  text("Degrees:  "+temperature1+"°C", 650, 575, 500, 60); 
}
```
### Alerta de sismos:

Se encarga de realizar una alerta en la interfaz cuando es detectado un sismo en el sensor acelerómetro, básicamente la interfaz cambia a un color rojo en señal de que ha ocurrido un sismo. El cambio en la interfaz se muestra a continuación:

![Sismo](https://github.com/japroyectos-2/software/blob/master/Images/Processing/Sismo.PNG)

El código para realizar este cambio de color en la interfaz, se muestra a continuación:

``` Java
// Degradado de fondo Rojo, para cuando hay sismo.
void backgroudRed() {
  for (int k=255; k>0; k=k-1) 
  { 
    noStroke(); 
    fill(255-k, 0, 0); 
    ellipse(400, 310, 3.5*k, 3.5*k); 

    fill(255);
    textSize(40);
    text("HA OCURRIDO UN SISMO", 160, 640);

    sismo = false;
  }
} // backgroudRed()
```

### Pruebas:

Para realizar las pruebas de la interfaz, ya que los valores de entrada del microcontrolador no eran constantes a la hora de generar viento en el sistema, se optó por tomar valores fijos en el código para verificar el funcionamiento de la interfaz, entre los resultados obtenidos, se tiene:

* Si se disminuye el tiempo de vuelo en el canal Este-Oeste, es decir, que el viento viene dirección Este, se obtiene:
![Viento Este.](https://github.com/japroyectos-2/software/blob/master/Images/Processing/Viento%20por%20el%20este.PNG)
* Si se disminuye el tiempo de vuelo en el canal Este-Oeste y se disminuye el tiempo de vuelo en el canal Norte-Sur, es decir, que el viento viene dirección Noreste, se obtiene:
![Viento noreste](https://github.com/japroyectos-2/software/blob/master/Images/Processing/Viento%20por%20el%20noreste.PNG)
* Si se aumenta el tiempo de vuelo en el canal Este-Oeste y se aumenta el tiempo de vuelo en el canal Norte-Sur, es decir, que el viento viene dirección Suroeste, se obtiene:
![Viento suroeste](https://github.com/japroyectos-2/software/blob/master/Images/Processing/Viento%20por%20el%20suroeste.PNG)

Para descarga del algoritmo empleado en Processing. [Click aquí](https://github.com/japroyectos-2/software/tree/master/Processing/Interfaz)
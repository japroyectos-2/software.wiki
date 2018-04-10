# Interfaz:

![Interfaz](https://github.com/japroyectos-2/software/blob/master/Images/Processing/Interfaz.PNG)

## Documentación:
Para recibir la señal proveniente del microcontrolador, se usó la libreria **_"Serial"_** suministrada por Processing que cuenta con funciones especificas para realizar la comunicación serial entre el microcontrolador y el computador.

El algoritmo creado interpreta los parámetros recibidos y procede a mostrar estos en su lugar correspondiente en la interfaz. Ya que los parámetros obtenidos llegan como un bloque de datos, es necesario decodificar estos.

El protocolo de información utilizado, envía un bloque de datos, en el que se encuentra una cabecera, seguida de pares de bytes correspondientes a cada señal analógica envíada por el microcontrolador. Para la decodificación de este bloque se usó la función `void serialEvent(Serial Port)`, que funciona como un loop infinito, cada vez que este reciba comunicación serial. Dentro de esta función se encuentra una maquina de estados que comienza a funcionar a partir de que se detecta el inicio de un bloque de datos **_(Estado 1: Cabecera)_**. Luego se guarda el byte siguiente en la variable `con1`, correspondiente a los 8 bits menos significativos del primer dato recibido **_(Estado 2: Byte 1)_**, posteriormente, se guarda el byte siguiente en la variable `con2`, correspondiente a los 8 bits más significativos del primer dato recibido **_(Estado 3: Byte 2 y Decodificación)_**, en este estado como ya se tienen los 2 bytes correspondientes al dato, estos son enviados a la función `int decode(byte con1, byte con2)`, donde se procede a decodificar el protocolo para así obtener el dato recibido para ser usado en la interfaz. Así mismo, en los siguientes estados se realiza el mismo procedimiento explicado hasta que el bloque de datos ha sido decodificado por completo. El código se muestra a continuación:

```
// Loop infinito.
void serialEvent(Serial Port){
  byte[] in = new byte[7];   // Arreglo de bytes de entrada. DEBE SER DE TAMAÑO 5 PARA DOS ANALÓGICOS.
  Port.readBytes(in);        // Leer paquete de bytes de entrada.
  
  for(int i=0;i<3;i++){   // Localizar la cabecera. CAMBIAR A 5 PARA DOS ANALÓGICOS.
    if(in[i] == -14){   // int8 -14 = HEX F2.
      found = true;  // En caso de haber sido encontrada la cabecera.
    } //if() 2
    if(found){
      switch (estado){
        case 1:           // Parados en la cabecera.
          estado = 2;
          break;
        
        case 2:           // Parados en Byte 1 de Analógico 1.
          con1 = in[i];   // Se obtiene Byte 1.
          estado = 3;
          break;
          
        case 3:           // Parados en Byte 2 de Analógico 1.
          con2 = in[i];   // Se obtiene Byte 2.
          buffer1 = (long)(0.059605*(256*con1)+con2);
          //for(j=0;j<30;j++){
          //  bufferAux[j]=
          //}  
          //buffer1=decode(con1,con2);
          //if(buffer1 < 1000 && buffer1<3300){
            print("Tiempo1: ");
            println(buffer1);
          //}
          buf1.append(decode(con1,con2)); // Guardar decodificación de valores en la lista de analógico 1.
          estado = 4;
          break;
          
        case 4:           // Parados en Byte 1 de Analógico 2.
          con3 = in[i];   // Se obtiene Byte 3.
          // decodificar digitales 3 y 4
          estado = 5;
          break;
          
        case 5:           // Parados en Byte 2 de Analógico 2.
          con4 = in[i];   // Se obtiene Byte 4.
          buffer2 = (long)(0.059605*(256*con1)+con2);
          //if(buffer2 > 300 && buffer2<2800){
          //  print("Tiempo2: ");
          //  println(buffer2);
          //}
          buf2.append(decode(con1,con2)); // Guardar decodificación de valores en la lista de analógico 1.
          parameters(time, time1, time2);
          estado = 1;
          break;
          
        case 6:           // Parados en Byte 1 de Analógico 3.
          con5 = in[i];   // Se obtiene Byte 3.
          // decodificar digitales 3 y 4
          estado = 7;
          break;
          
        case 7:           // Parados en Byte 2 de Analógico 3.
          con6 = in[i];   // Se obtiene Byte 4.
          buffer3=decode(con5,con6);
          //if(buffer2 > 300){
          //  print("Tiempo2: ");
          //  println(buffer2);
          //}
          buf3.append(buffer3); // Guardar decodificación de valores en la lista de analógico 3.
          estado = 1;
          break;  
      } // switch()    
    } // if()
```

```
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
La interfaz creada cuenta con una brújula junto un indicador de velocidad, un termómetro y una alerta de sismos. 

### Brújula:

Se encarga de mostrar la dirección del viento detectado por los sensores de ultrasonido, sea Norte, Sur, Este, Oeste o cualquier combinación entre ellos, se tomó el [algoritmo de un prototipo](https://forum.processing.org/one/topic/artificial-horizon-compass-18-4-2013.html) de brújula ya implementado en Processing y se le hizo el ajuste pertinente para los objetivos del proyecto. 

Este cuenta con las funciones: `void Compass()`, `void CompassPointer()`, `void CircularScale()` y `void showDegreesB()`. Donde las tres primeras se encargan de pintar la estructura de la brújula en la interfaz y la cuarta de mostrar los valores en grados de la dirección del viento y la velocidad de este.

### Termómetro:

Se encarga de mostrar la temperatura del clima, luego de ser calculada gracias a los valores obtenidos por los sensores. Este cuenta con las funciones: `void thermometer()` y `void ShowDegreesT()`. Donde la primera función se encarga de pintar un termómetro en la interfaz, usando las funciones `rect()` y `ellipse()` que se encuentran disponibles en la [documentación](https://processing.org/reference/) de Processing y la segunda función muestra el valor en grados centígrados que se muestra en el termómetro. El código utilizado se muestra a continuación:

**IMAGEN 3**

### Alerta de sismos:

Se encarga de realizar una alerta en la interfaz cuando es detectado un sismo en el sensor acelerómetro, básicamente la interfaz cambia a un color rojo en señal de que ha ocurrido un sismo. El cambio en la interfaz se muestra a continuación:

![Sismo](https://github.com/japroyectos-2/software/blob/master/Images/Processing/Sismo.PNG)

Para descarga del algoritmo empleado en Processing. [Click aquí](https://github.com/japroyectos-2/software/tree/master/Processing/Interfaz)
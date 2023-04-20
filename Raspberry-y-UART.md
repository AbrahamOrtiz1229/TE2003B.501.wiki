# Introducción.
En esta sección se podrá observar como es que funciona el puerto UART dentro de la Raspberry, esto debido a que se quiere conectar con un Arduino, pero se quiere evitar la problemática que otorgan las diferencias de voltaje entre los pines. 
Lo que se busca hacer en concreto es mandar 7 mensajes por serial del Arduino para que la Raspberry los pueda leer y poderlos desplegar en la terminal. 

***

# Desarrollo.

### Conexiones.

Laptop con Arduino.

![image](https://user-images.githubusercontent.com/118387807/233501994-7b217f6a-06de-4ea0-9844-2f82e3caaf7c.png)

Arduino con la Raspberry.

![image](https://user-images.githubusercontent.com/118387807/233501804-d94f3610-113e-4f24-8ff6-b26dcefa136f.png)

### Conceptos a saber.

Haciendo un pequeño recordatorio de lo visto en clase, el protocolo de comunicación UART (Universal Asynchronous Transmitter Receiver), es un periférico de hardware que está presente dentro de un microcontrolador, se convierten en forma paralela los datos en serie de 8 bits recibidos del dispositivo periférico.
De la misma manera hay que recordar que el serial se puede trabajar a diferentes baudios y se deben de sincronizar para poder hacer la lectura correctamente, algo que se debe de tomar en cuenta es que primero se debe de programar el Arduino para después poder hacer la lectura de sus datos.

Con lo establecido anteriormente, lo primero que se hizo fue programar el Arduino esto con ayuda del IDE Arduino, lo único que se desea que haga el programa es iniciar el serial y mandar 7 mensajes, habiendo dicho lo anterior, a continuación se muestra la propuesta de código:

[Código para imprimir 7 mensajes en serial.](https://github.com/AbrahamOrtiz1229/TE2003B.501/commit/1ae86f37b3ce46f8cce2452c8121e37c28dcad8a).
 
# Resultados.


# Conclusión.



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

Después de haber programado el Arduino lo que se tiene que hacer es conectar a la Raspberry y leer desde serial en los mismos baudios, después de un análisis se propuso el siguiente código para realizar dicha tarea.

[Código para leer serial y poner en terminal.](https://github.com/AbrahamOrtiz1229/TE2003B.501/blob/main/lecturaTerminal.py).
 
# Resultados.

Como resultado se obtuvieron los mensajes mandados al Arduino desde la PC en la terminal de la Raspberry, se corrió de la siguiente manera.

![image](https://user-images.githubusercontent.com/118387807/233506699-ee273761-aee3-4e52-a2e4-332affdb45b1.png)

Cabe recalcar que el nombre del archivo es uart.py, por lo tanto en esa parte se debe de poner el nombre del archivo que se quiera correr.

# Conclusión.
Lo que se puede observar es que el protocolo de comunicación UART puede ser de gran ayuda en muchos casos, en este caso fue muy útil porque la mayor problemática que se tenía era la diferencia de voltaje, pero con ayuda de los periféricos tanto del Arduino como de la Raspberry fue muy fácil pasar los datos sin ayuda de los pines. De la misma manera se puede observar que muchas veces no sólo existe una posible solución, pero lo importante es pensar en las más que se puedan para poder encontrar la mejor y de esa manera que sea más fácil.




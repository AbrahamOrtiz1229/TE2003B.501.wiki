# **EVIDENCIA. Desarrollo de un sistema embebido de infoentretenimiento**
## INTRODUCCIÓN
El siguiente repositorio contempla el desarrollo a nivel físico (mBot Mega, sensores, teclados y ESP32) y digital (interfaces, bases de datos y códigos para los microcontroladores **Arduino MEGA 2560**, **ESP32** y **Raspberry Pi 4**), destinados al manejo de motores y de movimiento del mBot a través de la transmisión por **MQTT** y **UART2** (Firebase y ESP32 en conjunto) empleando FreeRTOS para el manejo de diferentes tareas con prioridades diferentes para evitar llegar a Deadlocks, lo anterior se complementa una interfaz diseñada para Raspberry Pi 4 (Raspberry y Firebase), encargada también de la reproducción y control de la música (Interfaz con botones Play, Pause, Unpause y Stop) transmitiendo la información de la canción actual a una pantalla OLED 126x64 píxeles (Nombre de la canción, Artista y Álbum).

![image](https://github.com/AbrahamOrtiz1229/TE2003B.501/assets/114626804/65e4684c-88ea-4de6-bf2e-8c5db3c91618)
_Figura 1. Conexiones entre los diferentes sistemas, sensores y periféricos_

A todo lo anterior se le agrega la necesidad de trabajar en diferentes entornos y, con ello, el uso de diferentes lenguajes de programación tal como Phyton (para la Raspberry), C (para el control de motores del Atmega 2560) y algunos elementos de Arduino (para el ESP32).

## DESARROLLO
Partiendo de los requerimientos señalados para esta actividad, a continuación, se redactan los elementos que fueron necesarios para desarrollar el funcionamiento de cada microcontrolador con sus funciones específicas, incluyendo conceptos, necesidades específicas de cada entorno y particularidades presentadas durante su realización, cada una de ellas se aborda por separado para su entendimiento, aunque, en un todo, todas trabajan en conjunto.

### mBot Mega: Desarrollo

Para poder crear el código del mBot se deben entender diferentes conceptos. Lo primero que se debe de entender es programación orientada objetos porque es lo que se usará para detectar los sensores de proximidad y de colisión, esto es porque ya se tiene una carpeta en lenguaje C ya programa para que pueda detectar los sensores de una manera eficiente. De la misma manera lo que se debe de entender claramente es lenguaje C porque es el lenguaje utilizado en este caso. Por último lo que se debe de comprender es FreeRtos porque se ha utilizado para que el robot pueda compartir diferentes tareas con diversas funciones. Algo que se debe de tomar en cuenta para realizar el programa es que son muy importantes los delays que se le ponen a las tareas para que esten coordinadas las tareas entre sí y funcione de manera óptima. De la misma manera hay que tomar en cuenta la comunicación serial. En este caso se ha usado la Uart 2 de la tarjeta por lo tanto se debe de conectar a este puerto el ESP32, si es que se quiere cambiar el serial se deberan de modificar los registros de activación de registro UART.
Al final lo que se quiere del robot es que se mueva depende de lo que se le mande en el UART2 y de la misma manera que mande a serial si es que chocó o detectó algo.

### ESP32: Desarrollo

Para el funcionamiento del ESP32 como el núcleo central para la transmisión y recepción de datos, fue necesario recuperar elementos vistos previamente en el bloque de _Implementación de Internet de las Cosas_, principalmente códigos previamente empleados para el mismo microcontrolador para recuperar y actualizar datos a un base de datos en línea, lo cual nos lleva al primer paso para este elemento. Se puede checar la sección de [como hacer una base de datos.](https://github.com/AbrahamOrtiz1229/TE2003B.501/wiki/Creaci%C3%B3n-base-de-datos).
Ya teniendo la base de datos lo único que se debe de tener en cuenta es que se necesitan las librerias del ESP32 para el correcto funcionamiento de este código. Puedes checar los pasos para [instalar las librerias.](https://github.com/AbrahamOrtiz1229/TE2003B.501/wiki/Descargar-librer%C3%ADas-para-el-ESP32).
Teniendo estos dos aspectos ya solo se tendrá que modifcar el apikey de su respectiva base de datos y los datos de la red a la que se tengan que conectar.
Lo que se quiere al final del esp32 es que lea de la base de datos el movimiento del robot y que lo mando por UART de la misma manera que reciba de uart si es que choco o no el robot y modificar el número de la cancón dependiendo que haya pasado.

### Raspberry Pi 4: Desarrollo

El funcionamiento de la raspberry está compuesto de una aplicación, la cual se conecta con la base de datos para mandar y recibir información de esta con el propósito de generar un control para el mbot, y recibir un número que la aplicación usara para reproducir una canción dentro de la lista descargada. La lista consiste de 100 canciones enumeradas del 1 al 100, de las cuales se pueden reproducir o detener por medio de una interfaz de usuario generada en Python. Se puede ver el codigo en: [Apliación en Raspberry](https://github.com/AbrahamOrtiz1229/TE2003B.501/blob/main/Interfaz_Raspberry/interfaz_raspberry.py)

## RESULTADOS
Contemplando lo anterior en el desarrollo particular para cada uno de los microcontroladores (entendiendo que cada uno de ellos contempla funciones particulares y únicas del sistema, pero que, en conjunto, permiten, a través de la comunicación mediante UART2 y MQTT, funcionar como un solo elemento), con las necesidades de librerías (_FreeRTOS, Pyrebase, eyed3, PyQt5, pygame, adafruit_ssd1306, PIL, busio, serial, etc._) y/o entornos de desarrollo (_AVR, Arduino_), incluyendo sus periféricos (Pantalla OLED, sensores de proximidad, sensores de choque y un teclado matricial), los resultados a los que llegamos con el fin de cumplir con los requisitos de este dispositivo interconectado entre microcontroladores son:

### Ensamblado físico del mBot Mega
A continuación, se muestran algunas fotografías del ensamblado final de componentes que el mBot Mega tuvo que disponer para funcionar adecuadamente, ejecutando así lo solicitado para la actividad, más detalles de las conexiones de GPIO entre microcontroladores y actuadores se relataron previamente en la sección de desarrollo.

![mBot](https://github.com/AbrahamOrtiz1229/TE2003B.501/assets/114626804/154a7449-fc48-4d55-94bc-fb9a69a4432a)
_Figura . Diferentes vistas del mBot_

### Movimiento del robot por FreeRTOS y mBot
**Código desarrollado**

![image](https://github.com/AbrahamOrtiz1229/TE2003B.501/assets/114626804/5c8f31ac-8332-4ccd-bc8e-23c7f75f4190)


Puedes acceder al código completo del mBot Mega descargarlo junto a los elementos necesarios para su funcionamiento (carpeta src) dando clic al siguiente hipervínculo: [FreeRTOS y mBot](https://github.com/AbrahamOrtiz1229/TE2003B.501/tree/d41190750caaee2631169a61b02409208c83828e/FreRTOSBOT).

**Demostración de funcionamiento**

Adjuntamos un fragmento de video donde podemos apreciar el movimiento del mBot en conjunto con la transmisión de datos desde la Raspberry, pasando por el ESP32, hasta el Arduino MEGA.

https://github.com/AbrahamOrtiz1229/TE2003B.501/assets/114626804/b6af3c43-0eb6-4b7b-afa7-e894d9661eea


### Recepción y transmisión de datos por Firebase y ESP32
**Código desarrollado**

![image](https://github.com/AbrahamOrtiz1229/TE2003B.501/assets/114626804/be54aa88-3af5-4b57-872c-56bda359c81b)

Puedes acceder al código completo del ESP32 con Firebase y descargarlo dando clic al siguiente hipervínculo: [ESP32 y Firebase](https://github.com/AbrahamOrtiz1229/TE2003B.501/tree/d41190750caaee2631169a61b02409208c83828e/c%C3%B3digoEsp32)

**Demostración de funcionamiento**

Adjuntamos un fragmento de video donde podemos apreciar la transmisión y recepción de datos por el ESP32 que llegan al Firebase para ser recuperados por los diferentes microcontroladores.

### Reproducción y control del mBot mediante Raspberry 
**Código desarrollado**

https://github.com/AbrahamOrtiz1229/TE2003B.501/assets/114626804/b7ac8468-69e1-4770-964c-fb836caa4609


_Código diseñado_

![image](https://github.com/AbrahamOrtiz1229/TE2003B.501/assets/114626804/66c6b423-ac45-4c34-bd73-24279900f820)


_Ventana, Acceso directo de la interfaz diseñada_

![control_del_robot](https://github.com/AbrahamOrtiz1229/TE2003B.501/assets/114626804/32e75e47-fafa-4e01-b150-64a7aef35976)

_Conexiones de la OLED_

![image](https://github.com/AbrahamOrtiz1229/TE2003B.501/assets/114626804/982e4a02-5f99-4a7c-805a-3245d3711b68)

Para conocer un poco más del protocolo y conexiones con la pantalla OLED, visita la actividad [2. Raspberry y I2C](https://github.com/AbrahamOrtiz1229/TE2003B.501/wiki/2.-Raspberry-y-I2C) en este repositorio.


Puedes acceder al código completo del entorno diseñado para la Raspberry y descargarlo junto a los elementos necesarios para su funcionamiento, dando clic al siguiente hipervínculo: [Interfaz Raspberry](https://github.com/AbrahamOrtiz1229/TE2003B.501/tree/75e0e0eb1f19d7598821c3364d6bdc55661aa05e/juego_raspberry)

**Demostración de funcionamiento**

Adjuntamos un fragmento de video donde podemos apreciar la reproducción de música y el cambio en la OLED.

https://github.com/AbrahamOrtiz1229/TE2003B.501/assets/114626804/1075b780-0f7a-469f-b931-f1e18a9f0fe0



## CONCLUSIÓN
Al combinar componentes físicos como sensores, un teclado matricial, una pantalla OLED y el mBot Mega con microcontroladores como Arduino MEGA 2560, ESP32 y Raspberry Pi 4, hemos adquirido experiencia en el desarrollo de sistemas integrados complejos combinados al ámbito digital donde la comunicación MQTT, UART2 e I2C para establecer comunicación entre microcontroladores y actuadores.
El uso de la librería de FreeRTOS y sus estructuras, tales como tareas y queues para el manejo de las diferentes funciones relacionadas con el manejo y detección de sensores, permite un funcionamiento más pulido, dándole a cada una de ellas un tiempo de lectura que les permite ser consideradas sin que sus valores se pierdan, además, esto permite un mejor manejo de las funciones y/o características propias del dispositivo controlado a distancia.

Así mismo, el uso de Firebase y con ello los elementos abordados en IoT ha sido fundamental para la transmisión y recepción de datos entre dispositivos no conectados mediante cables (y/o con protocolos de comunicación) permitiendo la sincronización entre:
 - el **ESP32**, el receptor principal entre ambos microcontroladores, encargado de transmitir y recibir los valores de movimiento al mBot, además de los valores de sensores y, por tanto, de música para la Raspberry Pi 4, ejecutando las acciones correspondientes a dichos valores o elementos transmitidos o recibidos;...
- el **mBot (Atmega2560)** recupera los valores transmitidos de movimiento enviados por la Raspberry Pi al ESP32 y transmite aquellos detectados por la detección de los sensores (de colisión y de presencia), 
- y la **Raspberry Pi 4**, quien recibe los valores que cambian y reproducen las canciones almacenadas en la SD y transmite los valores de movimiento.

Lo anterior, refuerza lo adquirido en las materias previas a esta y le da nuevas aplicaciones planteadas hasta la fecha.

Adicionalmente, hemos comprendido mejor los protocolos de comunicación y la importancia para comunicarse entre diferentes microcontroladores y periféricos, al igual la creación de interfaces haciendo uso de Python fue algo que resulto interesante.

En resumen, este proyecto nos ha permitido ampliar nuestros conocimientos en el desarrollo físico y digital, brindándonos experiencia práctica en el manejo de componentes, protocolos de comunicación, servicios en la nube y la creación de interfaces interactivas.

![Lateral_mBot](https://github.com/AbrahamOrtiz1229/TE2003B.501/assets/114626804/0b6cc011-753f-4b8e-8fa3-5e851c83e97c)
_Figura X. Vista lateral del mBot con sus componentes (Power bank, ESP32, teclado matricial)_
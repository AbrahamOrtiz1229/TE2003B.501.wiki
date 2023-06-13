# **EVIDENCIA. Desarrollo de un sistema embebido de infoentretenimiento**
## INTRODUCCIÓN
El siguiente repositorio contempla el desarrollo a nivel físico (mBot Mega, sensores, teclados y ESP32) y digital (interfaces, bases de datos y códigos para los microcontroladores Arduino MEGA 2560, ESP32 y Raspberry Pi 4), destinados al manejo de motores y de movimiento del mBot a través de la transmisión por MQTT y UART2 (Firebase y ESP32 en conjunto) empleando FreeRTOS para el manejo de diferentes tareas con prioridades diferentes para evitar llegar a Deadlocks, lo anterior se complementa una interfaz diseñada para Raspberry Pi 4 (Raspberry y Firebase), encargada también de la reproducción y control de la música (Interfaz con botones Play, Pause, Unpause y Stop) transmitiendo la información de la canción actual a una pantalla OLED 126x64 píxeles (Nombre de la canción, Artista y Álbum).

![image](https://github.com/AbrahamOrtiz1229/TE2003B.501/assets/114626804/65e4684c-88ea-4de6-bf2e-8c5db3c91618)
_Figura 1. Conexiones entre los diferentes sistemas, sensores y periféricos_

## DESARROLLO

## RESULTADOS
## CONCLUSIÓN
Al combinar componentes físicos como sensores, un teclado matricial, una pantalla OLED y el mBot Mega con microcontroladores como Arduino MEGA 2560, ESP32 y Raspberry Pi 4, hemos adquirido experiencia en el desarrollo de sistemas integrados complejos combinados al ámbito digital donde la comunicación MQTT, UART2 e I2C para establecer comunicación entre microcontroladores y actuadores.
El uso de la librería de FreeRTOS y sus estructuras tales como tareas y queues para el manejo de las diferentes funciones relacionadas con el manejo y detección de sensores, permite un funcionamiento más pulido sin caer





Además, el uso de Firebase ha sido fundamental para la transmisión de datos y la sincronización entre el ESP32 y Raspberry Pi 4, lo que me ha dado una visión más profunda sobre el uso de servicios en la nube en aplicaciones IoT.

También he adquirido conocimientos en el manejo de la reproducción de música y control mediante una interfaz diseñada para Raspberry Pi 4, que incluye botones para reproducir, pausar, continuar y detener la música. Además, he implementado la visualización de información sobre la canción actual en una pantalla OLED de 126x64 píxeles.

En resumen, este proyecto me ha permitido ampliar mis conocimientos en el desarrollo físico y digital, y me ha brindado experiencia práctica en el manejo de componentes, protocolos de comunicación, servicios en la nube y la creación de interfaces interactivas. Estos aprendizajes me han preparado para abordar proyectos más complejos en el campo de la robótica y la IoT.
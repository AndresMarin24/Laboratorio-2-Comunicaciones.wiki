**Elaborado por Sara María Sánchez Rey, Daniel Rodríguez Cuervo, Andres Juan Marin Contreras & Tatiana Valentina Vargas**

# Marco Teórico
* **Buses de campo:** Este es un tipo de comunicación industrial bidireccional que permite una comunicación multipunto y distribuida, pues antes que existiera el bus de campo se realizaba una conexión del sensor al PCL(Controlador Lógico Programable) y del PLC al actuador, en forma de jerarquías. No obstante, las empresas avanzaron en tecnología y desarrollo y se creo una comunicación local permite que los dispositivos de entrada como sensores, interrupciones y demás se enlacen con los dispositivos de salida como válvulas, lámparas, alarmas, etc. sin importar si son analógicos o digitales.[1]

  Cabe mencionar que el bus de campo utiliza la metodología de maestro esclavo, siendo el maestro quien recolecte las información de los diferentes 
esclavos, la procese y de allí pueda generar alguna acción mediante un actuador esclavo. Gracias a esta metodología del bus de campo se tienen grandes 
ventajas como la disminución de cableado puesto que solo es un cable, dependiendo de la configuración, que llega a la PLC y así puede esta controlar todo, pues esto trae consigo velocidad en la transmisión puesto que es solo un cable de comunicación. Del mismo modo, los buses de campo ofrecen una mayor protección que un cableado normal para las interferencias, evitando la afectación en mediciones analógicas. A continuación se puede observar una imagen que explica bien el bus de campo:

  ![](https://github.com/AndresMarin24/Laboratorio-2-Comunicaciones/blob/main/Imagenes/imagen_2022-08-30_160528766.png)

  Fig 1. Buses de Campo.[1]

* **Protocolo Modbus:** Es un protocolo de comunicación bastante usado en la industria pues consiste en una interacción maestro-esclavo en donde el maestro es solo uno y puede manejar alrededor de 247 esclavos. Esta comunicación entre el maestro y sus esclavos consiste en que el maestro puede tanto leer como escribir datos en sus esclavos pero los esclavos no pueden ofrecer información hasta no tener la orden del maestro para hacerlo.[2]
 
  Además, gracias a que es un comunicación estándar hoy en día se conoce a este protocolo como red Modbus estándar y permite manejar protocolos como RS232, RS485 o incluso RS422, gracias a que es un protocolo que publica abiertamente y esta libre de derechos se volvió estándar y se utiliza bastante para conectar unidades de vigilancia con sistemas de control y adquisición de datos. 

  ![](https://github.com/AndresMarin24/Laboratorio-2-Comunicaciones/blob/main/Imagenes/imagen_2022-08-30_164713670.png)

   Fig 2. Red Modbus.

* **Protocolo Profibus:** Por sus siglas Process Field Bus, es un estándar de red digital de campo abierto que permite establecer una comunicación entre los sensores de campo y el sistema de control, pues esta red busca reducir costes, ganar flexibilidad y rapidez, es por ello que es la red mas utilizada a nivel mundial y cuenta con la base instalada mas grande del mercado. Una cosa a resaltar es que los datos se transmiten en ciclos, permitiendo efectuar una comunicación mas eficiente y rápida que muchas otras, sin embargo, las alarmas, para metro y diagnósticos no se transmiten de forma cíclica sin no que se dan cuando los pide el maestro. Por tanto esta red se utiliza para automatización de procesos. [3]

  ![](https://github.com/AndresMarin24/Laboratorio-2-Comunicaciones/blob/main/Imagenes/imagen_2022-08-30_171534630.png)

   Fig 3. Red Profibus.[3]

* **Comunicación RS-485:** 
* **Comunicación I2C:** 
* **Bluetooth:** 
* **Resistencia Shunt:** 
* **Incertidumbre de medida:** 


# Esquema
![](https://github.com/AndresMarin24/Laboratorio-2-Comunicaciones/blob/main/Imagenes/439bee94-0bba-4e1e-9861-1cbd1a56eec6.jpg)

Fig #. Esquema de conexión.

# Materiales
A continuación se observa una tabla donde se expone el material necesario para la elaboración del laboratorio en donde se expresa cada material y la cantidad del mismo.

![](https://github.com/AndresMarin24/Laboratorio-2-Comunicaciones/blob/main/Imagenes/imagen_2022-08-30_162008971.png)

Fig #. Tabla de materiales

# Propuesta
La  propuesta para el desarrollo de la practica consiste en construir un sistema basado en un microcontrolador maestro y otro esclavo, el primer microcontrolador es una STM32F767ZIT6 al cual se le asigna la tarea de controlar y simular la estabilidad de un avión aplicando pulsos por pwm en los motores, esto para aplicar o restringir más corriente haciendo uso para ello de un sensor de giro o aceleración (MPU6050) comunicado por I2C, al circuito de los motores se le incorpora una resistencia de bajo homenaje con el fin de leer su voltaje de salida y de esa forma calcular la corriente que fluye por ella (voltaje leído por ADC); El dato tomado y codificado de corriente será enviado por medio de dos módulos de RS485 configurados maestro esclavo, dicha lectura será transmitida y visualizada por un display o lcd 2x16 comunicado a I2C, esta lectura será disponible según la señal recibida por un módulo Bluetooth (HC-05) conectado al microcontrolador maestro y dirigida por una interfaz.

![](https://github.com/AndresMarin24/Laboratorio-2-Comunicaciones/blob/main/Imagenes/Propuesta.png)

Fig #. Propuesta elaborada con acelerómetro, motores y STM32F767zi.

# Referencias 
[1] "Qué es un Bus de Campo y para qué sirve". aula21 | Formación para la Industria. https://www.cursosaula21.com/que-es-un-bus-de-campo/

[2] "Modbus: Qué es y cómo funciona | Comunicaciones Industriales". aula21 | Formación para la Industria. https://www.cursosaula21.com/modbus-que-es-y-como-funciona/

[3] "PROFIBUS: Qué es, cómo funciona y tipos | Comunicaciones Industriales". aula21 | Formación para la Industria. https://www.cursosaula21.com/que-es-profibus/


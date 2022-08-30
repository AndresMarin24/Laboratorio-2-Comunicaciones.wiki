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

* **Comunicación RS-485:** Es un estándar de la capa física según el modelo OSI definido como un sistema de comunicación en bus diferencial multipunto, pues esto consiste en que posee canales A y B que realizan un diferencial de voltaje y permiten tener resistencia ante perturbaciones puesto que al entrar una perturbación afecta a ambos canales por igual manteniendo la proporción de la señal. Además, esta comunicación es ideal para transmitir en velocidades medianas sobre largas distancias gracias a su función half-duplex.[4]

  ![](https://github.com/AndresMarin24/Laboratorio-2-Comunicaciones/blob/main/Imagenes/imagen_2022-08-30_173656689.png)

   Fig 4. Comunicación RS485.

* **Comunicación I2C:** Consiste en un protocolo bastante utilizado para la comunicación con sensores digitales, pues esto se debe a que este protocolo se da por medio de dos hilos a los cuales se conectan diversos dispositivos, teniendo en cuenta que algunos de ellos serán maestros y otro esclavos, por tanto, para reconocer que posición tiene cada dispositivo en la jerarquía y saber a quien se dirige el maestro se utiliza un sistema de direcciones, de manera que el maestro nombra esa dirección y dice al esclavo si desea leer o enviar datos. Cabe destacar que los dos hilos hacen referencia a los pines SDA y SDL de cada componente manejado por I2C, además se utiliza una velocidad máxima de 100 kbps.[5] A continuación se muestra su conexión:

    ![image](https://user-images.githubusercontent.com/111038652/187557773-20a93262-e9b9-4023-a3c4-ada192dd0fb9.png)

     Fig 5. Comunicación I2C.[5]

* **Bluetooth:** Es una frecuencia de radio de disponibilidad universal que conecta entre sí los dispositivos habilitados situados a una distancia de hasta 10 metros. Permite conectar un ordenador portátil o un dispositivo de bolsillo con otros ordenadores portátiles, teléfonos, cámaras,
etc. Este módulo permite conectar de forma rápida con velocidades de hasta 780 kbps, permitiendo realizar tareas de inmediato cómo imprimir un documento, sin la necesidad de cables. Para este laboratorio se hace uso del módulo bluetooth HC-06 y el HC-05, que permite conectar diferentes dispositivos de forma inalámbrica, dándose entre dos dispositivos, uno es el esclavo y el otro el maestro. A nivel general, el bluetooth tiene como principales ventajas las de facilitar las comunicaciones entre equipos móviles, eliminar los cables y conectores entre éstos, y ofrecer la posibilidad de crear pequeñas redes
inalámbricas y facilitar la sincronización de datos entre equipos personales.[6]

   ![image](https://user-images.githubusercontent.com/111038652/187558802-690f4ad2-64e8-4c1c-90bc-0a8dd11323d0.png)
 
   Fig 6. Bluetooth.[5]

* **Resistencia Shunt:** Son resistencias bastante pequeñas, por lo general menores a 1 Ω, y se utilizan esencialmente para medir corriente en lugares donde es difícil acceder o no se puede meter el amperímetro, por ello se utiliza esta resistencia y se mide el voltaje en la misma de manera que por ley de ohm se puede obtener la corriente que fluye por allí.[7] A continuación se muestra una esquemático con resistencia shunt.

  ![](https://github.com/AndresMarin24/Laboratorio-2-Comunicaciones/blob/main/Imagenes/imagen_2022-08-30_182700562.png)

   Fig 7. Circuito con resistencia shunt.

  La figura 7 muestra la configuración para aplicar el método de la resistencia de shunt, se analiza que la señal de entrada se transmite al osciloscopio por un cable coaxial, entonces, teniendo en cuenta que el elemento es puramente resistivo, se debe de tener en cuenta que la caída de tensión que se presenta es simplemente la siguiente relación lineal dada por la ley de ohm:

  𝑣𝑚(𝑡) = 𝑅𝑚 * 𝑖(𝑡)

  Este modelo es una aproximación de una resistencia Shunt, con la condición de que este comportamiento se da para mediciones en donde la corriente se da con baja frecuencia. Los valores de estas resistencias, como se mencionaba anteriormente, se encuentran típicamente entre los 0.1 y 100mΩ, y dicho valor
se encuentra explícito por la cantidad de disipación de calor.[8]

* **Incertidumbre de medida:** Es un parámetro de evaluación indispensable para la toma de datos, pues este parámetro asociado a la medición ayuda a determinar la dispersión de los valores tomados, esto se puede ver sujeto al ejercicio del mensurando puesto que los instrumentos de medición traen consigo un error. Pues en otras palabras la incertidumbre es el intervalo de valores donde se encuentra el valor real de la medida realizada.[9]

   ![](https://github.com/AndresMarin24/Laboratorio-2-Comunicaciones/blob/main/Imagenes/imagen_2022-08-30_184425491.png)

   Fig 8. Incertidumbre de medida.

# Esquema
![](https://github.com/AndresMarin24/Laboratorio-2-Comunicaciones/blob/main/Imagenes/439bee94-0bba-4e1e-9861-1cbd1a56eec6.jpg)

Fig 9. Esquema de conexión.

# Materiales
A continuación se observa una tabla donde se expone el material necesario para la elaboración del laboratorio en donde se expresa cada material y la cantidad del mismo.

![](https://github.com/AndresMarin24/Laboratorio-2-Comunicaciones/blob/main/Imagenes/imagen_2022-08-30_162008971.png)

Fig 10. Tabla de materiales

# Propuesta
La  propuesta para el desarrollo de la practica consiste en construir un sistema basado en un microcontrolador maestro y otro esclavo, el primer microcontrolador es una STM32F767ZIT6 al cual se le asigna la tarea de controlar y simular la estabilidad de un avión aplicando pulsos por pwm en los motores, esto para aplicar o restringir más corriente haciendo uso para ello de un sensor de giro o aceleración (MPU6050) comunicado por I2C, al circuito de los motores se le incorpora una resistencia de bajo ohmeaje con el fin de leer su voltaje de salida y de esa forma calcular la corriente que fluye por ella (voltaje leído por ADC); El dato tomado y codificado de corriente será enviado por medio de dos módulos de RS485 configurados maestro esclavo, dicha lectura será transmitida y visualizada por un display o lcd 2x16 comunicado a I2C, esta lectura será disponible según la señal recibida por un módulo Bluetooth (HC-05) conectado al microcontrolador maestro y dirigida por una interfaz.

![](https://github.com/AndresMarin24/Laboratorio-2-Comunicaciones/blob/main/Imagenes/Propuesta.png)

Fig 11. Propuesta elaborada con acelerómetro, motores y STM32F767zi.

# Referencias 
[1] "Qué es un Bus de Campo y para qué sirve". aula21 | Formación para la Industria. https://www.cursosaula21.com/que-es-un-bus-de-campo/

[2] "Modbus: Qué es y cómo funciona | Comunicaciones Industriales". aula21 | Formación para la Industria. https://www.cursosaula21.com/modbus-que-es-y-como-funciona/

[3] "PROFIBUS: Qué es, cómo funciona y tipos | Comunicaciones Industriales". aula21 | Formación para la Industria. https://www.cursosaula21.com/que-es-profibus/

[4] "Comunicación RS485 con Arduino". Naylamp Mechatronics - Perú. https://naylampmechatronics.com/blog/37_comunicacion-rs485-con-arduino.html

[5] "▷ Comunicación I2C PIC Explicación Fácil". Control Automático Educación. https://controlautomaticoeducacion.com/microcontroladores-pic/comunicacion-i2c/

[6] A. Garcia Vargas. "https://repository.uaeh.edu.mx/bitstream/bitstream/handle/123456789/10725/Bluetooth.pdf?sequence=1&isAllowed=y#:~:text=Bluetooth". Repositorio Académico Digital. https://repository.uaeh.edu.mx/bitstream/bitstream/handle/123456789/10725/Bluetooth.pdf?sequence=1&amp;isAllowed=y#:~:text=Bluetooth

[7] "Resistencia Shunt | PVEducation". PVEducation. [https://www.pveducation.org/es/fotovoltaica/4-operación-de-célula-solar/resistencia-shunt](https://www.pveducation.org/es/fotovoltaica/4-operaci%C3%B3n-de-c%C3%A9lula-solar/resistencia-shunt)

[8] Tovar, A., & Estepa, J. (2022). Diseño y construcción de una resistencia shunt tubular de hast 20[KA ] para un generador de impulsos de corriente 8/20 (1.ª ed.).

[9] CandelTec. "La importancia de conocer la incertidumbre de una medida". CandelTec. [https://www.candeltec.es/la-importancia-de-conocer-la-incertidumbre-de-una-medida#:~:text=La%20incertidumbre%20de%20una%20medida%20se%20define%20como%20el%20parámetro,de%20valores%20en%20donde%20existe](https://www.candeltec.es/la-importancia-de-conocer-la-incertidumbre-de-una-medida#:~:text=La%20incertidumbre%20de%20una%20medida%20se%20define%20como%20el%20par%C3%A1metro,de%20valores%20en%20donde%20existe)



# P4FollowLine
**Equipo:** PC (ID: 2)  
**Integrantes:** Adrián Perez Paredes y Paula Remartínez García

El objetivo de esta práctica es el desarrollo de un robot sigue líneas capaz de recorrer un circuito cerrado, detectar obstáculos en su trayectoria, recuperación en caso de pérdida de línea y mandar en tiempo real a un servidor remoto mediante el protocolo MQTT.

Para que el WiFi no interfiera en la velocidad de respuesta del robot, se utilizan dos microcontroladores:

* **Arduino UNO :** Encargado de la lectura de los sensores infrarrojos de línea y del sensor de ultrasonidos, el cálculo del algoritmo de control de dirección y velocidad de los motores, y la gestión de los estados de navegación.
* **ESP32 :** Encargado de gestionar la autenticación y conexión WiFi (eduroam), mantener la sesión activa con el broker MQTT y traducir los eventos recibidos por puerto serie desde el Arduino a mensajes en formato JSON.

### ESP32
* **Conexión WiFi y MQTT (WiFi.h y Adafruit_MQTT):** Se encargan de conectar el ESP32 a *eduroam* (usando nuestro correo y contraseña de la universidad mediante WPA2_AUTH_PEAP) y de enviar los datos por MQTT al servidor 193.147.79.117 (puerto 21883), publicando siempre en el topic /SETR/2026/2/.
* **Puertos Serie (Serial y Serial2):** Usamos dos puertos serie a 9600 baudios. El Serial normal lo dejamos para ver mensajes de depuración por el cable USB en el ordenador, y Serial2 (conectado en los pines 33 RX y 4 TX) es el que usamos para hablar directamente con el Arduino UNO.
* **Control de tiempos (start, endTime, ping, lastTime):** Registran los milisegundos del sistema (millis()) desde el inicio de la vuelta para calcular el tiempo total de recorrido y mandar los mensajes cada 4 segundos de PING.
* **Banderas de estado (finish, line, distances):**
  * finish: Evita el envío duplicado de eventos END_LAP o de paquetes PING una vez que el robot ha llegado al final.
  * line: Garantizar que el evento LINE_FOUND solo se publique si anteriormente se había registrado una pérdida de línea (line == false).
  * distances: Implementa una máquina de estados de dos pasos para asociar un valor numérico de distancia a un obstáculo.
* **Buffer (sendBuff):** Objeto String que acumula los caracteres entrantes del puerto serie.

#### setup()
Al encender el robot, el ESP32 ejecuta :
1. Inicializa ambos puertos serie y limpia cualquier configuración WiFi anterior (WiFi.disconnect(true)).
2. Inicia la conexión con *eduroam* y espera hasta obtener una dirección IP válida.
3. Establece la conexión con MQTT (mqtt.connect()).
4. **Sincronización de salida:** Publica START_LAP, inicializa los cronómetros (start y ping), envía el primer mensaje PING en t = 0 y manda la orden "STARTLAP" por Serial2 para que el Arduino UNO empiece a moverse.

#### loop()
El bucle principal funciona de forma asíncrona y no bloqueante, en cada iteración:
1. **Supervisión de conexión MQTT:** Comprueba mqtt.connected() en cada ciclo; si la conexión se cae, fuerza una reconexión automática antes de procesar nuevos datos.
2. **Decodificación no bloqueante del puerto serie:** Lee un único carácter por iteración (Serial2.read()) y lo guarda en sendBuff. Al detectar el salto de línea ('\n'), limpia espacios (trim()) y traduce el comando recibido a su mensaje JSON.
3. **PING:** Mediante comparación de tiempos (millis() - ping >= 4000), publica cada 4 segundos los milisegundos transcurridos desde start, permitiendo al servidor saber que el robot sigue activo.

### Protocolo de Comunicación Serie (UART - MQTT)
La comunicación entre ambos microcontroladores se basa en mensajes de texto plano terminados en salto de línea. Para la detección de obstáculos usamos una transacción en dos pasos mediante el flag distances al recibir "OBSTACLE", el ESP32 sabe que la siguiente línea que llegue será el valor numérico de distancia en centímetros.

| Dirección | Mensaje Serie | Acción MQTT Asociada | Descripción |
| :--- | :--- | :--- | :--- |
| ESP32 -> Arduino  | STARTLAP | START_LAP | Orden de arranque enviada tras validar conexión WiFi y MQTT. |
| Arduino -> ESP32 | OBSTACLE + <dist> | OBSTACLE_DETECTED |  obstaculo detectado + valor numérico en cm en la siguiente línea. |
| Arduino -> ESP32 | LOST | LINE_LOST | Pérdida de línea. |
| Arduino -> ESP32 | INIT_SEARCH | INIT_LINE_SEARCH | Indica el inicio de recuperación de trayectoria. |
| Arduino -> ESP32 | STOP_LINE_SEARCH | STOP_LINE_SEARCH | Indica el final de búsqueda. |
| Arduino -> ESP32 | LINE_FOUND | LINE_FOUND | Solo se publica si line == false, linea encontrada. |
| Arduino -> ESP32 | END | END_LAP | Detiene el cronómetro y manda el tiempo total de la vuelta. |

## Controlador PID

Para controlar el funcionamiento del robot utilizamos un Arduino UNO, encargado de leer los sensores, ejecutar el algoritmo de control PID, gestionar los motores y detectar obstáculos mediante ultrasonidos. Para organizar las diferentes tareas y evitar que unas interfieran en el funcionamiento de otras, utilizamos FreeRTOS.

### Arduino UNO

* **Sensores infrarrojos (PIN_ITR20001_LEFT, PIN_ITR20001_MIDDLE y PIN_ITR20001_RIGHT):** Utilizamos tres sensores situados en la parte delantera del robot para detectar la posición de la línea. Sus lecturas analógicas nos permiten calcular el error respecto al centro de la trayectoria.
* **Sensor de ultrasonidos (TRIG_PIN y ECHO_PIN):** Lo utilizamos para medir la distancia hasta posibles obstáculos. Cuando detectamos un objeto a menos de 10 cm, detenemos el robot.
* **Motores (PIN_Motor_AIN_1, PIN_Motor_PWMA, PIN_Motor_BIN_1 y PIN_Motor_PWMB):** Controlamos las dos ruedas del robot mediante señales digitales para establecer el sentido de giro y PWM para regular la velocidad.
* **LED RGB (FastLED):** Lo utilizamos para indicar visualmente el estado del seguimiento de línea. Lo iluminamos en verde cuando detectamos la línea y en rojo cuando la perdemos.
* **Comunicación serie (Serial):** La utilizamos para recibir la orden de inicio desde el ESP32 y enviar los diferentes eventos que posteriormente serán comunicados mediante MQTT.

### Variables principales

* **Parámetros del controlador (UMBRAL, Speed_BASE y Speed_MIN):** Definimos el umbral de detección de los sensores infrarrojos, la velocidad habitual del robot y la velocidad mínima permitida para los motores.
* **Constantes PID (KP, KI, KD):** Establecemos la influencia de las acciones proporcional, integral y derivativa sobre la corrección de trayectoria.
* **Variables del PID (LastError, integral y Anty_strong_derivative):** Almacenamos el error anterior, el error acumulado y la derivada filtrada, respectivamente.
* **Variables de recuperación (LostLine, LostLineTime y dir_Last_error):** Las utilizamos para detectar cuándo perdemos la línea, registrar el instante en el que sucede y recordar hacia qué dirección debe girar el robot para recuperarla.
* **Variable de obstáculos (Obstacule):** La utilizamos para indicar si hemos detectado un obstáculo. Se declara como volatile porque la modificamos desde una tarea y la consultamos desde otra.
* **Variables de tiempo (Init_time y End_time):** Las utilizamos para registrar los instantes necesarios para controlar el inicio y la detención del robot.

### Funciones principales

#### ControlMotors(), LeftMotor() y RightMotor()

Utilizamos estas funciones para controlar independientemente las dos ruedas del Coche. Reciben una velocidad comprendida entre -255 y 255, utilizando el signo para determinar el sentido de giro y el valor absoluto para establecer la velocidad mediante PWM.

Con ControlMotors() podemos enviar simultáneamente las velocidades de ambas ruedas y detener completamente el robot cuando las dos reciben un valor de cero.

#### CalculateError()

Con esta función recibimos las lecturas de los tres sensores infrarrojos y las comparamos con el umbral establecido (600).

En función de qué sensores detecten la línea, devolvemos un error que representa la desviación del robot respecto a la trayectoria:

* Sensor central: error 0.
* Sensor central y derecho: error negativo.
* Sensor derecho: error negativo de mayor magnitud.
* Sensor central e izquierdo: error positivo.
* Sensor izquierdo: error positivo de mayor magnitud.
* Ningún sensor detecta la línea: devolvemos -100, indicando que hemos perdido la trayectoria.

De esta manera, conseguimos que el controlador conozca tanto la dirección como la magnitud de la desviación.

#### controlPID()

Utilizamos esta función para corregir la trayectoria del robot mediante un controlador PID.

1. **Cálculo del tiempo:** Utilizamos millis() para calcular el intervalo transcurrido desde la última ejecución del controlador. Si es la primera ejecución o han pasado más de 50 ms, reiniciamos la integral y actualizamos el error anterior.
2. **Acción proporcional:** Calculamos esta acción a partir del error actual y utilizamos KP para determinar la intensidad de la corrección.
3. **Acción integral:** Acumulamos el error a lo largo del tiempo y lo limitamos mediante Integral_limit para evitar acumulaciones excesivas. Reiniciamos este valor cuando el robot está centrado o cambia de lado respecto a la línea.
4. **Acción derivativa:** Calculamos la variación del error respecto al tiempo. Para evitar correcciones demasiado bruscas, aplicamos un filtro que combina un 60 % de la derivada actual con un 40 % de la anterior.
5. **Cálculo de velocidades:** Combinamos las tres acciones mediante la expresión PID y obtenemos las velocidades de las dos ruedas, restando la corrección a una y sumándola a la otra.

Además, implementamos una velocidad dinámica: cuando el error es elevado, reducimos la velocidad base para facilitar los giros. Finalmente, aplicamos una velocidad mínima a los motores para evitar que el robot se mueva demasiado despacio.

#### RecuperateLine()

Utilizamos esta función cuando ninguno de los sensores detecta la línea.

Para recuperar la trayectoria, recordamos la última dirección en la que se encontraba la línea y realizamos un giro sobre nosotros mismos. Para ello, una rueda gira  en direccion opuesta para un giro mas rapido, y para que no pierda tanta velocidad, la que gira hacia atras, gira mas lento que la que gira hacia delante, basandonos en la velocidad minima para poder ajustarlo facilmente.

Mantenemos la búsqueda durante un máximo de 5 segundos. Si transcurre ese tiempo sin encontrar la línea, detenemos el robot.

#### Ultrasound()

Utilizamos esta función para realizar las mediciones del sensor de ultrasonidos.

Enviamos un pulso de 10 microsegundos por el pin TRIG y medimos el tiempo que tarda en regresar el eco mediante pulseIn(). Establecemos un tiempo máximo de espera de 4000 microsegundos para evitar bloqueos prolongados.

La distancia la calculamos dividiendo la duración del pulso entre 58. Si obtenemos una distancia inferior o igual a 10 cm, activamos la variable Obstacule y reiniciamos la integral del PID. Si no detectamos ningún obstáculo, permitimos continuar con el seguimiento de línea. Es 10 cm en vez de 8, aunque 8 sea el máximo, porque necesita una pequeña distancia de frenado.

### Tareas FreeRTOS

Para organizar el funcionamiento del robot utilizamos dos tareas independientes:

* **FollowLineTask:** Es nuestra tarea principal y tiene prioridad 2. Se encarga de leer los tres sensores infrarrojos, calcular el error, ejecutar el controlador PID y gestionar la recuperación de línea. También comprueba continuamente si hemos detectado algún obstáculo.
* **UltrasaoundTask:** Tiene prioridad 1 y se encarga exclusivamente de realizar las mediciones del sensor de ultrasonidos. La ejecutamos cada 3 ticks y actualizamos la variable compartida Obstacule.

De esta manera, separamos la lectura del sensor de distancia del control de movimiento, permitiendo que el robot siga procesando la trayectoria mientras realizamos las mediciones.

### setup()

Al encender el robot, realizamos las siguientes operaciones:

1. Inicializamos la comunicación serie a 9600 baudios.
2. Configuramos los pines de los sensores infrarrojos, motores y ultrasonidos.
3. Inicializamos el LED RGB mediante FastLED y establecemos su brillo.
4. Detenemos los motores para garantizar que el robot permanezca parado durante la inicialización.
5. Esperamos a recibir por el puerto serie la cadena STARTLAP, enviada desde el ESP32 cuando la conexión con el servidor está preparada.
6. Una vez recibida la orden, creamos las dos tareas de FreeRTOS (FollowLineTask y UltrasaoundTask) e inicializamos el tiempo de comienzo.

### loop()

Mantenemos el bucle principal vacío, ya que gestionamos todo el funcionamiento del robot mediante las tareas de FreeRTOS.

### Gestión de eventos y comunicación serie (UART - MQTT)

Para comunicar el Arduino con el ESP32 utilizamos mensajes de texto terminados en salto de línea. Mediante estos mensajes informamos del estado del robot y de las incidencias que se producen durante el recorrido.
Para la detección de obstáculos distances al recibir "OBSTACLE", el ESP32 sabe que la siguiente línea que llegue será el valor numérico de distancia en centímetros.

| Dirección | Mensaje Serie | Descripción |
| :--- | :--- | :--- |
| ESP32 -> Arduino | STARTLAP | Recibimos la orden de inicio del recorrido. |
| Arduino -> ESP32 | LOST | Indicamos que hemos perdido la línea. |
| Arduino -> ESP32 | INIT_SEARCH | Indicamos el comienzo del proceso de recuperación. |
| Arduino -> ESP32 | STOP_LINE_SEARCH | Indicamos que ha finalizado el proceso de búsqueda. |
| Arduino -> ESP32 | LINE_FOUND | Indicamos que hemos recuperado la línea. |
| Arduino -> ESP32 | OBSTACLE + distancia | Comunicamos la detección de un obstáculo y su distancia en centímetros, enviada en la siguiente línea. |
| Arduino -> ESP32 | END | Indicamos la finalización del recorrido debido a la detección de un obstáculo. |

Para evitar enviar continuamente el mismo evento, utilizamos diferentes variables de control (norepetitionsled, norepetitionsmsj y norepetitionstemp), que nos permiten comunicar cada cambio de estado una única vez.

De esta forma, nos encargamos de toda la navegación y el control físico del robot desde el Arduino, mientras que el ESP32 gestiona de manera independiente la comunicación inalámbrica con el servidor.

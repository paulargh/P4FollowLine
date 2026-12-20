# P4FollowLine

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

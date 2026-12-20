# P4FollowLine

Para controlar el funcionamiento del robot utilizamos un Arduino UNO, encargado de leer los sensores, ejecutar el algoritmo de control PID, gestionar los motores y detectar obstáculos mediante ultrasonidos. Para organizar las diferentes tareas y evitar que unas interfieran en el funcionamiento de otras, utilizamos FreeRTOS.

### Arduino UNO

* **Sensores infrarrojos (PIN_ITR20001_LEFT, PIN_ITR20001_MIDDLE y PIN_ITR20001_RIGHT):** Utilizamos tres sensores situados en la parte delantera del robot para detectar la posición de la línea. Sus lecturas analógicas nos permiten calcular el error respecto al centro de la trayectoria.
* **Sensor de ultrasonidos (TRIG_PIN y ECHO_PIN):** Lo utilizamos para medir la distancia hasta posibles obstáculos. Cuando detectamos un objeto a menos de 10 cm, detenemos el robot.
* **Motores (PIN_Motor_AIN_1, PIN_Motor_PWMA, PIN_Motor_BIN_1 y PIN_Motor_PWMB):** Controlamos las dos ruedas del robot mediante señales digitales para establecer el sentido de giro y PWM para regular la velocidad.
* **LED RGB (FastLED):** Lo utilizamos para indicar visualmente el estado del seguimiento de línea. Lo iluminamos en verde cuando detectamos la línea y en rojo cuando la perdemos.
* **Comunicación serie (Serial):** La utilizamos para recibir la orden de inicio desde el ESP32 y enviar los diferentes eventos que posteriormente serán comunicados mediante MQTT.


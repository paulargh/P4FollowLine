# P4FollowLine
**Equipo:** PC (ID: 2)  
**Integrantes:** Adrián Perez Paredes y Paula Remartínez García

El objetivo de esta práctica es el desarrollo de un robot siguelíneas capaz de recorrer un circuito cerrado, detectar obstáculos en su trayectoria, recuperación en caso de pérdida de línea y reportar toda su telemetría en tiempo real a un servidor remoto mediante el protocolo MQTT.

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

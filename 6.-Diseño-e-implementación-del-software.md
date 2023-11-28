# **Diagrama de flujo sobre las tareas a realizar**
A continuación, se presenta un diagrama de flujo el cual muestra como interactúan todas las tareas del programa entre si.

![Flujo](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Monataje/Software/Blank%20diagram.png)


# **Código sobre las diferentes pruebas de actuadores**
El código de prueba que usamos se basaba en el rango de movimiento de los servomotores, desde el grado mínimo al máximo (0-180 grados). El movimiento se hacía por PWM, como se puede ver a continuación:

![Servo cod](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Monataje/Software/Parametrizaci%C3%B3n%20del%20movimiento.jpg)

Para ello se implementó una librería denominada servos y se usó el siguiente código de pruebas:

![Sevos](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Monataje/Software/Servos.png)

![PruebaMain](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Monataje/Software/Main.png)

Una vez se tuvieron los rangos de movimientos, se probó que se recibieran datos a través de que la ESP32 generara una red wifi utilizando los siguientes códigos: 


![Wifi 1](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Monataje/Software/wifi%201.png)

![Wifi 2](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Monataje/Software/wifi%202.png)
![main prefinal](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Monataje/Software/Main%20prefinal.png)

# **Explicación de cómo funciona el código con las distintas interfaces**
Este código implementa un servidor en Python que recepta conexiones a través de WiFi y dirige un brazo robótico según los datos recibidos, utilizando los módulos "socket", "servo", "sleep" y "wifiAP".

Primero, se importan los módulos esenciales: "socket" para la comunicación, "Servo" para la manipulación de servomotores, "sleep" para las pausas, y el módulo "wifiAP" para establecer la conexión WiFi.

Luego, se asigna un nombre a cada pin al cual se conectará cada servomotor del brazo robótico. Las designaciones son las siguientes:

Garra (asignada al pin 2)
Muñeca pitch (asignada al pin 4)
Muñeca yaw (asignada al pin 5)
Brazo (asignada al pin 18)
Antebrazo (asignada al pin 19)
Base (asignada al pin 21)
Se configura la dirección y el puerto del servidor TCP. En este caso, el servidor escucha en todas las interfaces de red ('0.0.0.0') en el puerto 3000. El tamaño del búfer para recibir datos se establece en 128 bytes. Además, se establece la conexión WiFi utilizando la función "connect" del módulo "wifiAP" y asignándole un SSID.

A continuación, se definen dos funciones: una para extraer el identificador del servo y otra para obtener los grados a los cuales debe moverse a partir de los datos recibidos. También se crea una función que ejecuta el movimiento del servo correspondiente según los datos interpretados por las funciones anteriores, dependiendo del identificador extraído.

Se crea un socket, se enlaza al puerto y dirección especificados, y se pone en modo escucha. Cuando se establece una conexión, se entra en un bucle donde se reciben datos y se ejecuta la función "exec" para controlar el brazo robótico.

# Aplicación por medio de mi MIT App Inventor
Por medio de MIT App Inventor se creó una APK que por medio de slicers enviara datos que corresponderían al movimiento del servomotor en la sección deseada. Estos datos se enviarían a traves de la dirección IP de la ESP32 y el puerto 3000. 
Imagen de la APK:

![APP](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Software/ARM%20UNAL%20APP/Visulizaci%C3%B3n%20APP%20.jpg)

[Link código APK](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Software/ARM%20UNAL%20APP/Robot_Arm_Control.aia)

[Link APK](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Software/ARM%20UNAL%20APP/Robot_Arm_Control%20.apk)





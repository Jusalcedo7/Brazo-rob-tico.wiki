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

# Aplicación por medio de mi MIT App Inventor
Por medio de MIT App Inventor se creó una APK que por medio de slicers enviara datos que corresponderían al movimiento del servomotor en la sección deseada. Estos datos se enviarían a traves de la dirección IP de la ESP32 y el puerto 3000. 
Imagen de la APK:

![APP](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Software/ARM%20UNAL%20APP/Visulizaci%C3%B3n%20APP%20.jpg)

[Link código APK](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Software/ARM%20UNAL%20APP/Robot_Arm_Control.aia)

[Link APK](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Software/ARM%20UNAL%20APP/Robot_Arm_Control%20.apk)





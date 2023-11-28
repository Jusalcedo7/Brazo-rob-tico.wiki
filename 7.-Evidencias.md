# **Errores de impresión de case**
El case que imprimimos tenía problemas con los espacios de los servomotores SG90, porque los habíamos cambiado. Intentamos adaptar los empaques de diferentes maneras para que quedaran, pero no pudimos solucionar el servomotor de la garra. Además, tuvimos problemas para conseguir los tornillos del case, por su pequeño tamaño y forma. Esto hizo que algunas partes quedaran sueltas, sobre todo la garra.

![Garra dañada](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Monataje/Hardware/Garra%20da%C3%B1ada.jpg)

![Tornillo malo](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Monataje/Hardware/Tornillo%20malo.jpg)


# **Fallos cable de conexión ESP32 y código de prueba**
Al momento de establecer los rangos de movimientos de los servomotores nosotros estábamos alimentando a estos por medio de la PCB y resulta que nuestro cable estaba dañado por lo cual el flujo de corriente se interrumpía y no se generaba correctamente el movimiento, sino que solo se movía 90 grados y se reiniciaba. Además, el código provisto de ejemplo por el profesor nos daba falla ya que no llegaba a los márgenes de movimientos requeridos por nosotros.

![profe cod](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Monataje/Software/profe%20cod.png)

# **Errores de impresión PCB y jack**
Cuando fuimos a soldar el jack, vimos que los agujeros eran demasiado pequeños y los ampliamos con un bisturí. Además, hubo errores en las pistas de la PCB que causaron cortos al conectar la pista positiva con la tierra. Raspamos toda la PCB para solucionar el corto, pero el problema era el jack, que tenía un defecto de fábrica y hacía contacto entre el positivo y el negativo. Lo arreglamos doblando un poco la parte interior del jack y el corto se eliminó. Así, la PCB quedó lista y funcionando.

![PCB rayada](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Monataje/Hardware/PCB%20rayada.jpg)




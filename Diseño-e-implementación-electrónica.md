# **Simulaciones**
Se planteó el circuito eléctrico a traves del software de simulación de Wokwi. En el cual se conectan 6 servomotores a él microcontrolador ESP32 para comprobar la eficacia de este. 

![Circuito Wokwi](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Monataje/Hardware/Circuito%20wokwi.PNG)

# **Imágenes de los diseños basados en las tecnologías que se emplean**
El profesor nos ayudó a plasmar el diseño junto con los componentes que debía poseer el circuito a partir del circuito de la simulación.  Agregando un jack para la alimentación y un condensador de 1000mf/16V para regular el voltaje y evitar que se caiga.

![PCB PROFE](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Monataje/Hardware/pcb%20pre.jpg)

# **Diseño PCB en KiCad**
### Esquematización del circuito en la PCB
Inicialmente se realizó la esquematización del circuito provista por el profesor en KiCad:

[Diseño esquemático del circuito PCB en PDF](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Hardware/Esquemas%20PCB/Esquema%20PCB/Dise%C3%B1o%20esquematico%20del%20circuito%20PCB%20.pdf)

![Esquema circuito PCB](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Hardware/Esquemas%20PCB/Esquema%20PCB/Esquema%20PCB.PNG)

### Diseño de PCB layout (ruteo)
Teniendo el esquema del circuito de la PCB, se procedió a realizar el ruteo de la PCB diferenciando entre las rutas de Power y Signal. Teniendo como resultado los siguiente: 

![GERBER](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Hardware/Esquemas%20PCB/Archivos%20Gerber/Im%C3%A1gen/Gerber.PNG)

### Visualización 3D diseño final PCB
La representación visual en 3D del diseño final de la PCB, teniendo en cuenta todo lo anterior es: 

![Frontal](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Hardware/Esquemas%20PCB/Visualizaci%C3%B3n%203d/Visualizaci%C3%B3n%203d%20PCB-%20Frontal.png)

![Posterior](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Hardware/Esquemas%20PCB/Visualizaci%C3%B3n%203d/Visualizaci%C3%B3n%203d%20PCB-%20Posterior.png)

### Visualización de la PCB con los componentes soldados
A continuación, se muestra la PCB con los sockets, el jack y el condensador soldados:

![PCB Soldado frontal](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Monataje/Hardware/PCB%20componentes%20soldados.jpg)

![PCB soldado posterior](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Monataje/Hardware/PCb%20componentes%20soldados%20posterior.jpg)

### Visualización de la PCB incorporada con el case, sensores, actuadores y demás componentes interconectados
Por último, se demuestra la PCB incorporada con todos los elementos el proyecto:

![Brazo final](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Monataje/Hardware/Brazo%20Ensamblado%20final.jpg)






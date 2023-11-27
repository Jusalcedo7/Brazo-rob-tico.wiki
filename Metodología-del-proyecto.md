Para realizar el proyecto, se siguieron las siguientes etapas:
* Creación de cronograma 
* Elaboración de esquemas para representar el diseño del prototipo.
* Montaje del proyecto
* Elaboración de la documentación Ingenia Futuro

# **Creación de cronograma**
Para la creación del cronograma se tomó en cuenta que iban a ser 16 semanas (4 meses), en los cuales deberíamos desarrollar el proyecto. Por lo tanto, se distribuyeron las tareas de manera equitativa cada item de la metodología.

![Cronograma](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Presentaci%C3%B3n%20del%20proyecto/Cronograma.PNG)

# **Elaboración de esquemas para representar el diseño del prototipo**

Utilizamos diagramas de caja negra y tecnológico para definir las funciones y los componentes del robot que queríamos crear. Estos diagramas nos ayudaron a planificar el diseño y la construcción del prototipo.

### Diagrama de caja negra

Para plantear este diagrama tuvimos en cuanto solo lo estímulos, conexiones y acciones que queríamos que recibiera nuestro proyecto, sin tener en cuenta las tecnologías para llevarlo a cabo.

![Diagrama de caja negra](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Diagramas/Diagrama%20de%20caja%20negra.png)

### Diagrama tecnológico

Basándonos en el diagrama de caja negra, seleccionamos las tecnologías que mejor se ajustaban a los requisitos que establecimos.

![Diagrama tecnológico](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Diagramas/CAJA%20TECNOLOGICA.png)

# **Montaje del proyecto**
Para el montaje del proyecto se tuvieron en cuenta 2 partes las cuales son: el hardware y software.
## *Hardware*
Para esta parte se inició planteando el circuito eléctrico a traves del software de simulación de Wokwi. En el cual se conectan 6 servomotores a él microcontrolador ESP32

![Circuito Wokwi](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Monataje/Hardware/Circuito%20wokwi.PNG)

Posteriormente se imprime el esqueleto del brazo y se adquieren los 6 servomotores. Por lo cual, se inicia el proceso de incorporar el esqueleto con los servomotores.

![Construcción esqueleto](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Monataje/Hardware/Construcci%C3%B3n%20del%20esqueleto.jpg)

![Union esqueleto con servomotores](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Monataje/Hardware/Montaje%20de%20servomotores%20en%20el%20esqueleto.jpg)

Después de terminar el paso anterior, usamos el software Kicad para diseñar la PCB. Primero, el profesor nos dio un diagrama de cómo debía quedar la PCB para nuestro caso.

![PCB PROFE](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Monataje/Hardware/pcb%20pre.jpg)

Luego, adaptamos el circuito que habíamos hecho en Wokwi, agregando un jack para la alimentación y un condensador de 1000mf/16V para regular el voltaje y evitar que se caiga. También pusimos sockets para que los componentes de la PCB se pudieran quitar y poner.

![Esquema circuito PCB](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Hardware/Esquemas%20PCB/Esquema%20PCB/Esquema%20PCB.PNG)

La representación 3D de la PCB es la siguiente:
* Vista frontal:

![Frontal](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Hardware/Esquemas%20PCB/Visualizaci%C3%B3n%203d/Visualizaci%C3%B3n%203d%20PCB-%20Frontal.png)

* Vista Posterior:

![Posterior](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Hardware/Esquemas%20PCB/Visualizaci%C3%B3n%203d/Visualizaci%C3%B3n%203d%20PCB-%20Posterior.png)

Para finalizar con el hardware, imprimimos la PCB por medio de los archivos GERBER de esta misma y la ensamblamos con todo el conjunto.

![GERBER](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Hardware/Esquemas%20PCB/Archivos%20Gerber/Im%C3%A1gen/Gerber.PNG)

![Brazo final](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Monataje/Hardware/Brazo%20Ensamblado%20final.jpg)

## *Software*

Para la implementación del Software, en primer lugar se establecio el rango minimo y máximo del movimiento.
 



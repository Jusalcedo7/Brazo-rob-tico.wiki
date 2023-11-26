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
## Hardware
Para esta parte se inició planteando el circuito eléctrico a traves del software de simulación de Wokwi. En el cual se conectan 6 servomotores a él microcontrolador ESP32

![Circuito Wokwi](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Monataje/Hardware/Circuito%20wokwi.PNG)

Posteriormente se imprime el esqueleto del brazo y se adquieren los 6 servomotores. Por lo cual, se inicia el proceso de incorporar el esqueleto con los servomotores.

![Construcción esqueleto](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Monataje/Hardware/Construcci%C3%B3n%20del%20esqueleto.jpg)

![Union esqueleto con servomotores](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Monataje/Hardware/Montaje%20de%20servomotores%20en%20el%20esqueleto.jpg)

Una vez se finalizó el proceso anterior, se procedió a crear la PCB utilizando el software Kicad. 
Inicialmente se implementó el circuito hecho en Wokwi, haciendo modificaciones al incluir un jack para la alimentación y un condensador de 1000mf/16V para regular el voltaje y evitar que ocurran caídas en este mismo. Además de añadir sockets para que los elementos en la PCB sean Removibles.

![Esquema circuito PCB](https://github.com/Jusalcedo7/Brazo-rob-tico/blob/main/Hardware/Esquemas%20PCB/Esquema%20PCB/Esquema%20PCB.PNG)

 



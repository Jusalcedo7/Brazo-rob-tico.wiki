# **Conclusiones**
* El ESP32 tiene más características que el Arduino, pero su documentación es menos extensa, lo que puede complicar el proyecto. Por lo tanto, se aconseja verificar las librerías y si se puede preguntar a una persona que posea conocimientos en el tema para que dé su punto de vista acerca de la complejidad.

* El proyecto se puede implementar en procesos educativos para evitar accidentes al poderse realizar utilizando el brazo.

* Este proyecto contribuye a ampliar los horizontes al asumir nuevos desafíos, que conllevan un mayor nivel de exigencia y conocimiento, al comprender el motivo de cada cosa y cómo se puede optimizar. Con lo que verdaderamente se obtiene un conocimiento básico en electrónica y se desarrollan habilidades en el ámbito.

* El funcionamiento de la app es correcto, pero al mover el slider puede enviar varios datos a la vez, lo que produce errores que requieren reiniciar el robot. También hay un error en el movimiento, que es muy abrupto y provoca que el robot se desconecte en ocasiones


# **Recomendaciones para futuros trabajos**

* Se recomienda incorporar la función Try catch en el main del código para evitar que se deba reiniciar el proceso cuando aparezca un error de transmisión de datos por parte de la aplicación.

* Se recomienda mejorar el movimiento en el software para que sea más suave el movimiento, ya sea desde la incorporación de for en el cada movimiento o encontrar otra solución. Además, intenta mejorar la relación del peso del case incorporado con los componentes para que el movimiento sea más suave.

* Se recomienda revisar que el funcionamiento de cada uno de sus componentes este correcto para evitar dañar otros, como la PCB al creer que está en corto esta cuando en realidad es un componente.

* Arreglar el footprint del jack ya que los agujeros de estos son muy pequeños, por lo que se deben agrandar para que al momento de imprimir la PCB no se deba perforar esta.

# **Referentes**
Dejan. (2018, septiembre 11). DIY Arduino Robot Arm with smartphone control - how to mechatronics. 
Castro, J. G. C. (s/f). appinventor-upy-ulua-socket-connect: Examples, app inventor connect with micropython or nodemcu from socket.





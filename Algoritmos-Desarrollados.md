## Patrones de Diseño

#### **_State_**:
Para este proyecto hemos aprovechado este patrón de diseño para manejar los diferentes menús que existen dentro del poryecto. De esta forma podemos llamar los diferentes menus que exiten dentro del proyecto.
Por lo que se crearon los siguientes estados: 
* Menu
* Creditos
* Juego

#### **_Observer_**:
Durante la ejecución del proyecto existe un método/clase que se encarga de estar observando lo que ocurre con el código y la información que recibe el servidor desde el cliente. De esta forma las acciones ejecutadas por el usuario son interpretadas y luego aplicadas como un comando a la hora de jugar.

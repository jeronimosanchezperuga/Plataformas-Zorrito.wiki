Para administrar valores de salud de nuestro personaje necesitamos un script que almacene la cantidad de puntos de salud que tiene nuestro personaje y que permita reducir (si recibe daño) e incrementar (si recupera salud) esos valores.

1. Creemos un script que se llame ZorritoHealth y vamos a agregarlo a nuestro Player. Vamos a necesitar una variable que nos permita almacenar la cantidad de puntos de salud, será de tipo int y se llamará healthPoints.

2. Luego implementaremos una función que permita recibir daño y otra que nos permita curarnos. Agreguen al script el siguiente código.  


3. Para probar si funcionan, vamos a simular daño y cura presionando teclas, digamos la tecla "X" para el daño y la tecla "C" para curarnos.  

4. La cantidad de puntos de salud debería estar limitada: no podemos tener menos de cero (en ese caso deberíamos perder una vida) ni podemos tener más que un máximo determinado. Agreguemos una variable que nos permita definir la cantidad máxima de salud y hagamos que al iniciar la escena la salud actual sea igual a esa cantidad máxima.

5. Cuando la cantidad de salud baja a cero vamos a ejecutar una función llamada "LooseALife". Aquí pondremos todos los comportamientos relacionados con el evento de perder una vida. Por ahora solamente vamos a restarle uno a una variable que almacene la cantidad de vidas.

6. Por supuesto que cuando la cantidad de vidas llegue a cero el juego debe terminar, por lo que haremos que el Player se destruya cuando esto pase.
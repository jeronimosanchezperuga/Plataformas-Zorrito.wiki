Para administrar valores de salud de nuestro personaje necesitamos un script que almacene la cantidad de puntos de salud que tiene nuestro personaje y que permita reducir (si recibe daño) e incrementar (si recupera salud) esos valores.

1. Creemos un script que se llame ZorritoHealth y vamos a agregarlo a nuestro Player. Vamos a necesitar una variable que nos permita almacenar la cantidad de puntos de salud, será de tipo int y se llamará healthPoints.  
```C#
 public int healthPoints;    
```

2. Luego implementaremos una función que permita recibir daño y otra que nos permita curarnos. Agreguen al script el siguiente código.  
```c#
    public void TakeDamage(int damagePoints)
    {
        healthPoints -= damagePoints;
    }

    public void TakeCure(int curePoints)
    {
        healthPoints += curePoints;
    }
```


3. Para probar si funcionan, vamos a simular daño y cura presionando teclas, digamos la tecla "X" para el daño y la tecla "C" para curarnos.
```C#
    void Update()
    {
        if (Input.GetKeyDown(KeyCode.X))
        {
            TakeDamage(5);
        }
        if (Input.GetKeyDown(KeyCode.C))
        {
            TakeCure(5);
        }
    }
```

4. La cantidad de puntos de salud debería estar limitada: no podemos tener menos de cero (en ese caso deberíamos perder una vida) ni podemos tener más que un máximo determinado. Agreguemos una variable para contar la cantidad de vidas y otra que nos permita definir la cantidad máxima de salud y hagamos que al iniciar la escena la cantidad de vidas sea 3 y la salud actual sea igual a la cantidad máxima almacenada en la variable que creamos.
```C#
    public int livesCount;
    public int maxHealthPoints;

    // Start is called before the first frame update
    void Start()
    {
        livesCount = 3;
        healthPoints = maxHealthPoints;
    }
```

5. Creemos una función llamada "LooseALife". Aquí pondremos todos los comportamientos relacionados con el evento de perder una vida. Por ahora solamente vamos a restarle uno a la variable que almacena la cantidad de vidas.
```C#
    void LooseALife()
    {
        livesCount--;
    }
```
6. Pero antes de ejecutar la función LooseALife debemos detectar cuando la cantidad de salud baja a cero. Para eso modificaremos la función TakeDamage para que que quede de la siguiente manera. 
```C#
    public void TakeDamage(int damagePoints)
    {
        healthPoints -= damagePoints;
        if (healthPoints <= 0)
        {
            LooseALife();            
        }
    }
```

7. Por supuesto que cuando la cantidad de vidas llegue a cero el juego debe terminar, por lo que haremos que el Player se destruya cuando esto pase. Modifiquemos la función LooseALife para que detecte si no tenemos más vidas. Si aún nos queda una vida el valor de la salud debe restaurarse. 
```C#
    void LooseALife()
    {
        livesCount--;
        if (livesCount == 0)
        {
            Destroy(gameObject);
        }
        else
        {
            healthPoints = maxHealthPoints;
        }
    }
```
En Python, una clase es una plantilla para crear objetos. Los objetos tienen propiedades (variables) y métodos (funciones) asociados a ellos.

Para crear una clase en Python, se utiliza la palabra clave "class" seguida del nombre de la clase y dos puntos. Dentro de la clase se puede definir una serie de atributos y métodos.

Veamos un ejemplo simple de una clase:

```
class Persona:
    def __init__(self, nombre, edad):
        self.nombre = nombre
        self.edad = edad
    
    def saludar(self):
        print(f"Hola, soy {self.nombre} y tengo {self.edad} años.")
```

En este ejemplo, se define la clase "Persona" con dos atributos: "nombre" y "edad". Además, se define un método llamado "saludar" que imprime un saludo con el nombre y la edad de la persona.

Para crear un objeto de la clase Persona, se utiliza el nombre de la clase seguido de los paréntesis y los valores de los atributos:

```
juan = Persona("Juan", 25)
```

En este ejemplo, se crea un objeto llamado "juan" de la clase Persona con nombre "Juan" y edad 25.

Para llamar al método "saludar" del objeto "juan", se utiliza la sintaxis objeto.metodo():

```
juan.saludar()
```

Lo cual imprimirá:

```
Hola, soy Juan y tengo 25 años.
```

Además, es posible acceder y modificar los atributos de un objeto de la siguiente manera:

```
print(juan.nombre)

juan.edad = 30
```
Los constructores en Python son métodos especiales que se llaman automáticamente cuando se crea un objeto de una clase. El constructor se utiliza para inicializar los valores de las variables de instancia de una clase. En Python, el constructor se define con un método especial llamado `__init__`.

Ejemplo de constructor en Python:

```
class Persona:
    def __init__(self, nombre, edad):
        self.nombre = nombre
        self.edad = edad

p = Persona("Juan", 30)
```

En este ejemplo, se define una clase `Persona` con un constructor que toma dos parámetros: `nombre` y `edad`. Dentro del constructor, se inicializan las variables de instancia `self.nombre` y `self.edad` con los valores proporcionados en los parámetros.

Cuando se crea un objeto de la clase `Persona` con la línea `p = Persona("Juan", 30)`, se llama automáticamente al constructor `__init__` y se asignan los valores "Juan" y 30 a las variables de instancia correspondientes.
En otros lenguajes son conocidas como:

Lenguaje   | Nombre
---------- | -------
JavaScript | Objetos
Python     | Diccionarios
Java       | Maps
Go         | Maps
Ruby       | Hashes

Manejan el concepto `key` - `value`, tenbgo una `key` que tiene un valor y se puede acceder al valor gracias a la `key`. La diferencia de un objeto con un `Hash table` es una `Hash function`.

### Hash function
Convierte una una `key` en una posicion de menoria para guardar o recuperar un dato.

Existen algunos m'etodos que ayudan a manipular una hash table, algunos de estos son:

Método | Acción
------ | ------
insert | Inserta un elemento en la tabla
search | Busca un elemento por key
delete | Borra un elemento

### Colisión de Hash Table
En ocasiones pasar un key distinto puede generar un mismo hash y ocasiona que se tengan 2 elementos guardados en 1 mismo bucket. Dependiendo de cuantos buckets libres existan es que se va a regresar el hash.



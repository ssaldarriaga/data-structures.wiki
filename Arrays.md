Son una colección de información y en algunos lenguajes son comocidas comom listas (Ej Python).

En javascript, los arreglos vienen con algunos metodos disponibles para poderlos manipular, alguno de estos son:

Método  | Acción
------- | ------------------------------------------
push    | Agrega un elemento al final del arreglo
pop     | Borra el último elemento
unshift | Agrega un elemento al inicio del arreglo
shift   | Borra el primer elemento
splice  | Agrega un elemento a una parte del arreglo

### Arreglo dinámico 
Javascript por defecto manejan este tipo de arreglos, el arreglo puede ser mutado. Cuando se define un arreglo de este tipo, Javascript separa en memoria slots extras en caso de que el tamaño cambie

### Areglo estático
En lenguajes como C, los arreglos son de este tipo ya que al momento de definir un nuevo arreglo se fija el tamaño de este y no puede ser mutado. Cuando se desea mutar un arreglo de este tipo, es necesario clonar los datos al nuevo arreglo y borrar los datos anteriores.
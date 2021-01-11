La anatomía de una `Linked list`  se compone de:
* head: Nodo principal.
* pointer: relacion entre los nodos
* tail: último elemento de la lista

```
head                               tail
[ 12 ] -------> [ 10 ] -> [ 5 ] -> [ 7 ] -> null
       Pointer
```

Algunos métodos que ayudan a interactuar con una `Linked list` sonÑ

Método        | Acción
------------- | ------------------------
prepend       | Agrega un Nodo al inicio
append        | Agrega un Nodo al final
Lookup/search | Busca un nodo
insert        | Inserta un nodo en la lista
delete        | Borra un nodo

Acceder a la información almacenada en esta estructura de datos es complejo debido a que es necesario recorrer toda la lista completa siempre que se quiera obtener un dato; adicional a esto la forma en que la memoria gestiona los datos es un poco diferente, debido a que la memoria unicamente conoce la direccion donde esta guardado el primer dato de la lista (head).
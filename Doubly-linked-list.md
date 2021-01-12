Es similar a la `Linked list` pero esta a diferencia, permite recorrer la lista en doble sentido `tail->head` o `head->tail`. Esta lista se compone de:

* head: Nodo principal.
* pointer next: relacion al nodo siguiente.
* p;ointer prev: relación al nodo anterior.,
* tail: último elemento de la lista

```
head                               tail
[ 12 ] <-------> [ 10 ] <--> [ 5 ] <--> [ 7 ] -> null
        Pointer
```
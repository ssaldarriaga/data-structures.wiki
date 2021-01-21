Sirve para generar una raminificación de datos.

## Anatomía

```bash
      Node
  ----[1]----
 |     |     |
 v     v     v
[2]  -[3]-  [4]
    |     |
    v     v
   [6]   [7]
     

Root:     [1]
Parent:   [1][3]
Child:    [2][3][4] - [6][7]
leaf:     [2][4][6][7]
Sibling:  [2][3][4] - [6][7]
Sub tree: [3][6][7]
```
## Perfect binary tree
O Árbol binario balanceado, se llama así porque tiene la misma cantidad de nodos a ambos lados.

```bash
           Node
      ------[1]------
     |       |       |
     |       |       |
     v       v       v
  --[2]--   [3]   --[4]--
 |       |       |       | 
 |       |       |       |
 v       v       v       v
[5]     [6]     [7]     [8]
```

Una de los tipos de áboles mas útilizado es: 

## Binary search trees
Es una ábol binario (balanceado o no balanceado) donde los numeros que van en aumento van en el lado derecho y los que decrementan van al lado izquierdo

```bash
            Node
      ------[101]------
     |                 |
     |                 |
     v                 v
  --[33]--         --[105]--
 |        |       |         | 
 |        |       |         |
 v        v       v         v
[9]      [34]   [104]     [144]
```

Los métodos que se utilizan para manipular un árbol binario son:

Método | Acción
------ | ------
search | Buscar un nodo
insert | Insertar un nodo
delete | Eliminar un nodo
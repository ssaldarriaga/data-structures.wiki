Son nodos conectados entre si, las partes de un grafo son:
- El nodo (vertice)
- Aristas

Existen varios tipos de grafos:
- **Dirigidos**: Sus aristas son de una sola dirección y por ende el grafo solo se puede recorrer en un solo sentido.
```bash
[1] --> [3]
 ^       |
 |       v
[2] <-- [4]
```
- **No dirigidos**: Sus aristas son bidireccionales y su recorrido se puede hacer en ambas direcciones.
```bash
[1] --- [3]
 |       |
 |       |
[2] --- [4]
```
- **Ponderados**: La arista que conecta los nodos tiene un peso o valor
```bash
     1
[A] --- [D]
 |       | 
8|       |14
 |       |
[B] --- [C]
     3
```
- **No ponderados**: Las aristas no tienen ningún valor
```bash
[A] --- [D]
 |       |
 |       |
[B] --- [C]
```

- **Cíclico**: Es un grafo en donde este puede ser recorrido por completo iniciando y terminando en el mismo vertice.
```bash
[1] --> [3]
 ^       |
 |       v
[2] <-- [4]

- **Acíclico**: Es un grafo que no es posible ser recorrido y regresar al nodo inicial
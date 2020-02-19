Examples:
* https://github.com/rene-fonseca/base/blob/master/notebooks/Array.ipynb
* https://github.com/rene-fonseca/base/blob/master/notebooks/List.ipynb
* https://github.com/rene-fonseca/base/blob/master/notebooks/Map.ipynb
* https://github.com/rene-fonseca/base/blob/master/notebooks/Set.ipynb

BASE has its own implementation of the commonly used containers. Arrays, lists, sets, maps, and binary tress.

## Implementation

The containers use reference counting which means that you can return containers by value without causing copying of the data. It also means that modification of containers trigger a coping so make sure to discard references when they are no longer required. If a container only has 1 reference to it then copying wont happen.

## Compatibility with StdC++

Some platforms allow the BASE containers to be used with the StdC++ generic algorithms. However, some implementations do NOT allow this due to type constraints to only StdC++ type in the iterator implementation.

## Performance

If you have a requirement for performance you probably want to consider using the StdC++ generic implementation locally. If you just need to transfer data between components you should stick to BASE containers.

[UI](#UI)  
[Panel](#Panel)  
[Item](#Item)  
[Layouter](#Layouter)  
[Styler](#Styler)  


## UI

I aimed for simplicity, separating objects and leaving more work for user. Decided to remove Panels default behavior with automatically adjusting size and instead provide floating size(with respect to parent size) which seems better behavior for me, especially when advanced position calculators are provided.

UI class is responsible for maintain input states, initial Panel, etc. 

## Panel

Panel is an object that can contain other objects(Panels and items). It has 
Default size is full parent size, it's get for sizes which value is zero.



## Item



## Layouter



## Styler
Default color, shape, decoration for items and panels. Can exists in many implementations.

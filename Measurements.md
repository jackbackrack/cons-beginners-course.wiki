# Bounds

![bounds of polygon](figs/bounds.png)

* we can get the bounds of a shape as the smallest box that fits around it
* the box is specified by the lowest point and the highest point
* it is returned as an array of two vectors

```javascript
var s = square({ center: true }).scale(10);
var b = s.getBounds();
var lo = b[0];
var hi = b[1];
```
where lo is the point that has the smallest x, y, and z values and hi has the largest values.

# Dimensions

We can calculate dimensions by subtracting the highest from the lowest point, and create a square with the same size:

```javascript
var s = square({ center: true }).scale(10);
var b = s.getBounds();
var lo = b[0];
var hi = b[1];
var dims = hi.minus(lo);
return square({ center: true }).scale([dims.x, dims.y]);
```

# homework

* write a dims function that computes the dimensions of a given shape
* write center that can translate a shape so that it is center
* rewrite holes in corners to use measurements to calculate corner positions
  * take hole diameter as parameter
  * take offset as parameter which is distance between hole and sides
* write stackZ that takes two shapes as parameters 
  * stacks the shape arguments on top of each other in Z using their bounds
* rewrite 3D house in terms of stackZ
  * stack a roof over a cube
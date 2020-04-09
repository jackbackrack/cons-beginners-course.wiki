

we can sum over all elements of an array using a for loop:

```javascript
var a = [99, 77, 55];
var sum = 0;
for (var i = 0; i < a.length; i = i + 1) {
  sum = sum + a[i];
}
```
which is the same as:

# Measurements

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

* rewrite holes in corners to use measurements to calculate corner positions
  * take hole diameter as parameter
  * take offset as parameter which is distance between hole and sides
* write stack-y that takes two shapes as parameters 
  * stacks the shape arguments on top of each other using their bounds
* rewrite house in terms of stack-y
  * stack roof over square
* write a skyscraper function
  * builds building by stacking containers
  * takes a parameter of number of containers, dimensions and thickness of container
  * use stack-y and a loop and a variable to incrementally stack containers
# Vector2D and Vector3D

* points in 2D and 3D are represented by Vector2D and Vector3D
* you can get their positions with `p.x` and `p.y`
* you subtract one from the other with `p1.minus(p2)`

# Array and Indexing

* previously we showed how arrays can hold elements
* the length of an array is `a.length()`
* an array's elements can be accessed by offset 
  * `a[0]` accesses the first element
  * `a[1]` accesses the second element etc
* its elements are indexed from `0` to `length - 1`

we can sum over all elements of an array using a for loop:

```javascript
var a = [99, 77, 55];
var sum = 0;
for (var i = 0; i < a.length(); i = i + 1) {
  sum = sum + a[i];
}
```
which is the same as:

```javascript
var sum = 0;
sum = sum + a[0];
sum = sum + a[1];
sum = sum + a[2];
```

# Measurements

* we can get the bounds of a shape as the smallest box that fits around it
* the box is specified by the lowest point and the highest point
* it is returned as an array of two vectors

```javascript
var s = square({ center: true }).scale(10);
var b = s.getBounds();
var lo = b[0]
var hi = b[1]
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
# Functions

* function is specified in terms of its name, parameters, and code block.
  * name -- used for calling it
  * parameters -- used for specifying values
  * block -- code that is executed when called

```javascript
function main(args ...) { statements ... return value; }
```
* invocation
  * functions are called using function call syntax `f()` or `f(1)`
  * inside the function parameters are bound to the values given in the call

# examples

Suppose we create houses using explicit polygons as follows:

```javascript
var h = polygon([[-1, -1], [1, -1], [1, 1], [0, 2], [-1, 1]]);
```

we can now want write it in a more reusable manner.  We can place the house construction in a function and name it house as follows:

```javascript
function house () { 
  return polygon([[-1, -1], [1, -1], [1, 1], [0, 2], [-1, 1]]); 
}
var h = house();
```

where we split it into a house function and a house call.  Now suppose that we want to make it even more reusable by making the roof height about the square body of the house be a parameter.  We can now add that as a parameter and refer to it inside the house code block:

```javascript
function house (roofHeight) { 
  return polygon([[-1, -1], [1, -1], [1, 1], [0, 1 + roofHeight], [-1, 1]]); 
}
var h = house(2);
```
which is the same as where the body of house is copied and run with the parameter roofHeight set to 2:

```javascript
var rootHeight = 2;
var h = polygon([[-1, -1], [1, -1], [1, 1], [0, 1 + roofHeight], [-1, 1]]); 
```

Now if I had two calls to house as follows:

```javascript
var h1 = house(1);
var h2 = house(2);
```

it would execute in the same as the following code:

```javascript
var rootHeight = 1;
var h1 = polygon([[-1, -1], [1, -1], [1, 1], [0, 1 + roofHeight], [-1, 1]]);
var rootHeight = 2;
var h2 = polygon([[-1, -1], [1, -1], [1, 1], [0, 1 + roofHeight], [-1, 1]]);
```

we can further decompose it and have functions call functions:

```javascript
function roof () { 
  return polygon([[-1, -1], [1, -1], [0, 1]]); 
}
function house () { 
  return union(square(), roof().translate([0, 2, 0])); 
}
var h = house();
```
## Local Functions

Functions can be written at top level or within other functions:

```javascript
function house () { 
  return polygon([[-1, -1], [1, -1], [1, 1], [0, 2], [-1, 1]]); 
}
function main () { 
  return house(); 
}
```

or

```javascript
function main () { 
  function house () { 
    return polygon([[-1, -1], [1, -1], [1, 1], [0, 2], [-1, 1]]); 
  }
  return house(); 
}
```

# homework

* build a human function with torso, arm, leg, head local functions
* write a container function 
  * where container is a hollow cube with one side open
  * takes dimensions and thickness as parameters
* write stack-y that takes two shapes as parameters 
  * stacks the shape arguments on top of each other using their bounds
* rewrite house in terms of stack-y
  * stack roof over square
* write a skyscraper function
  * builds building by stacking containers
  * takes a parameter of number of containers, dimensions and thickness of container
  * use stack-y and a loop and a variable to incrementally stack containers
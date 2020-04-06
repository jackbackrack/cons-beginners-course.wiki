# Measurements

* we can get the bounds of a shape as a box that fits just outside
* the box is specified by the lower point and the higher point
* it is returned as an array of two points

```javascript
getBounds() -> [lo-point, hi-point]
var b = square().getBounds()
var lo = b[0]
var hi = b[1]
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

we can now write reusable geometry:

```javascript
function house () { return polygon([[-1, -1], [1, -1], [1, 1], [0, 2], [-1, 1]]); }
var h = house();
```

```javascript
function house (roofHeight) { 
  return polygon([[-1, -1], [1, -1], [1, 1], [0, 1 + roofHeight], [-1, 1]]); 
}
var h = house(2);
```

we can further decompose it and have functions call functions:

```javascript
function roof () { return polygon([[-1, -1], [1, -1], [0, 1]]); }
function house () { return union(square(), roof().translate([0, 2, 0])); }
var h = house();
```
## Local Functions

Functions can be written at top level or within other functions:

```javascript
function house () { return polygon([[-1, -1], [1, -1], [1, 1], [0, 2], [-1, 1]]); }
function main () { 
  return house(); 
}
```

or

```javascript
function main () { 
  function house () { return polygon([[-1, -1], [1, -1], [1, 1], [0, 2], [-1, 1]]); }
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
  * where a container is a hollow cuboid open on one end
  * takes a parameter of number of containers, dimensions and thickness of container
  * use stack-y and a loop and a variable to incrementally stack containers
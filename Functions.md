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
main(args ...) { statements ... return value; }
```
* invocation
  * functions are called using function call syntax `f()` or `f(1)`

# examples

we can now write reusable geometry:

```javascript
function house () { return polygon([[-1, -1], [1, -1], [1, 1], [0, 2], [-1, 1]]); }
var h = house();
```

```javascript
function house (roofHeight) { return polygon([[-1, -1], [1, -1], [1, 1], [0, 1 + roofHeight], [-1, 1]]); }
var h = house(2);
```

we can further decompose it and have functions call functions:

```javascript
function roof () { return polygon([[-1, -1], [1, -1], [0, 1]]); }
function house () { return union(square(), roof().translate([0, 2, 0])); }
var h = house();
```
## Local Functions

homework
* build person functions with torso, arm, leg, head functions
* write stack-y that takes two shapes and stacks them on top of each other using bounds
* rewrite house in terms of stack-y

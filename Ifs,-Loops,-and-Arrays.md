## syntax
```javascript
define function main () {
  return cube({ center: true }).scale(8);
}
```
* any character
* whitespace not important
* reserve words like `function`
* identifiers -- case sensitive

## expressions
* literals -- numbers and booleans and strings and characters
* variables -- with identifiers
* operators -- `/ * - +` -- like usual math
* function calls -- `f(a)`
* parentheses -- `(1 + 2) * 7`

## types
* numbers -- `1` or `1.5`
* booleans -- `true` or `false`
* characters -- `'a'`
* strings -- `"abc"`
* objects with properties -- `{size: 5, center: true}`

## statements
* variable declarations -- `var x = 1`
* assignments -- `x = 2`
* return -- `return x`

## code blocks
* statements in curly braces -- `{ var x = 1; return x; }`

## comments
* deactivates code `//`
* allows you to put notes in your code
* `/* ... */`

## functions
* name of function
* parameters
* code block
* return to exit with value
* main is a function

```javascript
define function main () {
  var i = 2;
  if (i == 1) {
    g();
  } else if (i == 2) {
    f();
  } else {
    h();
  }
  return true;
}
```

## conditionals
* booleans are `true` or `false`
* relations are `<` or `==` or `>` or `<=` or `>=`
  * `1 == 1` or `1 < 2`
  * `x < y`
  * return `true` or `false`
* logical combiners like `and` and `or` and `not`
  * allow you to combine to form larger conditions such as `i < 10 and i > 5`
* conditions are things that are booleans
* if -- `if (condition) { ... }`
* else -- `if (condition) { ... } else { ... }`
* else if -- `if (condition) { ... } else if (condition) { ... }`

```javascript
if (x < 0) {
  ...
} else if (x > 0) {
  ...
} else {
  ...
}
```

## loops

Loop allow you to execute code repeatedly.  The while form executes a code block while its condition evaluates to true:

* while -- `while (condition) { statement; ... }`

For example, you can do `n` pushups using a while loop as follows:

```javascript
var i = 0;
while (i < n) {
  pushUp();
  i = i + 1;
}
```

where you have a variable `i` that is checked to see if it is less than `n` and if so the code block is executed along with incrementing `i`.
This style of loop can be abbreviated with a `for` loop as follows:

```javascript
var i = 0;
if (i < n) {
  pushUp();
  i = i + 1;
  if (i < n) {
    pushUp();
    i = i + 1;
    ...
  }
}
```

We can write this type of while loop more succinctly using a for loop:

```javascript
for (var i = 0; i < n; i = i + 1) { 
  ... 
}
```

where in the body `i` is bound to its value `0, 1, ..., n - 1`

Give me `n` pushups using a for loop:

```javascript
for (var i = 0; i < n; i = i + 1) {
  pushUp();
}
```

Say we want to place screws at `-1` and `1`:

```javascript
var screw = cylinder({ r: 1, h: 4, center: true });
var a = screw.translate([-1, 0, 0]);
var b = screw.translate([ 1, 0, 0]);
```

we could do this with the following for loop:

```javascript
for (var x = -1; x <= 1; x = x + 2) {
  var s = screw.translate([x, 0, 0]);
}
```

in order to screw in the corners:

```javascript
var s00 = screw.translate([-1, -1, 0]);
var s01 = screw.translate([-1,  1, 0]);
var s10 = screw.translate([ 1, -1, 0]);
var s11 = screw.translate([ 1,  1, 0]);
```

we need a nested loop for x and y:

```javascript
for (var x = -1; x <= 1; x = x + 2) {
  for (var y = -1; y <= 1; y = y + 2) {
    var s = screw.translate([x, y, 0]);
  }
}
```

which is like doing all combinations of x and y as follows:

```javascript
[-1,1] x [-1,1]
```

## arrays
* `[]` -- `var a = []`
* `[n m]` -- `var a = [n, m]`
* push -- `a.push(o)`
* union -- `union(a)`

Create array of holes:

```javascript
var hole = cylinder(...);
var holes = [];
for (var x = -1; x <= 1; x = x + 2) {
  holes.push(hole.translate([x,0,0]));
}
return union(holes);
```

Use a more descriptive name for number of shapes:

```javascript
var n = 3;
var shapes = [];
for (var i = 0; i < n; i = i + 1) {
  shapes.push(cube({size: i + 1, center: true}).translate([i * 2,0,0])); 
}
return union(shapes);
```

Split out x:

```javascript
var numShapes = 3;
var shapes = [];
for (var i = 0; i < numShapes; i = i + 1) {
  var x = i * 2;
  shapes.push(cube({size: i + 1, center: true}).translate([x,0,0])); 
}
return union(shapes);
```
If statement inside loop:

```javascript
var numShapes = 3;
var shapes = [];
for (var i = 0; i < numShapes; i = i + 1) {
  var x;
  if (i == 1) { x = i * 2; } else { x = i; }
  var shape = cube({size: i + 1, center: true}).translate([x,0,0]);
  shapes.push(shape); 
}
return union(shapes);
```

# homework

* write a loop to create multiple shapes using `for` loop and `array`
* write a conditional to do something different for the even indices in loop
  * you can test for even using the remainder function -- `(i % 2) == 0`
* redo holes with nested `for` loop and `array`
* make your own fun art with loops
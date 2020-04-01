## syntax
* any character
* whitespace not important
* reserve words like `for`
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
* main is one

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
  * return `true` or `false`
* logical combiners like `and` and `or` and `not`
  * allow you to combine to form larger conditions such as `i < 10 and i > 5`
* conditions are things that are booleans
* if -- `if (condition) { ... }`
* else -- `if (condition) { ... } else { ... }`
* else if -- `if (condition) { ... } else if (condition) { ... }`

## loops
* while -- `while (condition) { ... }`
* for -- `for (var i = 0; i < n; i = i + 1) { ... }`
  * in body `i` is bound to its value `0, 1, ..., n - 1`
* break -- to prematurely exit code

Give me `n` pushups:

```javascript
for (var i = 0; i < n; i = i + 1) {
  pushUp();
}
```

which is the same as 

```javascript
var i = 0;
if (i < 10) {
  pushUp();
  i = i + 1;
  if (i < 10) {
    pushUp();
    i = i + 1;
    ...
  }
}
```

Say we want to screw at `-1` and `1`:

```javascript
screw-at(-1);
screw-at(1);
```

we could do this with the following for loop:

```javascript
for (var x = -1; x <= 1; x = x + 2) {
  screw-at(x);
}
```

in order to screw in the corners:

```javascript
screw-at(-1,-1);
screw-at(-1,1);
screw-at(1,-1);
screw-at(1,1);
```

we need a nested loop for x and y:

```javascript
for (var x = -1; x <= 1; x = x + 2) {
  for (var y = -1; y <= 1; y = y + 2) {
    screw-at(x, y);
  }
}
```

which is like doing all combinations of x and y as follows:

```javascript
[-1,1] x [-1,1]
```

Now it turns out that for loops like:

```javascript
for (var x = -1; x <= 1; x = x + 2) {
  screws-at(x);
}
```

are the same as a while loop with extras like this:

```javascript
var x = -1;
while (x <= 1) {
  screws-at(x);
  x = x + 2;
}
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

* write loop to create multiple shapes using `for` loop and `array`
* write a conditional to do something different for a particular value in loop
* redo holes with nested `for` loop and `array`
* make your own fun art with loops
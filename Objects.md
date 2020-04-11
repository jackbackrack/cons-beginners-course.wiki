# Properties and Construction
* objects have properties that are given at construction time
* objects can be constructed using curly braces
  * `{r: 1, h: 2}` constructs an object 
    * with `r` property and `h` property equal to `1` and `2` respectively
  * they contain keyword value pairs
* property values can be accessed using `dot` syntax
  * `c.h` accesses the `h` field of the `c` object

```javascript
const v = {x: 1, y: 2};
return cube({ size: v.x, center: true });
```

# Methods
* objects can have methods defined on them that are actions like functions directed at the objects
  * shapes have the `translate` and `scale` methods
* you use the dot syntax to apply them
  * they take arguments after the method name
  * for example `shape.translate([1, 2, 3])` translates the `shape`

```javascript
const c = cube({ center: true });
return c.translate([v.x, 0, 0]);
```

# Vector2D and Vector3D
* vectors are objects with coordinate values as fields
  * their fields are `x`, `y`, and `z` for Vector3D
* vectors can be operated on just like numbers
  * you can add vectors using `plus` and subtract them 
  * `minus` -- `a.minus(b)` -- which is the same as `{x: a.x - b.x, y: a.y - a.y}`

```javascript
const v1 = {x: 1, y: 2};
const v2 = {x: 2, y: 3};
const v = v1.minus(v2);
return c.translate([v.x, v.y, v.z]);
```

# Homework
* write a function that converts vectors to arrays
* rewrite vector minus example above using your function
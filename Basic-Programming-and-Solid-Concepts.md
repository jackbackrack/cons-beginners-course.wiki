# OpenJSCAD

```javascript
define function main () {
  return cube({ center: true }).scale([8, 16, 4]);
}
```

# Programming Basics

* words and syntax
  * letters form words
  * words form basic forms like expressions and statements
* values  -- nouns of language
  * numbers -- `1` and `1.5` 
  * booleans -- `true` and `false`
  * vectors -- `[1, 2, 3]`
  * objects -- `{size: 1, center: true}`
* variables     -- bound to some value
* primitives    -- do some action on object
  * verbs of language
* calls         -- invoke primitive on object
  * dot          -- `square.translate([1, 0, 0])`  == do translate on square
  * straight     -- `square(1)` == construct square of size 1

# 3D Basics

* axes          -- one of xyz
* coordinates   -- all axes
* points        -- place in space
  * `[x y z]`
* dimensions    -- sizes of xyz
  * 2d vs 3d
* vector        -- direction and magnitude
  * from `[0, 0, 0]`
  * magnitude is length
* basic shapes
  * 2d
    * rectangle   -- width x height
    * circle      -- diameter
  * 3d
    * cube        -- `cube({ center: true })`
    * sphere      -- `sphere({ center: true})`
    * cylinder    -- `cylinder({ r: xy, h: z, center: true })`
* transformations
  * translate  -- `shape.translate([x, y, z])` -- move by vector
  * scale      -- `shape.scale(fac)` or `shape.scale([x, y, z])` -- magnify either uniformly or by dimensions
  * rotate     -- `shape.rotateX(degrees)` -- around an axis
* basic operations
  * union        -- `union(shape, ...)` -- like adding
  * intersection -- `intersection(shape, ...)` -- in both shapes
  * difference   -- `difference(shape, ...)` -- like subtracting or removing

# OpenJSCad

* [openjscad](www.openjscad.org)
* setup
  * view in center
  * code on right -- `function main () { body ... }`
  * docs on left
* body is 
  * series of statements separated by semicolons
  * last statement is return expression;
* to code and visualize in browser
  * edit body
  * hit shift-return to evaluate
  * use mouse to spin and zoom
* using VSCode use files and drag to bottom left corner of OpenJSCad page

# Examples

* basic shapes
* transformations
* set operations

# Expressions

* variables -- hold values and can be reassigned
  * define -- `var x`
  * assign -- `x = 10`
  * define + assign -- `var x = 10`

# Functions

* define with `function name (parameters ...) { body ... }`
* call with `name(arguments ...)`

# Homework

* create a file for each item using VSCode and save
* board of dimensions 8x x 16y x 4z
* box of dimensions 8x x 8y x 8z x 2t where t = thickness
  * using difference
  * using 6 different pieces
  * using one piece transformed six ways
* box of dimensions 8x x 16y x 4z x 1t where t = thickness
  * using three pieces from workbench rotated and translated into placee
* board with screw holes of diameter 1 removed at corners 2 from corner
  * using cylinder -- `cylinder({r: 1, h: 2, center: true})`
* something of your own creation

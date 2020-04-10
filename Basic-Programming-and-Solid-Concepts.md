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
  * arrays -- `[1, 2, 3]`
  * objects -- `{size: 1, center: true}`
* variables     -- name values
  * defined -- `var a = 1`
  * evaluated -- `a`
  * reassigned -- `a = 2`
* primitives    -- verbs of language
  * do some action on objects -- `1 + 2`
* calls         -- invoke primitive on object
  * dot          -- `square.translate([1, 0, 0])`  == do translate on square
  * straight     -- `square(1)` == construct square of size 1

# OpenJSCad

* Solid Geometry in JavaScript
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

# 3D Basics

* axes          -- one of x, y, or z
* vectors       -- place in space
  * `{x: 1, y: 2, z: 3}`
  * direction from `{x: 0, y: 0, z: 0}`
  * magnitude is length
* dimensions    -- values for Xyz using an Array
  * `[3, 4]`    -- 2D 
  * `[4, 5, 8]` -- 3D
* basic 3D shapes
  * cube        -- `cube({ center: true })`
  * sphere      -- `sphere({ center: true})`
  * cylinder    -- `cylinder({ r: xy, h: z, center: true })`
* transformations
  * translate  -- `shape.translate([x, y, z])` -- move by vector
  * scale      -- `shape.scale(fac)` or `shape.scale([x, y, z])` -- magnify either uniformly or by dimensions
  * rotate     -- `shape.rotateX(degrees)` -- around an axis
* basic operations
  * union        -- `union(shape, ...)` -- like adding space
  * intersection -- `intersection(shape, ...)` -- overlap of both shapes
  * difference   -- `difference(shape, ...)` -- like subtracting or removing

# Expressions

* variables -- hold values and can be reassigned
  * define -- `var x`
  * evaluate -- `x`
  * assign -- `x = 10`
  * define + assign -- `var x = 10`

# Homework

* create a file for each item using VSCode and save
* board of dimensions 8x x 16y x 4z
* box of dimensions 8x x 8y x 8z x 2t where t = thickness
  * using difference
  * using 6 different pieces
  * using one piece transformed six ways
* box of dimensions 8x x 16y x 4z x 1t where t = thickness
  * using three pieces from workbench rotated and translated into place
* board with screw holes of diameter 1 removed at corners 2 from corner
  * using cylinder -- `cylinder({r: 1, h: 2, center: true})`
* something of your own creation

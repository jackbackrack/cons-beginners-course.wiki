# Programming Basics

* words and syntax
  * letters form words
  * words form basic forms
* values  -- nouns of language
  * literals     -- numbers
  * objects      -- shapes
* variables     -- bound to some value
* primitives    -- do some action on object
  * verbs of language
* calls         -- invoke primitive on object
  * dot          -- `square.translate(1)`  == do translate on square
  * straight     -- `square(1)` == construct square of size a

# 3d basics

* axes          -- one of xyz
* coordinates   -- all axes
* points        -- place in space
  * `[x y z]`
* dimensions    -- sizes of xyz
  * 2d vs 3d
* vector        -- direction and magnitude
  * from `[0, 0, 0]`
* basic shapes
  * 2d
    * rectangle   -- width x height
    * circle      -- diameter
  * 3d
    * cube        -- width x height x depth xyz
    * cylinder    -- diameter x height
* transformations
  * translate  -- move by vector
  * scale      -- magnify either uniformly or by dimensions
  * rotate     -- around an axis
* basic operations
  * union       
  * intersection
  * difference

# OpenJSCad

* [openjscad](www.openjscad.org)
* `function main () { ... }`
* edit body
* hit shift-return to evaluate
* use mouse to spin and zoom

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

* save your work with copy / paste into file
* board of dimensions 8x x 16y x 4z
* box of dimensions 8x x 8y x 8z x 2t where t = thickness
  * using difference
  * using 6 pieces
* box of dimensions 8x x 16y x 4z x 1t where t = thickness
* board with screw holes of diameter 1 removed at corners 2 from corner
  * using cylinder
* something of your own creation
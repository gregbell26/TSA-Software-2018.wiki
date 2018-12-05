
**[Animate.js](https://github.com/TriHardStudios/TSA-Software-2018/blob/master/animate.js)** - core code of movement and stuff for animation

Function animate - Updates the camera and all shapes to the current variables i.e. setting the cameras X position to the variable xPosition


**[Initial.js](https://github.com/TriHardStudios/TSA-Software-2018/blob/master/initial.js)** - Initializes most variables, then loads in any saved shape data or creates 2 preset squares

---All variables---

(bool) animation running - Self explanatory

() animation timer - **NI**

(int) selected shape - The index of the selected shape (in shapes[])

(obj) scene - The THREE.Scene, object

(obj) camera - The THREE camera object

(obj[]) shapes - Array of shape objects, stores all created shapes

(int[][]) scales - 2D Array for shape scaling, row 0 is x scale, 1 is y, 2 is x, col is shapes index in shapes[]

([]) keyFrames - Array for animation key frames NOTE: figure out how implemented

(obj[]) borders - Array of border objects? for borders of shapes


**[Shapes.js](https://github.com/TriHardStudios/TSA-Software-2018/blob/master/shapes.js)** - For all functions that change shape values

moveShape(dimention, value) - Moves a shape value units in the direction of dimension: x=0, y=1, x=2

rotateShape(dimension, value) - Rotates the selected shape value degrees in the direction of dimension x=0, y=1, x=2

cubeDimension(dimension, value) - scales the selected shapes in dimension x=0, y=1, x=2 by value

removeShape() - removes the currently selected shape

function borderChange(value) - Sets the border to value in (in what, hex?) **NI**


**[toBeSorted.js](https://github.com/TriHardStudios/TSA-Software-2018/blob/master/toBeSorted.js)** - For all functions and variables declarations that haven't yet been moved to another area

function toggleColorBorder(checked) - if checked is true turns on the border, if not then turns it off

---All variables---

(int) xPosition - camera position x

(int) yPosition - camera position y

(int) zPosition - camera position z

(int) xStart - NI

(int) yStart - NI

(int) xPosStart - the cameras start position x

(int) yPosStart - the cameras start position y

(bool) mouseDown - if the mouse has moved downwards last

--Script-- Manages view changing with the mouse


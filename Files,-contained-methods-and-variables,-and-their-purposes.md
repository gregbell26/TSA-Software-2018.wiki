
**[Animate.js](https://github.com/TriHardStudios/TSA-Software-2018/blob/master/animate.js)** - Jordan
variable Animate

.

**[Initial.js](https://github.com/TriHardStudios/TSA-Software-2018/blob/master/initial.js)** - Initializes most variables, then loads in any saved shape data or creates 2 preset squares

---All variables---

(bool) animation running - Self explanatory

() animation timer - NI

(int) selected shape - The index of the selected shape (in shapes[])

(obj) scene - The THREE.Scene, object

(obj) camera - The THREE camera object

(obj[]) shapes - Array of shape objects, stores all created shapes

(int[][]) scales - 2D Array for shape scaling, row 0 is x scale, 1 is y, 2 is x, col is shapes index in shapes[]

([]) keyFrames - Array for animation key frames NOTE: figure out how implemented

(obj[]) borders - Array of border objects? for borders of shapes

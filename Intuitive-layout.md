Experimenting over a more intuitive layout algorithm than web/css...

Rules of positioning

* We start from an empty area. Let's call it `root area`. Inside an `area` we can put `blocks`.
* Blocks can have a weight. The weight can be defined towards any direction (top|bottom|left|right). Blocks will actually fall into position.
* Items have a disposition of airy|rigid|fluid. Airy blocks tend to occupy all space (rectangle ?) in the position they are first located. 'rigid' parts will mostly `fall`. `fluid` parts will fall but will allow `rigid` parts inside them.
* Each block defines a new internal area. The borders of the block will totally isolate what's going inside the block. We run the same algorithm inside the block.
* An area should have its own properties.
* The blocks are initially placed inside an area. The order in which they are placed matters. The position (point) where they are placed matters too. An airy block may occupy different areas depending on the actual point we 'inject' it into.
* Fluid parts have a depth.
* Rigid parts can also `float` on fluid parts. Fluid parts will be handy spacers.
* TODO `lonely`.

## Examples

### A modal window with three equally spaced button at the bottom

The area is empty. A fluid that falls downwards is poured inside it. The fluid has depth of 1 (line, since we're in text mode). Three rigid,lonely,floater buttons are thrown inside it. The buttons will fall to the bottom but will float over the fluid. Since the buttons are `lonely` they should be spaced apart equaly. TODO the buttons should be attracted together somehow but repelled from the walls the area. how ???

## Programmable positionting


 

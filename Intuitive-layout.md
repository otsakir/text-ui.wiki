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

rootArea = ui.createRootArea()

// create and place top menu
topMenuBlock = ui.createBlock({type:'fluid', gravity:'top', depth:1})
rootArea.place(topMenuBlock, 'center')

// create area for channels to the left. Since the top is already occupied the channels' top will align to the bottom of the topMenu.
leftBlock = ui.createBlock({type:'fluid',gravity:'left',depth:10})
rootArea.place(leftBlock) // places at the center

// create the commandline at the bottom
commandBlock = ui.createBlock({type:"fluid", gravity: "down", depth: 3})
rootArea.place(commandBlock)

// the rest of the area is left for the chat content
chatBlock = ui.createBlock({type:"airy"})
rootArea.place(chatBlock)

## Implementation

### Structures (classes)

Area
{
	x0,y0  // coordinates inside parent area
	width
	height
	blocks: []
	place(Block)
		
	// each placed component registers its sides to the following arrays, sorted.
	topSides: []
	rightSides: []
	bottomSides: []
	leftSides: []
}

Block
{
	create(x0,y0,width,height)
	topSide, rightSide, bottomSide, leftSide
}

/*
	The order of the points of the Side is important. While moving from point 1
	to 2, to the left is the external of the block and to the right is the 
	internal area of the block. 
*/
Side 
{
	x1,y1
	x2,y2
}



### Falling algorithm (liquids)

Rigid and fluid items fall when there their `gravity` property is set. For fluids, falling is implemented like the following: 
1. A linear path is calculated from the position inside the area where the block was added to the direction of the gravity. Let's say we have gravity pulling from the left. All blocks of the area are enumerated and their right side X is checked. If that side is to the right of the starting  position (or is at the same X) the block is ignored. We sort the rest from nearest to farthest (X-wise). We start checking for intersections. Since we're talking about rectangles we only need to check the Y of the starting point against the vertical limits of the block. If an intersection is encountered we run the splash() algorithm. We still need to solve how the left side of the area will be taken into accounts (besided blocks inside the parent area).

### Splash algorithm

That's what happens when a fluid falls on a rigid surface. The point of colision is used as a starting point and the surface path is followed first to the top, then to the bottom. We check for intersections until the ends of the surface. Once we're past them (one pixel) and since no intersection occured. we resume the efort to continue falling. Fack to the falling algorithm. If an intersection was found we check the other direction. If we still find no exit we're at the lowest level the fluid can fall. The fluid will build up its depth here.

### Fluid fixation

Once falling and splashing is done (we're talking about a point), the fluid should spread on the base. Splashing algorithm should return the two limits it found. That's where the fluid will build up. The fluid builds up as a line moving 'upwards' (upwards against gravity). We go through the are for blocks that are in the way. Checking their left side now. Sorting from nearest to farthest. If any floaters are found they should stay afloat i.e. pushed upwards. When the rising line reaches the fluids depth we're done. 

### Falling algorithm (rigids)

In general, rigids will fall until a rigid surface is found in their way. Instead of falling like the liquids do, they fall as a line. So, we still enumerate the blocks (their right sides). We will worry about only those that are to the left. We check the top of the moving line against the bottom coords of the checked block. And the bottom of the moving line against the top coords of the checked block. We eliminite those that are for sure out of the way. We work from nearest to fartherst. If any collision is found we got a settling point. We move the block right over the settling line. We now that there are no obstables. If there are any objects over the moved block they should be re-evaluated.They need to fall too. From nearest to farthest.  

### Moving and Contacting

When things fall, they `move`. When that happens we need to re-evaluate stuff. We need to keep track which blocks are in contact. After the final location of the block has been determined (and we've affirmed that the path is free to make the move) the area is checked for contacts. the algorithm checks the sides of the moved block. Tries to find sides of other blocks. For the bottom side of the moved block we search for top sides of the resident blocks. 

 


 


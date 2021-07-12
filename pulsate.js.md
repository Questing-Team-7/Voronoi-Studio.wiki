# General Concepts

## What the heck is a Voronoi Diagram Anyway?
Well, to quote [wikipedia](https://en.wikipedia.org/wiki/Voronoi_diagram), it's
> a partition of a plane into regions close to each of a given set of objects. In the simplest case, these objects are just finitely many points in the plane (called seeds, sites, or generators). For each seed there is a corresponding region, called a Voronoi cell, consisting of all points of the plane closer to that seed than to any other. The Voronoi diagram of a set of points is dual to its Delaunay triangulation. 

To put it more plainly: if we put a bunch of dots on a piece of paper, canvas, or any other 2D surface, each dot will have a cell that contains everywhere on the 2D surface that's closer to it than any other dot, and for every such diagram, there is a corresponding [Delaunay triangulation](https://en.wikipedia.org/wiki/Delaunay_triangulation#Relationship_with_the_Voronoi_diagram).
### Why does this matter?
Well, for one thing, it means that the cells we see don't really exist as far as the computer is concerned. We simply feed the library we are using ([d3-delaunay](https://github.com/d3/d3-delaunay)) a set of coordinates for a series of points, and it will calculate the boundaries of the vertices/corners of the cells when we ask. It can trace these boundaries for us, either for [the entire diagram](https://github.com/d3/d3-delaunay#voronoi_render), or [individually](https://github.com/d3/d3-delaunay#voronoi_renderCell), and it can figure out [which cell contains a given point (such as a mouse click location) belongs to](https://github.com/d3/d3-delaunay#delaunay_find), but if you want to manipulate the cells, you can't do so directly. Instead, you have to manipulate the points that the cells are derived from.

## On the use of a generator function
## Or: Why are you exporting an object that only contains a method, and was does that method have a star in front of it???
The thing about video, animation, any movement on a screen, is that it is a trick of the eye. If you see a series of still images fast enough, your brain will fill in the gaps between them, creating the illusion of motion. The old CRT monitors and TVs would actually just fire a moving beam of electrons at the screen, drawing one pixel at a time, row by row, fast enough that the human eye didn't notice the gaps, though I believe our current LCD monitors work differently, and update the screen all at once. Most monitors today are 60 Hz, meaning they update 60 times per second, though high end ones will update twice as often, 120 times per second
### Why does this matter? You haven't even said anything about generator functions!
Because if we want the illusion of motion, we have to draw a series of still images fast enough that our brain fills in the gaps. Ideally, we draw them faster than the user's monitor refreshes, for the smoothest motion possible. That means at least every 16 ms for a 60 Hz monitor, and at least once every 8 ms for a 120 Hz monitor. We also have to keep doing this indefinitely, or our animation will stop. Generator functions, when combined with intervals, allow us to do these things.

A [generator function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/function*) is declared with a *, either as `function*`, or as `*methodName` when inside object. When invoked, a generator function returns a [generator object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Generator) which has, among other things, a method called `next()`. When invoked for the first time, `next()` starts at the top of the function declared with `function*` and runs until it encounters the `yield` keyword, which functions similarly to `return`, as both yield control back to the point where they were invoked while returning whatever value follows them. The key difference is that, the next time `next()` is invoked, it will pick up at the `yield` statement it encountered, and continue running through the function until it encounters another `yield`. We contain all the logic related to updating and drawing our Voronois inside of a `while(true)` loop that ends with a `yield`, so each time we invoke `next()`, we will create and draw a new Voronoi. By using `setInterval`, we can do this regularly and indefinitely, thus creating an animation.

## i&1?
`i & 1` uses the [bitwise AND function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Bitwise_AND) to figure out if a number is even or odd. Evens return `0` and odds return `1`, and we can use the fact that `0` is falsey and `1` is truthy to construct ternaries that predictably alternate based on their indexed position. This is important because our points are stored in a flat array of x and y coordinates, i.e.: [x<sub>0</sub>, y<sub>0</sub>, x<sub>1</sub>, y<sub>1</sub>, x<sub>2</sub>, y<sub>2</sub>, ...x<sub>_n_</sub>, y<sub>_n_</sub>]. Using the `i ? 1` ternaries allows us to have alternate code execute for x and y coordinates and velocities, while being more performant than `%2`, which is important when we potentially want to render a full Voronoi in under 8 ms.

***
# The Single Execution Per Voronoi Code

## Getting context
```js
const canvas = d3.select(selector);
const context = canvas.node().getContext("2d");
```
selects the appropriate canvas element based on the id we pass in, and then saves the [canvas context](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D), which contains the methods necessary for drawing to the canvas element.

## Making patterns
```js
	const patterns = [];

	artData.forEach((painting, index) => {
		//make a pattern out of each image in artData
		const image = new Image(); //make an <img> element
		image.src = painting.primaryImageSmall; //set it's source to the painting's url
		image.onload = function () {
			//when it loads
			patterns[index] = context.createPattern(image, "repeat"); //create a new canvas patter, and save it to the patterns array
		};
	});
```
initializes an empty array to hold [canvas patterns](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/createPattern), which we will use to fill in the individual cells in our Voronoi diagram. For each piece of art in the artData argument, we create a [new html image node](https://developer.mozilla.org/en-US/docs/Web/API/HTMLImageElement), and then set its source to the appropriate URL. Once the image is loaded from this URL, we then create the pattern, and store it within the patterns array for later use.

## Initializing Positions and Velocities
```js
	const positions = Float64Array.from(
		{ length: cellCount * 2 }, //create an array of alternating x and y coordinates
		(_, i) => Math.random() * (i & 1 ? height : width) //that are between 0 and heigh and width, respectively
	);
```
creates a new [array of 64 bit numbers](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Float64Array/Float64Array) (normally we work with 32 bit numbers, so this gives us more precision), with twice as many indices as we have cells, since each cell needs an index for its x coordinate and one for its y coordinate. It initializes these positions to be anywhere within the canvas's area, making use of the ternary we [previously discussed](https://github.com/Questing-Team-7/Voronoi-Studio/wiki/pulsate.js/#i1).
```js
const velocities = new Float64Array(cellCount * 2);
```
does the same thing to create an array of velocities, but initializes them all to `0`

## The First Voronoi
is created from our array of position coordinates via
```js
	const voronoi = new d3.Delaunay(positions).voronoi([
		0.5,
		0.5,
		width - 0.5,
		height - 0.5,
	]);
```
The array we pass as an argument to `.voronoi()` is the minimum and maximum x and y values we want to include in our cells, which is necessary, since [some cells on the edge of a Voronoi diagram are infinite](https://observablehq.com/@mbostock/to-infinity-and-back-again) and, sadly, we don't have infinite memory to contain them.

***
# The `while(true)` Loop, i.e. The Repetitive Code

## The First `for` Loop
```js
		for (let i = 0; i < positions.length; ++i) {
```
lets us iterate over every position _and_ every velocity, allowing us to update both once per draw cycle

### Positions
```js
positions[i] += velocities[i];
```
changes each position based on the appropriate velocity

### Handling Points that go out of bounds

```js
const size = i & 1 ? height : width;
```
uses [a ternary](https://github.com/Questing-Team-7/Voronoi-Studio/wiki/pulsate.js/#i1) to save the appropriate dimension to a variable so that
```js
			if (positions[i] < 0) {
				positions[i] *= -1;
				velocities[i] *= -1;
			} else if (positions[i] > size) {
				positions[i] = 2 * size - positions[i];
				velocities[i] *= -1;
			}
```
can appropriately reflect our points off the edges of our canvas. We multiply the corresponding velocity by `-1` to reverse the point's direction so that it doesn't keep running into the edge, which had been causing the points to get stuck in corners. We multiply the positions by `-1` when they're `< 0` to mirror them over the edge they crossed over. `2 * size - positions[i]` is actually the simplified form of `size - (positions[i] - size)`, which uses `positions[i] - size` to find out how far the point is out of bounds, and then subtracts it from `size` to put it back in bounds, mirrored over the edge it crossed.

#### The alternate code block
```js
if (positions[i] < 0) positions[i] += size;		
else if (positions[i] > size) positions[i] -= size;
```
causes points to wrap around to the other side of the canvas, adding the appropriate dimension if they became negative, meaning they are too small, or subtracting it if they've gone over the maximum boundary.

### Changing Velocities
```js
velocities[i] += 0.15 * (Math.random() - 0.5) - 0.01 * velocities[i]; 
```
can be generalized to `velocities[i] += c * (Math.random() - 0.5) - k * velocities[i]`

The important part about `Math.random() - 0.5` is that it averages out to `0`. If it didn't, points would, on average, drift towards either the top-left or bottom-right corners of the canvas. `c` is used to control the speed. The higher it is, the more potential pixels a point can move per draw cycle. `k * velocities[i]* helps set a max speed, and acts as a sort of equivalent to friction. Without it, some points would be able to accelerate to incredible speeds with lucky runs at the `Math.random()` casino, and we don't want that. The way the equation is written now ensures that the maximum speed a point can obtain in any given direction is `c/2k`. If `k` is too high, cells sort of vibrate in place, unable to gain any momentum. Too low, and there is a noticeable acceleration over the first few seconds, as points approach the maximum velocity allowed by the constants.

## The Second `for` Loop
`for (let i = 0; i < cellCount; i++) {`
loops over every cell we have. This loop is where we fill them in with the appropriate art. But first, 
### `voronoi.update()`
updates our Voronoi diagram, now that we've altered the coordinates of all of our points.

###`context.fillStyle = patterns[i % patterns.length]`
sets our [fill style](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/fillStyle) to the corresponding painting we saved in our [patterns array](https://github.com/Questing-Team-7/Voronoi-Studio/wiki/pulsate.js/#making-patterns). This is equivalent to setting our paint color in photoshop
### `context.beginPath()`
initializes a [new path](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/beginPath) for us. Then
### `voronoi.renderCell(i, context)`
loads our current cell into it. This is like making a selection in photoshop. Finally
### `context.fill()`
fills the cell we just traced with our chosen patter, just like using the paint bucket tool on a selection in photoshop

## Finally
we `yield context.canvas;` and return to the component that invoked pulsate.js in the first place
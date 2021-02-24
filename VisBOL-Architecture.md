VisBOL's codebase practices a strict separation between the [back-end](https://github.com/VisBOL/visbol2/tree/master/backend) and the [front-end](https://github.com/VisBOL/visbol2/tree/master/frontend). The back-end parses SBOL files and extracts relevant data needed to visualize the genetic circuit. The front-end is a [React](https://reactjs.org/) component that uses the data produced by the back-end to render a visualization of the circuit in the form of an SVG.

## [Back-end](https://github.com/VisBOL/visbol2/tree/master/backend)

There are **two major functions exported** from the back-end - [createDisplay](https://github.com/VisBOL/visbol2/blob/master/backend/createDisplay.js) and [prepareDisplay](https://github.com/VisBOL/visbol2/blob/master/backend/lib/design/prepareDisplay.js). To see how these functions are used, visit [this documentation](https://github.com/VisBOL/visbol2/wiki/Using-VisBOL-in-a-Project) on how to use VisBOL in a project.

### [createDisplay](https://github.com/VisBOL/visbol2/blob/master/backend/createDisplay.js)
**createDisplay** is a Javascript function which takes in SBOL (in the form of a string) and generates a Javascript
Promise object. If the SBOL is able to be parsed without any errors, this Promise will resolve as a "display list". This display
list is an array of Javascript objects that represent the components (and the parts) of the genetic circuit represented by the SBOL.

### [prepareDisplay](https://github.com/VisBOL/visbol2/blob/master/backend/lib/design/prepareDisplay.js)
**prepareDisplay** is a Javascript function which takes in a display list (see createDisplay explanation above) and generates a
Javascript object that VisBOL's front-end uses to generate a visualization (see Front-end section below).

## [Front-end]()
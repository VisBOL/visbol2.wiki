VisBOL's codebase practices a strict separation between the [back-end](https://github.com/VisBOL/visbol2/tree/master/backend) and the [front-end](https://github.com/VisBOL/visbol2/tree/master/frontend). The back-end parses SBOL files and extracts relevant data needed to visualize the genetic circuit. The front-end is a [React](https://reactjs.org/) component that uses the data produced by the back-end to render a visualization of the circuit in the form of an SVG.

## [Back-end](https://github.com/VisBOL/visbol2/tree/master/backend)

### Exported Functions

There are **two major functions exported** from the back-end - [createDisplay](https://github.com/VisBOL/visbol2/blob/master/backend/createDisplay.js) and [prepareDisplay](https://github.com/VisBOL/visbol2/blob/master/backend/lib/design/prepareDisplay.js). To see how these functions are used, visit [this documentation](https://github.com/VisBOL/visbol2/wiki/Using-VisBOL-in-a-Project) on how to use VisBOL in a project.

#### [createDisplay](https://github.com/VisBOL/visbol2/blob/master/backend/createDisplay.js)
**createDisplay** is a Javascript function which takes in SBOL (in the form of a string) and generates a Javascript
Promise object. If the SBOL is able to be parsed without any errors, this Promise will resolve as a "display list". This display
list is an array of Javascript objects that represent the components (and the parts) of the genetic circuit represented by the SBOL.

#### [prepareDisplay](https://github.com/VisBOL/visbol2/blob/master/backend/lib/design/prepareDisplay.js)
**prepareDisplay** is a Javascript function which takes in a display list (see createDisplay explanation above) and generates a
Javascript object that VisBOL's front-end uses to generate a visualization (see Front-end section below).

### Parametric SVGs

In the process of preparing the display (see prepareDisplay method description above), VisBOL's back-end maps parts in the genetic circuit to their corresponding Parametric SVGs. The library of these Parametric SVGs can be found [here](https://github.com/VisBOL/visbol2/tree/master/backend/lib/svg_server). As development continues, we plan to phase out this hard-coded library by subscribing to a "Parametric SVG server" that will supply genetic parts that adhere to the latest [SBOL Visual](https://sbolstandard.org/visual-glyphs/) specifications.

## [Front-end](https://github.com/VisBOL/visbol2/tree/master/frontend)

VisBOL's front-end was built using [React](https://reactjs.org/). It utilizes a number of custom React components to generate a visualization of a genetic circuit in the form of an SVG.

### React Components

#### [Rendering](https://github.com/VisBOL/visbol2/blob/master/frontend/lib/Rendering.js)
This is the top-level React component for VisBOL's front-end. It assembles all of the part, interaction, and backbone glyphs together.

#### [GlyphRenderer](https://github.com/VisBOL/visbol2/blob/master/frontend/lib/GlyphRenderer.js)
This component renders glyphs in their correct location based on the svg and coordinates provided as props.

#### [HookRenderer](https://github.com/VisBOL/visbol2/blob/master/frontend/lib/HookRenderer.js)
This component renders interaction arrows in their corresponding locations.

#### [Backbone](https://github.com/VisBOL/visbol2/blob/master/frontend/lib/Backbone.js)
This component renders the backbone (or multiple backbones) for the circuit(s).

#### [Navigator](https://github.com/VisBOL/visbol2/blob/master/frontend/lib/Navigator.js)
This component renders the "VisBOL Navigator", which allows users to adjust the scale of the visualization.

### Rendering Properties

"Properties" of the rendering, such as the font-size and font of part labels, the distance between interactions, the length of part links along the backbone, and the maximum length of labels, are set in the [properties.js](https://github.com/VisBOL/visbol2/blob/master/frontend/lib/properties.js) file.
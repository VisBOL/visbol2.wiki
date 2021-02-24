There are **three main steps** to use VisBOL in your web-based project.

**Important Note:** VisBOL is implemented in JavaScript. Thus, for the following three steps, we will assume that the developer is developing in JavaScript.

## Step 1: Create a backing data structure (display list) that represents an SBOL file
Pass an SBOL file in the form of a string to the back-end's [createDisplay](https://github.com/VisBOL/visbol2/blob/master/backend/createDisplay.js) function. This function returns a [JavaScript Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise), which will resolve as a "display list" (the backing data structure) that will be used to render the SBOL file.<br/>
`import { createDisplay } from 'visbol'`<br/>
`const getDisplayListPromise = createDisplay(<SBOL string here>);`<br/>

## Step 2: Prepare a JSON object that will be passed to VisBOL's front-end
Pass the display list obtained from the promise returned by VisBOL's [createDisplay](https://github.com/VisBOL/visbol2/blob/master/backend/createDisplay.js) function (see step 1 above) to VisBOL's [prepareDisplay](https://github.com/VisBOL/visbol2/blob/master/backend/lib/design/prepareDisplay.js) function. This function will return a JSON object that we will pass to VisBOL's front-end renderer component:<br/>
`import { prepareDisplay } from 'visbol'`<br/>
`var preparedDisplay = {};`<br/>
`getDisplayListPromise.then(displayList => {preparedDisplay = prepareDisplay(displayList)});`<br/>

## Step 3: Pass the prepared JSON (from Step 2) as a prop to VisBOL's front-end

VisBOL 2's front-end is a [React](https://reactjs.org/) component. 

**If your project is React-based**, simply pass the JSON object created in step 2 as the **display** prop to the component:<br/>
`import FrontEnd from 'visbol-react'`<br/>
In the React component where VisBOL rendering should be placed:<br/>
`<FrontEnd display={preparedDisplay} />`<br/>
Note: `preparedDisplay` is the JSON object we created in step 2.

**If your project is not React-based**, you can use VisBOL's front-end React component by following these steps:
1. Install `React` and `ReactDOM` using npm<br/>
`npm i react`<br/>
`npm i react-dom`<br/>
You can also use yarn to install these two packages.<br/>
`yarn add react`<br/>
`yarn add react-dom`<br/>
2. Import these two packages, along with VisBOL's front-end React component. Use these packages to
render VisBOL's front-end React component.<br/>
`import React from 'react'`<br/>
`import ReactDOM from 'react-dom'`<br/>
`import FrontEnd from 'visbol-react'`<br/>
`ReactDOM.render(<FrontEnd display={preparedDisplay}/>, document.getElementById("<ID of div you want the front-end to be placed in>"))`<br/>
Note: `preparedDisplay` is the JSON object we created in step 2.

For more general information on using React components in non-React web-applications, visit [this documentation](https://reactjs.org/docs/add-react-to-a-website.html).

## Additional Notes
To view an example of VisBOL 2 being used, one can look at [VisBOL 2's website](https://github.com/VisBOL/visbol2/tree/master/website). This documentation details VisBOL 2's use on the website.

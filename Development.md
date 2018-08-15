## Tech Stack

Here is a list of packages that this application is built on (please see [package.json](../../ogdd/blob/master/package.json) for a full list of dependencies):

### Core JavaScript libraries

- [React](https://facebook.github.io/react/): A library for component-based development 
- [Redux](http://redux.js.org/): A state container for managing application state
- [Redux Saga](https://redux-saga.github.io/redux-saga/): A library for managing side effects such as loading data
- [Reselect](https://github.com/reactjs/reselect): A selector library for accessing Redux state
- [ImmutableJS](https://facebook.github.io/immutable-js/): A library for immutable data collections
- [Styled Components](https://github.com/styled-components/styled-components): Low-level styling constructs for styling components
- [react-vis](https://github.com/uber/react-vis): a system for composable data visualisation components based on [d3](https://d3js.org/)
- [react-hash-route](https://github.com/mvolkmann/react-hash-route): simple hash-based routing 

### Development libraries

- [Webpack](https://webpack.js.org/): for bundling JavaScript files and assets
- [React Styleguidist](https://react-styleguidist.js.org/): for generating React component and other code documentation
- [documentation.js](https://documentation.js.org/): for other code documentation

***

## Installation & usage

### Installation

`yarn`/`npm install`

### Run

`yarn start`/`npm start` to start dev server with hot reload, it's live on `localhost:3000`.

### Build
`yarn run build`/`npm run build` to build prod bundle, it includes both treeshaking and uglify to optimize the code as much as possible.

### Code documentation (React Styleguidist)

`yarn run doc`/`npm run doc`

The generated code documentation can be viewed online on [RawGit](https://rawgit.com/unfolddata/ogdd/master/styleguide/index.html)

***

## Project structure

### [src/](../../ogdd/blob/master/src/)

The application source code structured following a [container/component architecture](https://medium.com/@dan_abramov/smart-and-dumb-components-7ca2f9a7c7d0#.4rmjqneiw) (see also [Architecture](Architecture)) with the following folders for JavaScript:

* [src/containers/](../../ogdd/blob/master/src/containers/): 'smart' components connected to Redux store, as well as all other high-level 'path' containers (see also [Sitemap](Sitemap))
* [src/components/](../../ogdd/blob/master/src/components/): 'dumb' components without store access and primarily concerned with layout and presentation
* [src/styles/](../../ogdd/blob/master/src/styles/): primitive Styled Components for re-usable styles 
* [src/utils/](../../ogdd/blob/master/src/utils/): JavaScript helper functions

It also contains the following noteworthy JavaSript files:

* [src/index.js](../../ogdd/blob/master/src/index.js): kicks off the application and defines paths for the different pages (see [Sitemap](Sitemap))
* [src/store.js](../../ogdd/blob/master/src/store.js): configures the Redux store 
* [src/global-styles.js](../../ogdd/blob/master/src/global-styles.js): defines global application styles, includes normalize.css for styled components

The generated code documentation can be viewed online on [RawGit](https://rawgit.com/unfolddata/ogdd/master/styleguide/index.html)

In addition there are folders for graphics and text:

* [src/assets/](../../ogdd/blob/master/src/assets/): application graphics
* [src/text/](../../ogdd/blob/master/src/text/): application text, including all labels and static editorial content (see also [Text](Text))

### [data/](../../ogdd/blob/master/data/)

Contains example data for development and testing.

### [dist/](../../ogdd/blob/master/dist/)

The compiled application bundle for integrating in data.govt CMS page template.

### [styleguide/](../../ogdd/blob/master/styleguide/)

The generated code documentation as raw HTML files. See [RawGit](https://rawgit.com/unfolddata/ogdd/master/styleguide/index.html) to view online.

*** 

## Integration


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

The product bundle will be located in the [dist/](../../ogdd/tree/master/dist) folder


### Code documentation (React Styleguidist)

`yarn run doc`/`npm run doc`

The generated code documentation will be located in the [styleguide/](../../ogdd/tree/master/styleguide) folder and can be viewed online using [RawGit](https://rawgit.com/unfolddata/ogdd/master/styleguide/index.html).

Before producing the styleguide, the above command will also produce and include documentation using [documentation.js](https://documentation.js.org) for those functions that are not React components (in particular index.js, Redux functions, utility functions). See [styleguide.config.js](../../ogdd/tree/master/styleguide.config.js) for how the different parts are pieced together.

***

## Project structure

### [src/](../../ogdd/blob/master/src/)

The application source code structured following a [container/component architecture](https://medium.com/@dan_abramov/smart-and-dumb-components-7ca2f9a7c7d0#.4rmjqneiw) (see also [Architecture](Architecture)) with the following folders for JavaScript:

* [src/containers/](../../ogdd/blob/master/src/containers/): 'smart' components connected to Redux store, as well as all other high-level 'path' containers (see also [Sitemap](Sitemap))
* [src/components/](../../ogdd/blob/master/src/components/): 'dumb' components without store access and primarily concerned with layout and presentation
* [src/styles/](../../ogdd/blob/master/src/styles/): primitive Styled Components for re-usable styles 
* [src/utils/](../../ogdd/blob/master/src/utils/): JavaScript helper functions

It also contains the following noteworthy JavaSript files:

* [src/index.js](../../ogdd/blob/master/src/index.js): kicks off the application and defines hash routes for the different pages (see [Sitemap](Sitemap))
* [src/store.js](../../ogdd/blob/master/src/store.js): configures the Redux store 
* [src/global-styles.js](../../ogdd/blob/master/src/global-styles.js): defines global application styles, includes normalize.css for styled components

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

## Processes

### Entry point

[src/index.js](../../ogdd/blob/master/src/index.js) is the application entry point that renders the application into a 'root' HTML element `<div id="root"></div>`. It also sets up and synchronises the application store, global styles and hash routing. 

### Storing data

The application state is the single source of truth and kept in the Redux store. Any changes to the store can only be made by [reducers](../../ogdd/blob/master/src/containers/App/reducers.js) that respond to predefined [actions](../../ogdd/blob/master/src/containers/App/actions.js)) that components can dispatch.    

### Reading data

Connected, 'smart' components can read data from the store using [selectors](../../ogdd/blob/master/src/containers/App/selectors.js). In fact these smart components respond to any state changes with the selected data-subset and automatically re-render.

### Loading data

[Sagas](../../ogdd/blob/master/src/containers/App/sagas.js), like reducers, also respond to actions and kick off side effects. The `loadDataSaga` is responsible for requesting data either from the data.govt API (`if (value.source === 'api')`) or from example CSV files (`if (value.source === 'csv')`)

The data endpoints both for API (path and resource Ids) and CSV requests are configured in the application  [constants](../../ogdd/blob/master/src/containers/App/constants.js). Simply change the value for `API` to `false` to load the example test data.

### Routing

`navigateSaga`, another [saga](../../ogdd/blob/master/src/containers/App/sagas.js), is responsible for navigating within the application by triggering path or query changes using `react-hash-route`'s `route` function.

Once the route is updated, 
[src/index.js](../../ogdd/blob/master/src/index.js) will load the relevant path component, and also update the store which in turn will trigger any connected components and their children to re-render. 

### Data mappings

All data mappings, including specific record IDs or other values, are mapped in the application [constants](../../ogdd/blob/master/src/containers/App/constants.js).

In particular it assumes the following (see also [Charts & indicators](Charts-&-indicators)):

* the subject id for the default subject "All of Government": `DEFAULT_SUBJECT_ID = 'all';`
* the focus area indicator ids: `FOCUSAREA_INDICATOR_IDS = [ 'fa1', 'fa2', 'fa3', 'fa4', 'fa5', 'fa6' ];`
* the data services indicator ids: 
  * `HOW_ID: 'q03'`
  * `STANDARDS_ID: 'q05'`
  * `SERVICES_ID: 'q04'`
* the data assets indicator ids: 
  * `ASSETS_ID: 'assets'`
  * `MACHINEREADABLE_ID: 'assets_machinereadable'`
  * `NZGOAL_ID: 'assets_nzgoal'`
* survey question answer values: `['yes', 'developing', 'like_to', 'not_sure', 'not_warranted', 'no', 'not_stated']`

***

## Assets

All graphics are being inlined and become part of the single application bundle to minimise dependencies. 

SVG graphics are not being loaded as base64 image source strings as content security policy prevents loading `data:` sources. Instead they are being 

* inlined (as required for multi-color graphics) with React components using https://github.com/kossnocorp/desvg
* or provided by compound path objects as application [constants](../../ogdd/blob/master/src/containers/App/constants.js) allowing for variable styling (providing a `fill` colour) 

***

## Text

Formattable text is provided as markdown files that are being parsed and inserted as `dangerouslySettingInnerHtml` HTML and thus packaged into the single application bundle.

All other text fields are being defined referred to by JSON object key and located in a single file for ease of maintainability (see also [Text](Text)).

***

## Integration

As the distributable application bundles all graphics and styles the integration is very straightforward:

1. Reference application bundle: `<script type="text/javascript" src="path/to/index.js"></script>`
2. In your template or HTML file create a tag with id 'oggd-root': `<div id="ogdd-root"></div>`
3. Done =)

However there are a few issues that can arise, especially with content security policies or global _leaky_ styles in place (see also issues labeled [integration](../../ogdd/issues?q=is%3Aissue+label%3Aintegration)):

### White-list font 

Please make sure the Google font 'Barlow' is white-listed (set in [global-styles](../../ogdd/blob/master/src/global-styles.js))

### Beware of those leaky styles

Please make sure to override any parent global styles without scope (defined in the parent app) to prevent the parent app messing up the OGDD styles.

Also make sure to prefix any OGDD global-styles](../../ogdd/blob/master/src/global-styles.js) with the `#ogdd-root` selector to prevent messing with the parent app





  
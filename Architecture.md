## High level architecture

### System integration

This OGDD application is a single-page application that is being published on a custom page of the data.govt.nz SilverStripe content management system and pulls all dynamic data via data.govt.nz's CKAN data management system API:  

![](https://docs.google.com/drawings/d/e/2PACX-1vSv5O6alEOrp9yhiqolEyB90c74xL7iMPD6fPJqEEBVZBUM2y4GzhwDIAxx3LdazX_OGoNtDI8o8Ixl/pub?w=554&h=546)

Please also see [Development](Development) for details.

***
 
### System components

The OGDD application itself consists of 

* a [Redux](https://redux.js.org/) store to maintain application state,
* [React](https://reactjs.org/) components that encapsulate their logic and layout (following a [container/component architecture](https://medium.com/@dan_abramov/smart-and-dumb-components-7ca2f9a7c7d0#.4rmjqneiw)),
* [Styled components](https://www.styled-components.com) for application styles,
* [Markdown](https://en.wikipedia.org/wiki/Markdown) files for static editorial content, 
* a JSON labels file for all other application text, and finally
* vector graphics (SVGs) for the application logo and icons.

When deployed, all of the above will be bundled into a **single JavaScript file**, including all styles and graphics, making it easy to integrate, for example with a PHP template. 

![](https://docs.google.com/drawings/d/e/2PACX-1vTm-ypu8EpfuOY7yqLiaZbHhuxRKYqpaCAXSYlkD1X34LUWP11aNPH5v4DCKo6QFKsVeOuGftzfTz-9/pub?w=554&h=546)

Again, please refer to [Development](Development) for details.
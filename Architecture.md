## High level architecture

### System integration

This OGDD application is a single-page application that is being published on a custom page of the data.govt.nz SilverStripe content management system and pulls all dynamic data via data.govt.nz's CKAN data management system API:  

![](https://docs.google.com/drawings/d/e/2PACX-1vSv5O6alEOrp9yhiqolEyB90c74xL7iMPD6fPJqEEBVZBUM2y4GzhwDIAxx3LdazX_OGoNtDI8o8Ixl/pub?w=554&h=546)

Please also see [Development](Development) for details.
 
### System components

The OGDD application itself consists of 

* a Redux store to maintain application state,
* React components that encapsulate their logic and layout,
* Styled components for application styles,
* Markdown files for static editorial content, 
* a labels file for all other application text, and finally
* vector graphics for the application logo and icons.

When deployed all of the above will be bundled into a single JavaScript file, including all styles and graphics.

![](https://docs.google.com/drawings/d/e/2PACX-1vTm-ypu8EpfuOY7yqLiaZbHhuxRKYqpaCAXSYlkD1X34LUWP11aNPH5v4DCKo6QFKsVeOuGftzfTz-9/pub?w=554&h=546)
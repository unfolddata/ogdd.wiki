All application text is part of the application source code. Opposed to the [application data](Data) that is dynamic content (pulled in at run time), the text is static content (pulled in at compile time) and any changes will only be reflected on the website if the website is rebuilt and re-deployed (see [Development](Development) for details).

There are 2 principal types of static text:

1. Simple text labels all kept together in a single JSON file
2. Formattable text for chart component descriptions and about page

***

### Simple labels

All basic labels are stored in a single JSON file: [labels.json](../../ogdd/blob/master/src/text/labels.json)

### Formattable text

(see also [Sitemap](Sitemap)
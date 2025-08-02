`common.ts` contains common functions used all over the site.
# Methods
## getRootURL
`function getRootURL(): String`

Find the Root URL for the current environment. Returns URL, ending with '/'. 

Throws `Error` if none of the possible roots defined within the function match the current URL.

Usage: `dir = getRootURL() + 'data/spells/'`
## addFormListener
`function addFormListener(document: Document, callback: CallableFunction)`

Creates FormData object when a form `id="form"` in the document is submitted using Listeners and passes it to the Callback function for page-specific processing.

Usage: `addFormListener(document, callback);`
## downloadObjectAsJson
`function downloadObjectAsJson(exportObj: any, exportName: string)`

Courtesy of [mlimper](https://stackoverflow.com/a/30800715). Initiates download of given object as a JSON in the client's browser, with filename `exportName.json`.

Usage: `downloadObjectAsJson(spell, spell.name);`
`formhandler.ts` contains common functions used for forms on the site.
# Methods
## addFormListener
`function addFormListener(document: Document, callback: CallableFunction)`

Creates FormData object when a form `id="form"` in the document is submitted using Listeners and passes it to the Callback function for page-specific processing.

Usage: `addFormListener(document, callback);`
## downloadObjectAsJson
`function downloadObjectAsJson(exportObj: any, exportName: string)`

Courtesy of [mlimper](https://stackoverflow.com/a/30800715). Initiates download of given object as a JSON in the client's browser, with filename `exportName.json`.

Usage: `downloadObjectAsJson(spell, spell.name);`
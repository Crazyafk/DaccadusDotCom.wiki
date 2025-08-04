`common.ts` contains common functions used all over the site.
# Methods
## getRootURL
`function getRootURL(): String`

Find the Root URL for the current environment. Returns URL, ending with '/'. 

Throws `Error` if none of the possible roots defined within the function match the current URL.

Usage: `dir = getRootURL() + 'data/spells/'`
## addHeader
`async function addHeader(document: Document)`

Gets header from `header.html` and adds it to id `#addheader` div in the given document. 

Bootstrap 5 is required to be imported in `<head>` for the header to appear properly. 

Additionally, for any Element with class `replace-root-url`, `root` is replaced with the [root url](https://github.com/Crazyafk/DaccadusDotCom/wiki/Common.ts/_edit#getrooturl) in the `href`. This results in consistent navigation in both deployment and dev environments.

Usage: `addHeader(document)`
## listToString
`function listToString(list: string[]): String`

Takes a list of strings, turns them into a string seperated by ", ".

Usage: `componenttext = listToString(this.components as string[])`
## addFormListener
`function addFormListener(document: Document, callback: CallableFunction)`

Creates FormData object when a form `id="form"` in the document is submitted using Listeners and passes it to the Callback function for page-specific processing.

Usage: `addFormListener(document, callback);`
## downloadObjectAsJson
`function downloadObjectAsJson(exportObj: any, exportName: string)`

Courtesy of [mlimper](https://stackoverflow.com/a/30800715). Initiates download of given object as a JSON in the client's browser, with filename `exportName.json`.

Usage: `downloadObjectAsJson(spell, spell.name);`
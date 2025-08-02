# HTML
Todo when HTML standards for this project actually exist?

# Code Setup with Webpack
* Make sure your page code follows the [/src/page/ standards](https://github.com/Crazyafk/DaccadusDotCom/wiki/Repository-Structure#srcpage).
* To add the website header to your page, see [addHeader()](https://github.com/Crazyafk/DaccadusDotCom/wiki/Common.ts#addheader)
* Navigate to webpack.config.js in the root directory. Under 'entry' in 'module.exports' add your new page code as an entry point. for example:
`index: './src/page/index.ts'`. This should be Typescript, not JS or HTML.
* run `npx webpack`.
* At the end of your HTML page's body section, link from the HTML page to the exported javascript in /dist/. This may need to include multiple 'up' directions in the path, e.g. `<script src="../../dist/addspell.js"></script>`.

Congratulations, a new page has been coded!
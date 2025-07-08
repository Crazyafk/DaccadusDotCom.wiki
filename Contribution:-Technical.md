This Page will walk you through the setup required to Contribute Code to this repository.

# Step 1: Fork Repo
If you have not already, follow [this guide](https://docs.github.com/en/get-started/exploring-projects-on-github/contributing-to-a-project) to create a local copy of the repository that you can work on. The guide also tells you how to commit, push and pull request.

# Step 2: Download Software and Packages
* [VS Code](https://code.visualstudio.com/download), A lightweight IDE. This and the extensions below is a recommendation, not a necessity.
    - [Live Server Extension](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer), needed if you want to test web pages on your own computer. Use by right clicking on or in a html file and selecting 'open with live server'.
    - [Github Actions Extension](https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-github-actions), recommended only if you want to modify the github workflows.
* [Node.js and npm](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm). Node is usually only used for backend code, although it is used in this repository since Typescript and Webpack rely on it.
    - Packages: Open an administrator command line in the repo directory and run the following:
    <pre>npm install @types/node<br>npm install ts-loader<br>npm install typescript<br>npm install webpack<br>npm install webpack-cli</pre>


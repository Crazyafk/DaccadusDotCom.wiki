This page is aimed to give a broad overview of what each part of the repository does.

# /.github/workflows/
This is where github workflows are located, that automatically perform actions when changes are pushed to github.
# /data/
This is where .json data is loaded from during runtime. Each subdirectory contains an index.html file used to load files. These are updated automatically using a github workflow.
## /data/add/
This is where .json creation forms are stored.
# /dist/
Built javascript code is stored here. This is not to be modified directly. Instead modify the typescript code in /src/ and run `npx webpack`.
# /src/
Typescript source code is stored here. Most of the rest of the documentation, if not all, will focus on this directory.
## /src/page/
Scripts intended for use only by a single HTML page are stored here. These scripts are often small, and manage their assigned page using more complex functionality implemented by files outside of /page/.
# root
At the root of the repository are a few files. These include:
* README.md. This is the frontpage of the repository shown below the code.
* index.html. This is the homepage of the website.
* header.html. This is the website's header, that can be copied to different pages using [addHeader()](https://github.com/Crazyafk/DaccadusDotCom/wiki/Common.ts#addheader)
## config files
Most of these files are to configure various elements of the project. Documentation for them is listed below:
* [.gitignore](https://git-scm.com/docs/gitignore)
* [package-lock.json](https://docs.npmjs.com/cli/v7/configuring-npm/package-lock-json)
* [package.json](https://docs.npmjs.com/cli/v7/configuring-npm/package-json)
* [tsconfig.json](https://www.typescriptlang.org/docs/handbook/tsconfig-json.html)
* [webpack.config.js](https://webpack.js.org/configuration/)
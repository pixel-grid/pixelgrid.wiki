If you want to help the project by contributing the code, you're welcome. Any improvements are very appreciated.

There are three main projects:
- [pixelgrid](https://github.com/pixel-grid/pixelgrid) - the main project that contains core functionality to build the grid and add it to a website layout. Distributed as an npm package.
- [pixelgrid-browser](https://github.com/pixel-grid/pixelgrid-browser) - the project that contains UI for browser extensions (react/redux stack is used).
- [pixel-grid.github.io](https://github.com/pixel-grid/pixel-grid.github.io) - the repo that contains source code of [pixelgrid.zwezdin.com](https://pixelgrid.zwezdin.com) website. If you found a typo on the website, feel free to contribute to this repo.

# Common rules

All active development is in `development` branch. `master` branch used for released code only.

All codes based on Typescript. Please, don't try to skip it by using `any`.

To contribute your code use following approach:

1. [Fork](https://help.github.com/en/articles/fork-a-repo) the repository
2. Do all work in `development` branch. If necessary, create a new branch from `development`.
3. Use NPM to manage the packages.
4. Run `npm install` to install packages for the appropriate project.
5. Make your changes. If there are bugs or new functionality, create unit tests to cover it.
6. Ensure that everything is still working by running `npm run lint` and `npm run test`.
7. If you're sure that you are ready to publish your changes, commit and push it to your forked repo.
8. [Create a pull request](https://help.github.com/en/articles/creating-a-pull-request-from-a-fork) into the main repo.

## PixelGrid main package

There are [test page](https://github.com/pixel-grid/pixelgrid/tree/master/html) inside the main project to test functionality on the fly. You can also use unit tests while working on the code.

To run and open test page, start `npm run start` command. It will use Webpack Dev Server to serve the content of the page.

To produce a final bundle, use `npm run build` command. Once it has done, the `dist` folder will contain result package content.


## PixelGrid browser extension

Browser extension based on React/Redux. To run it, use `npm run start` command. It will open the UI, but adding the grid to the pack will not work in this mode.

To debug the browser extension, you'll need to create a package. Use the following commands to build it:

- `npm run package:chrome` to build Chrome extension
- `npm run package:firefox` to build Firefox extension
- `npm run package:opera` to build Opera/Yandex browser extension
- `npm run package:edge` to build Edge extension

Once it's built, load to extension into the browser to debug it.
The basic setup is like the one described in [this article](https://medium.freecodecamp.org/building-an-electron-application-with-create-react-app-97945861647c). Electron is the base framework with React on top of it.

Had to downgrade to npm@4 because I got errors creating the project with create-react-app. If you want to contribute I definitely recommend this step:

    npm install -g npm@4

These are the steps to build the toolstack (see the mentioned article for details):

1. Generate a basic React app with `create-react-app`
2. Add Electron framework: `npm install --save-dev electron`
3. Add an electron start script that also starts the dev server (`electron-starter.js`)
4. Add an entry point and run target to package.json to start electron


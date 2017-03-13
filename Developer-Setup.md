To run Developer Center, ensure you have the following dependencies installed in your developer environment:

* Ruby (2.2.2)
* Node (6.9.5)
* Npm (3.10.10)

## Development

* `npm install` to install dependencies.
* `npm start` to run the development server
  * This command will install the necessary Ruby gems, as well as build Jekyll and Webpack assets before starting the server.
  * Navigate to http://localhost:4000 to view the site.
* `npm test` to run tests.
* `npm run test:watch` to run tests in watch mode.

## Production

* `npm run build` to build all static files (Jekyll + Webpack)
* `npm run build:webpack` to only build Webpack assets
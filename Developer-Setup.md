## Dependencies

To run Developer Center, ensure you have the following dependencies installed in your developer environment:

* Ruby (2.2.2)
* Node (6.11.4)
* Npm (3.10.10)

Additionally, you'll want to set an environment variable for the Dev Center forms handler URL, which will typically be on `localhost:3000`.

```
export DEVCENTER_API_FORMS=http://localhost:3000
```

## Development

* Install bundler (`gem install bundler`)
* `bundle install` to install Ruby dependencies
* `npm install` to install Node dependencies
* `npm start` to run the development server
  * This command will ensure Ruby gems are up-to-date, as well as build Jekyll and Webpack assets before starting the server.
  * Navigate to http://localhost:4000 to view the site.
* `npm test` to run tests for app creation.
  * `npm run test:watch` to run tests in watch mode.

## Production

* `npm run build` to build all static files (Jekyll + Webpack)
* `npm run build:webpack` to only build Webpack assets
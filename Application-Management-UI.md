## Overview

The App Management UI can be found under the `/app-management` directory in this repo. It
is a React/Redux [single-page application](https://en.wikipedia.org/wiki/Single-page_application).

## Directory structure

```
- actions     Redux actions that define the data passed to reducers
- components  React components for the UI
- data        Static data for the UI
- reducers    Redux reducers that define how Redux state should change based on the action provided
- tests       Tests for React/Redux, ran using Jest
- utils       Utility functions for validation, API response handling, etc.
- entry.jsx   The entrypoint to the UI (what runs when loaded to the page)
```

## Build Process

The UI is built using Webpack, which transpiles the code using Babel and runs a
linter (ESLint) before producing a single JS file (known as the bundle).

```
Code -> Webpack -> Bundle
```

The configuration file can be found in the root of the repository (`webpack.config.js`).

Once the UI has been built, the bundle is placed into the assets folder, where
Jekyll will take care of copying the bundle to the static site. Currently, the
bundle is used on `/apps/index.html`.

### Requirements

The build requires one environment variable, `DEVCENTER_API_FORMS`, which should
be set to the uri of the Developer Center forms handler.

Livesite example: `DEVCENTER_API_FORMS=https://forms.developer.concur.com`

It also requires the appropriate Node modules to be installed, by running `npm install`.

### In development

Running `npm start` will build both the Jekyll site and UI, as well as watch
both for any changes.

### In deployment

Running `npm run build` will build both the Jekyll site and UI.

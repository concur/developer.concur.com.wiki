## Overview

Creating API reference pages can be done by following this workflow:

1. Engage with the Developer Center team by [creating a new issue](https://github.com/concur/developer.concur.com/issues/new) and describe the pages you want to add.
2. Create your API reference pages using Markdown. We require the use of the templates below for all new APIs. We also recommend that you keep a copy of your documentation until you are ready to add the pages to Developer Center.
    * Markdown resources
      * [Markdown cheat sheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
      * [In-browser Markdown editor](https://jbt.github.io/markdown-editor)
3. Fork the [developer.concur.com](https://github.com/concur/developer.concur.com) repo
    * [How to Fork a repo](https://help.github.com/articles/fork-a-repo/)
4. **In your fork**, add a new folder under `api-reference` for your API reference pages
5. Create a pull request to the main [developer.concur.com](https://github.com/concur/developer.concur.com) repo
6. Undergo review

As part of your review, we will provide feedback and discuss when pages should be added to the API reference sidebar (as shown on the left [here](https://developer.concur.com/api-reference/)).

---

### API Reference Templates

TBD

### API Reference Page Guidelines

* Each API reference section should consist of the following pages:
  * Getting started guide
  * Technical documentation on API usage. This may take up more that one page. Documentation should include the following where applicable:
    * Table of contents
    * API endpoints
    * Request/response parameters
    * Request/response headers
    * Data schemas
    * cURL examples
    * HTTP codes and/or additional data
  * Examples
    * [Authentication](https://developer.concur.com/api-reference/authentication/getting-started.html)
    * [Receipts](https://developer.concur.com/api-reference/receipts/get-started.html)
* All links to other pages should use relative links. Example:

    ```html
    <a href="/api-reference/authentication/apidoc.html">Authentication Docs</a>
    ```
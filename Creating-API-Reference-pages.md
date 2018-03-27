## Overview

### External-facing API Requirements

If this is your first endpoint that you will be exposing to external partners, there are some required pre-requisites that you should be aware of.

1. Needs to support Concur's new OAuth2 and Java Web Tokens (jwts). 
2. Must support Company level jwt tokens in addition to end user jwt tokens. 
3. If it is a new endpoint, make sure it is registered with our gateway:  https://github.concur.com/core/api-gateway/wiki/registering-your-service  
4. If new scopes are needed for your service, make sure to get the new scopes registered:  https://github.concur.com/core/scopes/wiki   
5. If needed, define throttling limits with the gateway team.
6. Should be a "v4" endpoint, to distinguish it from older v3, v2, and v1 APIs.  An example from our v4 Receipts API:  https://us.api.concursolutions.com/receipts/v4/users
 

### Process

New API reference pages go through the following process.

1. Product Manager/Product Owner creates the reference pages and creates a pull-request.
2. Reference pages are reviewed by the Developer Center team.
3. Pages are deployed to <https://preview.developer.concur.com/>. Here, they can only be viewed by obtaining a direct link to the page, and they will not be available on the API reference sidebar. This is to facilitate internal partners who want to show their documentation to a limited number of customers. **NOTE:** These pages will be deployed to <https://developer.concur.com> on at least a weekly basis.
4. For the preview period, the direct link you send to any document reviewers should be to the Getting Started document for your API.  If you have multiple documents, still only share the link to the Getting Started doc, but add links at the top of the Getting Started document that reviewers can click on to be taken to the other related documents.  Here is an example for an unreleased Profile API:  https://preview.developer.concur.com/api-reference/profile-beta/gettingStarted.html with links at the top to Company and User pages.
5. Launch activity work should kick off once documentation is available (but not visible).  If you have not worked with the Partner Enablement team on preparing the business for your new APIs, NOW is the time to do so.  
6. Once pages are ready to be publicly available to all, internal partner creates an issue to [add pages to the API reference sidebar](#add-pages-to-sidebar).  **NOTE:** Step 4 must be completed before step 5 can happen.

### Creating API Reference Pages

Creating API reference pages can be done by following this workflow:

1. Create your API reference pages using Markdown. We **require** the use of the templates below for all new APIs. We also recommend that you keep a copy of your documentation until you are ready to add the pages to Developer Center.
    * Markdown resources
      * [Markdown cheat sheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
      * [In-browser Markdown editor](https://jbt.github.io/markdown-editor)
2. Fork the [developer.concur.com](https://github.com/concur/developer.concur.com) repo
    * [How to Fork a repo](https://help.github.com/articles/fork-a-repo/)
3. **In your fork**, add a new folder under `api-reference` for your API reference pages
4. Create a pull request to the main [developer.concur.com](https://github.com/concur/developer.concur.com) repo
5. Undergo review

As part of your review, we will provide feedback and discuss when pages should be added to the API reference sidebar (as shown on the left [here](https://developer.concur.com/api-reference/)).

---

### API Reference Templates

TBD

In the meantime, please use these examples:
* [Authentication](https://developer.concur.com/api-reference/authentication/getting-started.html)
* [Receipts](https://developer.concur.com/api-reference/receipts/get-started.html)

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
    * HTTP response codes and/or additional data
  * Examples
    * [Authentication](https://developer.concur.com/api-reference/authentication/getting-started.html)
    * [Receipts](https://developer.concur.com/api-reference/receipts/get-started.html)
* All links to other pages should use relative links. Example:

    ```html
    <!-- Good -->
    <a href="/api-reference/authentication/apidoc.html">Authentication Docs</a>

    <!-- Bad, because the base path may change, depending on the environment -->
    <a href="https://developer.concur.com/api-reference/authentication/apidoc.html">Authentication Docs</a>
    ```

### Add Pages to Sidebar

When your documentation is deemed by our team and your team as ready to expose, add your pages to the API Reference sidebar.

* Open the API Reference sidebar YAML in Github
  * https://github.com/concur/developer.concur.com/blob/preview/src/_data/sidebars/api-reference.yml
* In the top-right corner of the file, click Edit
  * If your reference section already exists, add a new title/url entry under the `children` section for your API.
  * If adding a new reference section, add a new title/url entry for your set of pages, then a children entry containing all new pages.
  * Example:
    ```yaml
    - title: Authentication
      url: ''
      children:
        - title: Getting Started
          url: /api-reference/authentication/getting-started.html
        - title: Authentication
          url: /api-reference/authentication/apidoc.html
    ```
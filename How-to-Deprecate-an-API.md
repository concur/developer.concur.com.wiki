## Overview

The API deprecation policy can be found on this Developer Center page: [API Lifecycle and Deprecation Policy](https://developer.concur.com/tools-support/reference/deprecation-policy.html)

Please familiarize yourself with the policy before continuing.

## Deprecating an API

### 1. Creating a Notice

To deprecate an API, you'll want to create a notice using the following template. Replace the following with your content:

* `deprecation_content` (required): This block contains information about your API deprecation notice. This may include endpoints that will be deprecated, links to new documentation, and any additional information needed to convey to the client.
  * This content will be rendered as Markdown, so any valid Markdown syntax can be used.
* `deprecation_date` (required): The date your API will be deprecated
* `unsupported_date` (optional): The date your API will be unsupported

#### Template

```md
{% capture deprecation_content %}
* POST `/common/receipts`

Going forward, please use the [v4 Receipts](/api-reference/receipts/get-started.html) for any new development and apps.
{% endcapture %}

{% include deprecation-alert.html deprecation_date="02/07/2017" unsupported_date="08/07/2017" content=deprecation_content %}
```

### 2. Adding the Notice

Once created, paste the notice to the top of all documentation for your API. This includes API reference pages and API explorer pages.

### 3. Make a Pull Request

Make a pull request with your changes. Eventually, all deprecated APIs will be moved to a separate section on Developer Center. We'll work with you to time the movement of this documentation. Additionally, we can work with you if you want links to forward to your new documentation.

#### Links to Examples

* [Receipts v3 reference file w/deprecation notice](https://raw.githubusercontent.com/concur/developer.concur.com/preview/api-reference-deprecated/version-three/receipts.markdown)
* [Receipts v3 explorer file w/deprecation notice](https://raw.githubusercontent.com/concur/developer.concur.com/preview/api-explorer/v3-0/Receipts.markdown)
* [Receipts v3 reference page (as it will appear to the client)](https://preview.developer.concur.com/api-reference-deprecated/version-three/receipts.html)
Redirects can be added to the YAML front matter of any page.

## Redirecting old URLs

Find the page you want to redirect **to**, then add the old URLs under `redirect_from` in the front matter.

Example:
```yml
---
title: API Reference
layout: reference
redirect_from:
  - /docs-and-resources/documentation/index.html # old URL
  - /api-documentation/ # old URL
---
```

**NOTE:** If the old URL does not end in `.html`, you **must** include a trailing slash.

---

Redirects take advantage of the [JekyllRedirectFrom](https://github.com/jekyll/jekyll-redirect-from) gem.
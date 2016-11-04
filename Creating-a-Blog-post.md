### Creating a Blog post for Developer.Concur.com

##### Create your new post file and save it in the _posts/blog directory.

The naming scheme of the file is:

	YEAR-MONTH-DAY-Title.markdown

If I wrote a blog post entitled 'New Blogpost' on February 3rd, 2016 the title of my file would be:

	2016-02-03-New-Blogpost.markdown

##### Write the required YAML front matter.

The very first thing in your file should be the YAML front matter. It should look something like this:

```yml
---
layout: post
title: Title
date: YEAR-MONTH-DAY
tags:
	- Tag
	- Tag-Two
references:
	- url: /link-one
	  link: Name of Link One
	- url: /link-two
	  link: Name of Link Two
author: Your name
---
```
	
__Do include the --- wrapping your frontmatter.__

Some other pointers regarding the above:

- __layout:__ 

Should always be 'post'.
	
- __title:__

The title of your post as you would like it to appear live.
	
- __date:__

Format example: 2016-02-03

- __tags:__

Please note that each - will be replaced with a space.

Also, this field __is case sensitive__ so please check the casing of previously used tags should you want your post to be appear in the same tag groups.

For example, a tag called *'Business-travel'* will appear as *'Business travel'* and *'Business-Travel'* will appear as *'Business Travel'*.

- __references:__
	
If you would like to include references in your post header, please include them here.
	
Format example:

```yml
references:	
	- url: /api-reference/expense/attendees/index.html
	  link: Expense Attendees
	- url: /api-reference/callouts/request-validation.html
	  link: Travel Request Validation
```

They will appear in the header, before the main content of your post like so:
	
	This post references:
		- Expense Attendees
		- Travel Request Validation		

- __author:__ 

Your name (or the name of the group you would like the post to be published under) as you would like it to appear live.

##### Write the content of your blog post in markdown.

After closing the YAML header, write the content of your post in markdown.

Should you have any media to include in your post please place it in the /blog/images folder.

You can then reference it via the link {{ site.baseurl }}/blog/images/image.jpeg.

For example, if I had an image called 'logo.jpeg' I would place a copy of it in the /blog/images folder, then reference it in my markdown like so:

```html
<img src="{{ site.baseurl }}/blog/images/logo.jpeg">
```

References on markdown syntax can be found [here](https://daringfireball.net/projects/markdown/syntax) and [here](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet).
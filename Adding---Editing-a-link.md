The markdown syntax for a direct link is explained in the [Isomer markdown documentation](https://isomer.gov.sg/documentation/markdown/markdown-usage/). All links (including image links) to other parts of the SAC website are written relative to the base url, so the full link 'https://isomer-sac-demo-staging.netlify.com/about/our-role' can be written as '/about/our-role' in the Github file.  

For this website, **most of the links open in a new window**. So we add an additional link attribute `{:target="_blank"}` after the inline Markdown link.

* **Syntax for a link that opens in a new window:** 
```
[Website name](website-link){:target="_blank"}
```
* **Syntax for an image link that opens in a new window:** 
```
[![image name](image-path)](website-link){:target="_blank"}
```

<a name="create-bookmark"></a>
### Creating a Bookmark Link

HTML bookmarks are used to allow readers to jump to specific parts of a Web page.

To make a bookmark, you must first create the bookmark, and then add a link to it. When the link is clicked, the page will scroll to the location with the bookmark.

First, create a bookmark with the id attribute `{: #custom-id}` which is written as a custom ID attribute before or after the inline header / paragraph / link etc in Markdown:
```
{: #header-1}
## header 1

{: #my-paragraph}
this is a paragraph

# custom ID can also be added after the inline header / paragraph / link
[url1 name](url1-link){: #url1}

```

Then, add a link to the bookmark ("Jump to Header 1"), from within the same page:
```
[Jump to Header 1](#header-1)
```

Or, add a link to the bookmark ("Jump to Header 1"), from another page:
```
[Jump to Header 1](/about/our-role#header-1)
```

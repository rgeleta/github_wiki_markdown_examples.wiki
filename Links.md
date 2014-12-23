Here are some examples of linking that do and don't work
In the examples:
  - the **_UPPERCASE_** words are the ones you would use for your own wiki
  - the _**lowercase**_ words are "real" names of files or folders in your wiki

## Linking to pages in wiki root directory

### Example rw1 - works
Write links the simplest way
````
[DESCRIPTION](PAGE)
````
What happens: it works

[try it](link_stub)


### Example lrbX - broken
Don't add the _.md_ suffix to pages names
````
[DESCRIPTION](PAGE.md)
````
What happens: page shows, but does not render properly

[try it](link_stub.md)

### Example rb1 - broken
Don't try to link to the page in the wiki directory using address of "_wiki/page_" 
````
[DESCRIPTION](wiki/PAGE)
````
What happens: tries to create new page

Why: target page is at owner/project/wiki/page.md,
this says to go to owner/project/wiki/wiki/page.md

[try it](wiki/link_stub)

### Example rb2 - broken
Don't try to link to the page in the wiki directory using address of "_wiki/ page.md_"
````
[DESCRIPTION](wiki/PAGE.md)
````
What happens: tries to create new page
Why: target page is at owner/project/wiki/page.md,
this says to go to page at owner/project/wiki/wiki/page.md

[try it](wiki/link_stub.md)

### Example rb3 - Broken
Don't use full URL in link target
````
[DESCRIPTION](http://github.com/gituser/userproject/wiki/Home.md)
````
What happens: link does not render

[try it](http://github.com/rgeleta/wiki_demo/wiki/link_stub.md)

## Linking to pages in a wiki sub directory
coming soon

## Linking to pages outside the wiki
coming soon

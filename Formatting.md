Every docs page follows the same pattern. Although fairly straight forward, a little care should be taken to ensure consistency across pages.

## Page creation (CLI)
Hugo allows for page creation, using pre-set archetypes to provide a base for templates. This is the preferred method.

To create, use the following pattern:

```bash
hugo new <folderdestination>/<pagename>.md
```

Example

```bash
hugo new concepts/snapshots.md
```

## Page creation (text editor)
You can also create new pages in a text editor by copy and pasting front matter from another pre-existing page, and changing the front-matter. This isn't ideal, but will work just fine.

## Front-matter

### title
The title of the page. Be brief and to the point, as this is used in menus

### synopsis
Introduce content and provide a quick snapshot of what the page is about.

* Plain text only please (no links, bold, italic etc...). 
* Stand alone. Don't explicitly reference content in the page itself (as the synopsis is used as an excerpt elsewhere in the docs).
* No more than 120 characters.

### knowledgelevel 
By defining complexity of content, you provide a check method for different user groups to engage with the content. Choose from
* Beginner
* Intermediate 
* Advanced
* Expert

### parent
If this is a child page, you must define it's parent. The parent is the folder the item belongs to. 

Example.

```bash 
[menu]
  [menu.main]
    parent = "concepts"
```

## Shortcodes
Shortcodes are used to inject rich media into markdown. See below for use cases and examples.

### Videos
Any video from youtube or vimeo can be easily embedded in markdown by adding the ID (found in the url) to the shortcode

Example (where xxx is the video ID)

```bash
{{< youtube xxx >}}
```

```bash
{{< vimeo xxx >}}
```

### Figure
A figure is used when you wish to add a caption with an image. The shortcode takes two variables, the image URL and the caption itself. 

Example

```bash
{{< figure src="http://www.fillmurray.com/1600/1200" title="Look it's Bill Murray everybody" >}}
```

### Code
You can add codeblocks using git code fence syntax. Be sure to define the language type. 

[Hugo code-fences from the documentation](https://gohugo.io/content-management/syntax-highlighting/#highlight-in-code-fences)

### Overviews
When adding an overview, you should add it to the start of the page's markdown content to help introduce a user to core ideas or pre-requisites. 

Please add in list format (ordered or unordered). Links and text styling are OK

Example

```bash
{{% overview %}}
1. A sound understanding of git flows
2. [Kubernetes](https://www.kubernetes.com) & [Docker](https://www.docker.com) installed in place xyz.
3. Patience and coffee
{{% /overview %}}
```

Every docs page follows the same pattern. Although fairly straight forward, a little care should be taken to ensure consistency across pages.

## Page creation (CLI)

## Page creation (text editor)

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

Example

```bash
```go
package main

import (
	"fmt"
	"os"
	"github.com/lukemarsden/datamesh/cmd/dm/pkg/commands"
	"github.com/opentracing/opentracing-go"
	zipkin "github.com/openzipkin/zipkin-go-opentracing"
)
```
```
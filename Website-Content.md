## Hello Contributor!

Here you will find all the relevant information on adding content to the eastern townhall website. You can start by watching the video below; information on templates is nested accordingly in the side-bar hierarchy.

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/xbxhZnRmbVg/0.jpg)](https://www.youtube.com/watch?v=xbxhZnRmbVg&t=1s)

Please read [CONTRIBUTING.md](https://github.com/C3ETH/c3eth.github.io/blob/main/README/id/CONTRIBUTING.md) for details on our code of conduct, and the process for submitting pull requests to us.

See also the list of [contributors](https://github.com/c3eth/c3eth.github.io/graphs/contributors) who participated in this project.

Thanks goes to these wonderful contributors (see [emoji key](https://allcontributors.org/docs/en/emoji-key)):

This project follows the [all-contributors](https://github.com/all-contributors/all-contributors) specification. Contributions of any kind welcome!

## Content Frontmatter Templates
Below are basic templates with some [YAML](https://yaml.org/) front matter to get you started on your content journey. Make sure your file extensions are `.md` and placed in the appropriate folder location. If you are unsure, watch the video above to get familiar with the process. 

Some valuable resources on [Markdown](https://www.markdownguide.org/getting-started/) for those unfamiliar with the syntax and who need a refresher.

_Reminder:_ The front matter is important and must be inside every markdown file for content. If there is no YAML present then the side build will fail.

### Front Matter with all attributes
```yaml
---
title: "< name of the post, should be named the same as the link title to avoide confusion >"
linkTitle: "< name of the link to the title >"
description: "<a small description of the post, this must be enclosed by double quotes "">"
author: <name of the person who authored this post>
date: yyyy-mm-dd
resources:
- src: "**.{png,jpg} <extension of the image in scope of the directory>"
  title: "Image #:counter" "<Title of the image>"
  params:
    byline: "<small description of the photo or liscenses and authors to the artifact>"
---
```

### Font Matter with Basic Attributes
```yaml
---
title: ""
linkTitle: ""
author: Test-Author
date: yyyy-mm-dd
description: ""
---
```

### Front Matter for `_Index.md`
```yaml
---
title: ""
linkTitle: ""
weight: 20
---
```
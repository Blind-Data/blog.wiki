Contents:

- [New article template](#new-article-template)
- [Markdown guides](#markdown-guides)
- [Ready to publish](#ready-to-publish)
  - [Article tags](#article-tags)
  - [Article cover photo](#article-cover-photo)
  - [Final touches](#final-touches)

## New article template

Every `md` file intended to be an article should start with this:

```markdown
---
title: <Title of the article>
domain: blind-data.com
tags: tag_1, tag_2 (see below)
subtitle: <Subtitle of the article>
slug: slug-of-the-article
cover: https://hashnode.com/uploader
publishAs: your_username
ignorePost: true
---
This is where the main article text starts.
```

## Markdown guides

- [Basic formatting](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) (by GitHub)
- Advanced formatting (by GitHub):
  - [Code blocks](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-and-highlighting-code-blocks)
  - [Mathematical expressions](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/writing-mathematical-expressions)
  - [Tables](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/organizing-information-with-tables) (an [online tables generator tool](https://tablesgenerator.com/markdown_tables) always comes in handy!)
  - [Mermaid diagrams](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams#creating-mermaid-diagrams) (difficult yet dope!)

## Ready to publish

### Article tags

The article tags are available on [Hashnode's repo](https://github.com/Hashnode/support/blob/main/misc/tags.json) (value next to `"name"` object). A total number of 3 to 5 tags is considered ideal.

### Article cover photo

To add a cover photo, it must first be uploaded to [Hashnode's uploader tool](https://hashnode.com/uploader). Then, copy the generated URL and add it in as value of the `cover` key in the article's header.

> Suggested dimensions: 800x420 (or, even better, 1600x840).

### Final touches

1. Delete `ignorePost` line before pushing the final version of the article:

    ```diff
      ---
      title: <Title of the article>
      domain: blind-data.com
      tags: tag_1, tag_2 (available at https://github.com/Hashnode/support/blob/main/misc/tags.json)
      subtitle: <Subtitle of the article>
      slug: slug-of-the-article
      cover: <cover.img/url>
      publishAs: your_username
    - ignorePost: true
      ---
    ```

2. Make sure no warnings by the markdown linter extension are present (`Ctrl` + `Shift` + `M`).
3. Preview the article in VS Code (`Ctrl` + `Shift` + `V`) to spot potential errors.
4. Push code to `origin` (= default remote location, i.e., the repo on GitHub):

    ```bash
    git push origin HEAD
    ```

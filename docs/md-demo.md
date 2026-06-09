---
Title: Markdown Demo
Icon: simple/markdown
---

Zensical has docs on [markdown features](https://zensical.org/docs/authoring/markdown/), but here are some of the best:

Some text with **bold**, *italic* and a [hyperlink](https://github.com/EvaluationContext). We can even shown icons :octicons-heart-fill-24:.

We can show a image:

![Image](https://avatars.githubusercontent.com/u/165394302?s=96&v=4)

## Code

We Or show inline code `#!dax SUM(tbl[col])` or use code blocks.

```dax title="Can add a title" hl_lines="5"
evaluate 
{
    SUMX(
        tbl,
        tbl[col]
    )
}
```

## Tabs

We can even have show [tabs](https://squidfunk.github.io/mkdocs-material/reference/content-tabs/):

=== "Tab 1"

    Tab 1

=== "Tab 2"

    Tab 2

=== "Tab 3"

    Tab 3

## Admonitions

We can have [Admonitions](https://zensical.org/docs/authoring/admonitions/)

!!! info "Open Info Admonition"

    Some Info

    ??? bug "Closed Nested Bug Admonition"

        There be dragons


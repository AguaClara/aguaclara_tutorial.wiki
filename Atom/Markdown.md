<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [What is Markdown?](#what-is-markdown)
  - [Why use Markdown?](#why-use-markdown)
- [Markdown Basics](#markdown-basics)
  - [Working with Markdown Files](#working-with-markdown-files)
  - [Basic Text](#basic-text)
  - [Headers](#headers)
- [To write a header, write a pound symbol (`#`), followed by a space, followed by your header text.](#to-write-a-header-write-a-pound-symbol--followed-by-a-space-followed-by-your-header-text)
  - [Add pound symbols to write lower level (smaller) headers.](#add-pound-symbols-to-write-lower-level-smaller-headers)
  - [Emphasis](#emphasis)
  - [Lists](#lists)
  - [Links](#links)
  - [Images](#images)
  - [Code Formatting](#code-formatting)
  - [Tables](#tables)
  - [Blockquotes](#blockquotes)
  - [Horizontal Rules](#horizontal-rules)
  - [LaTeX Formatting](#latex-formatting)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

![](https://www.fullstackpython.com/img/logos/markdown.png)

# What is Markdown?

**A text file format that is easy to use and read.**

Markdown is derived from **HTML**, which makes up much of the websites you visit on a daily basis. Because of that, Markdown is used to format user-submitted content on many websites, like Github - *you're reading a Markdown file right now!*

## Why use Markdown?

- Markdown is *easy to read*, even when unformatted. Click "Edit" in the top right to see for yourself!
- Markdown is an *open source format*, unlike Microsoft Word. Anyone can create and edit Markdown files without paying for software, fulfilling AguaClara's devotion to open source software.
- Markdown is *easy to write*. You won't have to worry about line spacing, margins, or anything else that makes Word documents difficult to write!

# Markdown Basics

## Working with Markdown Files

We'll be using **Atom** to view and edit Markdown files:

1. Open **Atom** and open the `aguaclara_tutorial/` repository folder that you cloned (or any other project folder you have).
2. Click on one of the `*.md` files in the left Project pane to view it.
3. Press `Ctrl + Shift + M` to open a formatted preview on the right.
    - If a preview didn't show up, review the instructions on [installing Atom](https://github.com/AguaClara/aguaclara_tutorial/wiki/Installing-Software-Tools), or install the `markdown-preview-enhanced` package.

All Markdown files must be **text files with the `.md` file extension**. All of the text files within the `aguaclara_tutorial` repository are already Markdown files.

## Basic Text

```
Regular text comes out normally.

Leave an empty line between paragraphs.
```

Regular text comes out normally.

Leave an empty line between paragraphs.

## Headers

```
# To write a header, write a pound symbol (#), followed by a space, followed by your
header text.
```

# To write a header, write a pound symbol (`#`), followed by a space, followed by your header text.

```
## Add pound symbols to write lower level (smaller) headers.
```

## Add pound symbols to write lower level (smaller) headers.

## Emphasis

```
*To write in italics, begin and end your text with single asterisks.*
```

*To write in italics, begin and end your text with single asterisks.*

```
**To write in bold, begin and end your text with double asterisks.**
```

**To write in bold, begin and end your text with double asterisks.**

```
***To write in bold and italics, begin and end your text with triple asterisks.***
```

***To write in bold and italics, begin and end your text with triple asterisks.***

```
~~To write in strikethrough, begin and end your text with double tildes.~~
```

~~To write in strikethrough, begin and end your text with double tildes.~~

## Lists

```
1. Numbers followed by a period and space
2. make ordered lists.
```

1. Numbers followed by a period and space
2. make ordered lists.

```
- Dashes followed by a space
- make unordered lists.
```

- Dashes followed by a space
- make unordered lists.

```
1. You can indent
    1. ordered lists
    - or unordered lists
        - to make sublists.
```

1. You can indent
    1. ordered lists
    - or unordered lists
        - to make sublists.

## Links

```
To insert a link, [put the display text in square brackets and the URL in
parentheses](http://aguaclara.cornell.edu).

Unformatted URL's automatically become links: http://aguaclara.cornell.edu
```

To insert a link, [put the displayed text in square brackets and the URL in parentheses](http://aguaclara.cornell.edu).

Unformatted URL's automatically become links: http://aguaclara.cornell.edu

## Images

```
To insert an image, put an exclamation point (!) before a link to the image. ![The
display text appears when you hover over the image.]
(http://aguaclara.cornell.edu/images/logo.png)

You can also link to local files, although they won't show up on Github online.
![This image is in the wiki repository.](../Images/AguaClaraHome.png)
```

To insert an image, put an exclamation point (!) before a link. ![The display text appears when you hover over the image.](http://aguaclara.cornell.edu/images/logo.png)

You can also link to local files, although they won't show up online on Github. ![This image is in the wiki repository.](../Images/AguaClaraHome.png)

## Code Formatting

````
To add formatted code, `begin and end your code with backticks (`) `.

The backtick (`) is usually found under the Esc button on your keyboard. It is NOT an
apostrophe (') !

```
To make a block of formatted code, begin and end your code with triple backticks (`).
```

```python
def foo():
    print("Add the name of your programming language after the first triple backticks
    to add syntax highlighting.")
```
````

To add formatted code, ``begin and end your code with backticks (`) ``.

The backtick (`) is usually found under the Esc button on your keyboard. It is NOT an apostrophe (') !

```
To make a block of formatted code, begin and end your code with triple backticks (`).
```

```python
def foo():
    print("Add the name of your programming language after the first triple backticks to add syntax highlighting.")
```

## Tables

```
| Heading | Above | Dashes |
| --- | :---: | ---: |
| Separate row | entries with | pipes | |
| Use | colons | for alignment |
| Left | Center | Right Aligned |

```

| Heading | Above | Dashes |
| - | :-: | -: |
|Separate row|entries with|pipes \||
| Use | colons | for alignment |
| Left | Center | Right |

## Blockquotes

```
> To add a blockquote, write a greater than symbol (>), followed by a space, followed
by your quoted text.
```

> To add a blockquote, write a greater than symbol (>), followed by a space, followed by your quoted text.

## Horizontal Rules

```
To add a horizontal rule, put three dashes (-) on a line.

---
```

To add a horizontal rule, put three dashes (-) on a line.

---

*For some more ways to use Markdown, check out the [Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet).*

## LaTeX Formatting

In Atom, `Ctrl + Shift + M` will automatically display LaTeX formatted equations within Markdown files. They won't show up on this wiki page, but try pasting this line into a Markdown file in Atom:

```
$$ a^2 + b^2 = c^2 $$
```

Please refer to [this LaTeX tutorial](https://www.latex-tutorial.com/tutorials/amsmath/) to learn how to write equations.

<!-- TODO: Elaborate on writing LaTeX equations. -->

**Now, complete Lesson 1 of the interactive tutorials. It's in the `Interactive-Tutorial-1-Markdown.md` file in your `aguaclara_tutorial` repository.**

**Then, continue with the [Saving Markdown to PDF tutorial](https://github.com/AguaClara/aguaclara_tutorial/wiki/Saving-Markdown-to-PDF).**
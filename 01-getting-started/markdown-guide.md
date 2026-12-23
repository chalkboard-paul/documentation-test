[Home](../README.md) › [Getting started](./README.md) › **Markdown guide**

# Markdown guide

This page shows the Markdown you will use most often when writing pages in this repo. Each section shows the **syntax** first, then **how it renders** on GitHub.

> [!TIP]
> To see the raw syntax of any page, open it on GitHub and click the **Code** button above the page. Click **Preview** to switch back to the rendered view.

## Contents

- [Headings](#headings)
- [Text formatting](#text-formatting)
- [Lists](#lists)
- [Links and images](#links-and-images)
- [Quotes and dividers](#quotes-and-dividers)
- [Code](#code)
- [Tables](#tables)
- [GitHub alerts](#github-alerts)
- [Collapsible sections](#collapsible-sections)
- [Mermaid flowcharts](#mermaid-flowcharts)
- [Page checklist](#page-checklist)

---

## Headings

Use one `#` title at the top of each page, then `##` for main sections and `###` for sub-sections. GitHub builds the page outline and anchor links from these.

````markdown
# Page title
## Main section
### Sub-section
#### Smaller sub-section
````

---

## Text formatting

````markdown
**Bold text**
*Italic text*
***Bold and italic***
~~Strikethrough~~
`Inline code`, useful for file names, commands and field names

A new paragraph starts after a blank line.
To force a line break inside a paragraph, end the line with a backslash\
and carry on writing.
````

**Renders as:**

**Bold text**
*Italic text*
***Bold and italic***
~~Strikethrough~~
`Inline code`, useful for file names, commands and field names

A new paragraph starts after a blank line.
To force a line break inside a paragraph, end the line with a backslash\
and carry on writing.

---

## Lists

````markdown
- Bullet item
- Another bullet item
  - Nested bullet (indent by two spaces)

1. First step
2. Second step
3. Third step

- [x] Completed task
- [ ] Task still to do
````

**Renders as:**

- Bullet item
- Another bullet item
  - Nested bullet (indent by two spaces)

1. First step
2. Second step
3. Third step

- [x] Completed task
- [ ] Task still to do

---

## Links and images

````markdown
[Link to another page in this repo](../README.md)
[Link to an external site](https://docs.github.com)
[Link to a section on this page](#tables)

![Alt text describing the image](../assets/images/example.png)
````

**Renders as:**

[Link to another page in this repo](../README.md)
[Link to an external site](https://docs.github.com)
[Link to a section on this page](#tables)

The image line is not rendered here because `example.png` does not exist. Store images in `assets/images/` and always add alt text.

> [!NOTE]
> Use **relative links** (such as `../README.md`) for pages in this repo, so links keep working if the repo is renamed or cloned elsewhere. Use full `https://` links for external sites only.

---

## Quotes and dividers

````markdown
> This is a quote or call-out.
> It can run over several lines.

---
````

**Renders as:**

> This is a quote or call-out.
> It can run over several lines.

A line of three dashes (`---`) draws a horizontal divider, like the ones between the sections on this page.

---

## Code

Put a language name after the opening backticks to get syntax colouring.

`````markdown
```python
def greet(name):
    return f"Hello, {name}"
```

```powershell
git clone https://github.com/OWNER/REPO.git
```
`````

**Renders as:**

```python
def greet(name):
    return f"Hello, {name}"
```

```powershell
git clone https://github.com/OWNER/REPO.git
```

---

## Tables

Separate columns with `|`. The second row sets alignment: `:---` left, `:---:` centre, `---:` right.

````markdown
| Project   | Status  | Owner    | Budget |
|:----------|:-------:|:---------|-------:|
| Project A | Active  | A. Smith |  1,200 |
| Project B | Planned | B. Jones |    800 |
````

**Renders as:**

| Project   | Status  | Owner    | Budget |
|:----------|:-------:|:---------|-------:|
| Project A | Active  | A. Smith |  1,200 |
| Project B | Planned | B. Jones |    800 |

> [!TIP]
> The columns do not have to line up in the source file, but tidy alignment makes tables much easier to edit. Use `\|` if you need a literal pipe character inside a cell.

---

## GitHub alerts

Alerts are coloured call-out boxes. Start a quote with `[!TYPE]` on its own line, then write the message on the lines below.

````markdown
> [!NOTE]
> Useful information that readers should know, even when skimming.

> [!TIP]
> Helpful advice for doing things better or more easily.

> [!IMPORTANT]
> Key information readers need to succeed.

> [!WARNING]
> Urgent information that needs attention to avoid problems.

> [!CAUTION]
> Advises about risks or negative outcomes of certain actions.
````

**Renders as:**

> [!NOTE]
> Useful information that readers should know, even when skimming.

> [!TIP]
> Helpful advice for doing things better or more easily.

> [!IMPORTANT]
> Key information readers need to succeed.

> [!WARNING]
> Urgent information that needs attention to avoid problems.

> [!CAUTION]
> Advises about risks or negative outcomes of certain actions.

Use alerts sparingly. If every paragraph is a warning, readers stop noticing them.

---

## Collapsible sections

Use these to hide long detail, such as logs or extended examples, until the reader needs it.

````markdown
<details>
<summary>Click to expand</summary>

Hidden content goes here. You can use **Markdown** inside, as long as
there is a blank line after the `<summary>` line.

</details>
````

**Renders as:**

<details>
<summary>Click to expand</summary>

Hidden content goes here. You can use **Markdown** inside, as long as
there is a blank line after the `<summary>` line.

</details>

---

## Mermaid flowcharts

Mermaid turns a few lines of text into a diagram. Put the code in a block that starts with the word `mermaid`. **Claude can help create a mermaid diagram**

`````markdown
```mermaid
flowchart LR
    A[Source system] --> B[Pipeline] --> C[Dashboard]
```
`````

**Renders as:**

```mermaid
flowchart LR
    A[Source system] --> B[Pipeline] --> C[Dashboard]
```

A slightly bigger example, top to bottom, with a decision step:

`````markdown
```mermaid
flowchart TD
    A[New data arrives] --> B{Passes checks?}
    B -- Yes --> C[Load to dashboard]
    B -- No --> D[Raise alert]
```
`````

**Renders as:**

```mermaid
flowchart TD
    A[New data arrives] --> B{Passes checks?}
    B -- Yes --> C[Load to dashboard]
    B -- No --> D[Raise alert]
```

**Quick Mermaid reference**

| Syntax | Meaning |
|:-------|:--------|
| `flowchart LR` | Draw left to right (use `TD` for top to bottom) |
| `A[Text]` | Box with the label "Text" |
| `A(Text)` | Box with rounded corners |
| `A{Text}` | Diamond, used for decisions |
| `A --> B` | Arrow from A to B |
| `A -- Yes --> B` | Arrow with a label |

> [!NOTE]
> Mermaid is built into GitHub, so these diagrams render in the repo and in the wiki. Keep node labels short, and wrap a label in double quotes (`A["Text (with brackets)"]`) if it contains special characters.

---

## Page checklist

Before saving a page, check that:

- [ ] There is one `#` title and it matches the file's purpose
- [ ] The breadcrumb line at the top links to the right parent pages
- [ ] Links to other pages use relative paths and have been clicked to test them
- [ ] Images have alt text and are stored in `assets/images/`
- [ ] Diagrams and tables render correctly in **Preview**
- [ ] The page is listed in the root `README.md` menu or its project's `README.md`

> [!NOTE]
> Alerts and Mermaid diagrams are GitHub features. Other tools that display Markdown may show alerts as plain quotes and diagrams as code, so check how a page looks before relying on it outside GitHub.

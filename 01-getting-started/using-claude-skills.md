\[Home](../README.md)

\# Using Claude skills to write and edit pages



> \[!NOTE]

> This is a generic placeholder. The plan is to create some Claude skills to make creating and editing the documentation easy.



The `team-docs` skill helps Claude write pages in our standard template, follow our naming and linking rules, and keep the menus up to date. It saves you from copying templates by hand or fixing links.



\## Before you start



\- \[ ] The docs repo is cloned on your computer and up to date (in GitHub Desktop, click \*\*Fetch origin\*\*, then \*\*Pull\*\* if prompted)

\- \[ ] The `team-docs` skill is installed in the Claude tool you are using

\- \[ ] You know which project the page belongs to



\## Create a new project page



1\. Open Claude and mention the skill, then give it the basics:



&#x20;  ```text

&#x20;  Use the team-docs skill to create a project page for Project C.

&#x20;  Owner: A. Smith. Status: Planned.

&#x20;  Purpose: Forecast energy use across our portfolio.

&#x20;  ```



2\. Claude creates the project folder and pages from the template, adds the breadcrumb headers, and adds the project to the root `README.md` menu.

3\. Read through what Claude produced. Fill in anything it marked as a placeholder.

4\. Check the changes in GitHub Desktop (see \[Review and publish](#review-and-publish)).



\## Edit an existing page



1\. Tell Claude which page and what to change:



&#x20;  ```text

&#x20;  Use the team-docs skill to update 02-projects/project-a/architecture.md.

&#x20;  Add a new step to the diagram between Pipeline and Dashboard

&#x20;  called "Quality checks", and update the components table.

&#x20;  ```



2\. Claude edits only that page, and updates any menu or link that the change affects.

3\. Review the result before saving it (see below).



\## Other useful requests



| What you want | Example prompt |

|:--------------|:---------------|

| Add a page to a project | `Add a "Data sources" page to Project B using the template.` |

| Check links | `Check the links in the Project A folder and list any that are broken.` |

| Update the menu | `Add the new Incident handling page to the root README menu.` |

| Tidy a draft | `Format my notes below as a page using the team-docs template.` |



\## Review and publish



Claude's changes are saved to the files on your computer, but they are not shared with the team until you publish them.



1\. Open \*\*GitHub Desktop\*\*. The changed files are listed under \*\*Changes\*\*.

2\. Click each file to see what was added (green) and removed (red).

3\. Preview the pages on GitHub after publishing, or in your editor's Markdown preview before, and click a few links.

4\. Write a short summary (for example, "Add Project C pages"), click \*\*Commit to main\*\*, then \*\*Push origin\*\*.



> \[!IMPORTANT]

> Always review Claude's changes before you commit. Claude can make mistakes, such as wrong names, dates or owners, and a quick read catches them.



> \[!WARNING]

> Never include passwords, access keys, personal data or confidential figures in a page. The repo is private to the team, but anyone with access can read every page.



\## Tips



\- Give Claude the project name, owner, status and purpose up front, so fewer placeholders are left to fill in.

\- Ask for one change at a time on an existing page, which makes the changes easier to review.

\- If something looks wrong, tell Claude what to fix, or discard the changes in GitHub Desktop (right-click the file and choose \*\*Discard changes\*\*).

\- See the \[Markdown guide](./markdown-guide.md) for the formatting and diagram syntax that pages can use.


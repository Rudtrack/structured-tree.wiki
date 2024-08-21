# [Structured](https://github.com/dobrovolsky/obsidian-structure) by [Dobrovolsky Bohdan](https://github.com/dobrovolsky)

This is where this plugin gets it’s name from! Structured is a plugin that allows for easier refactoring, renaming and management of hierarchical notes. **An absolute must-have if you use Structured Tree!**

You can find it by searching for “Structured” in the Obsidian Third-party plugin browser.

# [Dataview](https://github.com/blacksmithgu/obsidian-dataview) by [Michael Brenan](https://github.com/blacksmithgu)

An absolutely amazing plugin that allows you to create custom views to list your notes or other data. I personally use this on every parent or high level note to view all notes below it. 

You can find it by searching for “Dataview” in the Obsidian Third-party plugin browser.

I’ll inlcude my default dataview query below:

```jsx
TABLE WITHOUT ID 
title AS "Title",
file.name AS "File Name",
desc AS "Description"
FROM -"Templates"
WHERE startswith(file.name, "FileName.")
SORT file.name ASC
```
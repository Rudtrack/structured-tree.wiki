# Auto Generate Front Matter

This will automatically create the frontmatter (YAML / Propterties) needed for compatibility with [Dendron frontmatter](https://wiki.dendron.so/notes/ffec2853-c0e0-4165-a368-339db12c8e4b/). If you have this setting turned on, it will create the following frontmatter, even if you create the note outside of Structured Tree:

- `id`: a globally unique identifier for the note.
- `title`: your note title. If this is set and Custom Resolver is active, this is the text that will be showed when linking to the note.
- `desc`: optional description about your note.
- `updated`: unix timestamp of when note was updated.
- `created`: unix timestamp of when note was created.

# Auto Reveal

When you open a note and have this setting active, the note will be revealed in your Structured Tree. This can make it easier to navigate the tree.

# Custom Resolver

Allows you to display `title` metadata instead of the file name when linking to a note.

# Custom Graph Engine (Experimental)

An experimental feature that will display graph links between files in a hierarchy, not just to what it is linked to.
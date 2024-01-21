## Alerts
These don't work in Jekyll, but look nice in github wikis.

> [!NOTE]  
> Highlights information that users should take into account, even when skimming.

> [!TIP]
> Optional information to help a user be more successful.

> [!IMPORTANT]  
> Crucial information necessary for users to succeed.

> [!WARNING]  
> Critical content demanding immediate user attention due to potential risks.

> [!CAUTION]
> Negative potential consequences of an action.

```markdown
> [!NOTE]  
> Highlights information that users should take into account, even when skimming.

> [!TIP]
> Optional information to help a user be more successful.

> [!IMPORTANT]  
> Crucial information necessary for users to succeed.

> [!WARNING]  
> Critical content demanding immediate user attention due to potential risks.

> [!CAUTION]
> Negative potential consequences of an action.
```

## Link Tidiness
Most people learn how to link markdown using the inline syntax `[text](/url)`, which is fine, but it may impair legibility when reading the document in plaintext. You can instead use link references which are declared inline like this: `[text][variable]`. That variable then points to another portion of the markdown. By convention, I place all my links at the end of the document, `[variable]: /url`.

Images are created with similar inline syntax `![](url)` and can also use the reference type syntax. Image dimensions can also be constrained in the markdown without any exterior css tooling. simply append `![](url){:width="300px"}` to the end of the image to alter it. Maybe all css properties apply to this concept?

## VS Code Extension
Markdown All in One ([MAO][ext]) has some cool features, I use the list syntax and table formatter commands the most. Installation of the extension also comes with code completion hints.

While on the topic of VS Code, you can preview the marked down text by hitting `Ctrl+K` then `v`, which opens a preview window to the side.

## Frontmatter macro
1. Open Command Palette `Ctrl+Shift+P`
    1. Configure User Snippets
    2. Markdown
    3. Paste the included JSON in between the braces
    4. Save the file
2. Enter markdown document
3. Type "header" (without quotations)
4. Prompt code completion `Ctrl+Space`
5. Hit enter to use the Code Snippet

```json
"front matter generator": {
  "prefix": "header",
  "body": [
    "---",
    "layout:",
    "filename: $TM_FILENAME",
    "title:",
    "author:",
    "date: $CURRENT_YEAR-$CURRENT_MONTH-$CURRENT_DATE $CURRENT_HOUR:$CURRENT_MINUTE:$CURRENT_SECOND\"",
    "categories:",
    "---"
  ],
  "description": "front matter generator"
}
```

You can get pretty quick with this. When making a new markdown file I hit `Ctrl+n` (new file) `Ctrl+k` + `m` (choose language - markdown) `Ctrl+s` (save as). Saving and naming in this step may not be important if you don't care to keep the filename in the frontmatter. It is automatically generated and I'd prefer not to have to change it from Untitled-1.md every time I run this snippet on a new file. You can read more about snippets [here][snip].

[snip]: https://code.visualstudio.com/docs/editor/userdefinedsnippets#_create-your-own-snippets
[ext]: https://marketplace.visualstudio.com/items?itemName=yzhang.markdown-all-in-one
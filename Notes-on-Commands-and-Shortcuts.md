[[/images/ghwiki-header-img20.jpg|Image at the top of each wiki page, all Header Images use abstract geometric motifs]]

# List of Commands and Shortcuts

- [List of Commands and Shortcuts](#list-of-commands-and-shortcuts)
  - [Windows OS (and some applications)](#windows-os-and-some-applications)
  - [IDE](#ide)
  - [Web Browsers](#web-browsers)
  - [Node JS](#node-js)
  - [VS Codium (VS Code, Cursor)](#vs-codium-vs-code-cursor)
  - [Markdown in GitHub](#markdown-in-github)
    - [Alerts (aka 'call-outs')](#alerts-aka-call-outs)

***

##  Windows OS (and some applications)

`Shift + F10` | Equivalent to right-click, opens a content menu usually

## IDE

<details>

<summary>
    <strong>VSCodium / VSCode / Cursor.sh</strong>
</summary>

| Command                      | Description                     |
|:---------------------------- |:------------------------------  |
| `Ctrl + Shift +  G`          | Move to VSC Commit input field  |
| `Ctrl + Shift +  E`          | View project folder contents    |
| `Alt + Up/Down Arrow`        | Move text element up/down rows  |
| `Ctrl + Shift +  E`          | View project folder contents    |
| `Ctrl + Alt + Up/Down Arrow` | Add cursor up/down              |
| `Alt + S`                    | Mark text as ~~strike-through~~ |

</details>

## Web Browsers

<details>
<summary>
    <strong>Chrome Commands</strong>
</summary>

| Command                       | Description                                                   |
|:------------------------------|:------------------------------------------------------------- |
| `Ctrl + L` or `F6`            | Move cursor to URL input area                                 |
| `Alt + F`                     | Open the Chrome menu (only way to access Reading List)        |
| `Ctrl + Shift + O`            | Open the Bookmarks Manager                                    |
| `F12`                         | Open developer tools                                          |
| `F12` then `Ctrl + Shift + C` | Open developer tools and activate the elements selection tool |
| `Ctrl + PgDn / PgUp`          | Move left or right, between open tabs                         |
| `Alt + Space` then `X`        | Maximise the browser window                                   |
| `Ctrl + K`                    | Initiate a search using default search engine                 |
| `Shift + F5`                  | Reload the current page, ignoring cached content              |
| `Ctrl + U`                    | Display the page's Source Code                                |
| `Ctrl + +` or `-`             | Make everything on the page bigger (+) or smaller (-)         |
| `Ctrl + D`                    | Save your current web page as a bookmark                      |
| `Ctrl + Shift + D`            | Save all open tabs as bookmarks in a new folder               |
| `Shift + Scroll`              | Scroll horizontally on the page                               |
| `Alt + Home`                  | Open the Home page in the current tab                         |
| `Space` or `PgDn`             | Scroll down a web page, a screen at a time                    |
| `Shift + Space` or `PgUp`     | Scroll up a web page, a screen at a time                      |

</details>

<details>
<summary>
    <strong>Firefox Commands</strong>
</summary>

| Command             | Description                    |
|:------------------- |:------------------------------ |
| `Ctrl + L`          | Move cursor to URL input area  |

</details>

## Node JS

<details>
<summary>
    <strong>Node JS (NVM, NPM) Commands</strong>
</summary>

| Command                                | Description                                                   |
|:-------------------------------------- |:------------------------------------------------------------- |
| `nvm list`                             | List Node JS versions installed by Node Version Manager (NVM) |
| `nvm install-latest-npm`               | NVM command to Update NPM                                     |
|--------------------------------------- |-------------------------------------------------------------- |
| `npm list`                             | List local packages installed by NPM                          |
| `npm i <package>`                      | Local - Install package.json dependencies via NPM             | 
| `npm un <package>`                     | Local - Uninstall package.json dependencies                   |
| `npm up <package>`                     | Local - Update package.json dependencies                      |
|--------------------------------------- |-------------------------------------------------------------- |
| `npm ls -g`                            | Global - List packages installed by NPM                       |
| `npm -g uninstall <package>`           | Global - Uninstall package.json dependencies                  |
| `npm update -g <package> <package>...` | Global - Update package.json dependencies                     |

</details>

## VS Codium (VS Code, Cursor)

<details>
<summary>
    <strong>VS Codium (VS Code, Cursor) Commands</strong>
</summary>

| Command                                | Description                                                   |
|:-------------------------------------- |:------------------------------------------------------------- |
| `Shift+Alt+Left` or `Shift+Alt+Right`  | Quickly shrink or expand the current selection.               | 
|  |  |
|  |  |

</details>

## Markdown in GitHub

- [GitHub CLI](https://cli.github.com/manual/gh)
- [Git Markdown Guide](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)

<details>
<summary>
    <strong>Alerts (aka 'call-outs')</strong>
</summary>

### Alerts (aka 'call-outs')

> [!NOTE]  
> Highlights information that users should take into account, even when skimming.

```markdown
> [!NOTE]  
```

> [!TIP]
> Optional information to help a user be more successful.

```markdown
> [!TIP]
```

> [!IMPORTANT]  
> Crucial information necessary for users to succeed.

```markdown
> [!IMPORTANT]  
```

> [!WARNING]  
> Critical content demanding immediate user attention due to potential risks.

```markdown
> [!WARNING]  
```

> [!CAUTION]
> Negative potential consequences of an action.

```markdown
> [!CAUTION]
```

</details>


<details>
<summary><strong>Content block Collapsed</strong></summary>

Expanding reveals additional example content within collapsed block.

```ascii
+----------------------------------+---------+------------------------+----------------+
|               Col1               |  Col2   |          Col3          | Numeric Column |
+----------------------------------+---------+------------------------+----------------+
| Value 1                          | Value 2 | 123                    |           10.0 |
| Separate                         | cols    | with a tab or 4 spaces |       -2,027.1 |
| This is a row with only one cell |         |                        |                |
+----------------------------------+---------+------------------------+----------------+

```

</details>

---

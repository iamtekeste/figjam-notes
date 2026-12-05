# Markdown Notes for FigJam

A FigJam widget for taking styled notes in Markdown without leaving your board. Every note is visible to everyone who can open the file. Used by 84k+ people.

[Get it on Figma Community](https://www.figma.com/community/widget/1028465458230585901)

![Markdown Notes in FigJam](.github/cover.png)

## Features

- **Write in Markdown.** Headings, lists, bold, italics and links, in a rich editor built on [Tiptap](https://tiptap.dev).
- **Shared by default.** Notes live in the widget, so everyone in the file sees the same list.
- **Author and date on every note.** Each note shows who wrote it and when.
- **Search.** Fuzzy search across all notes from the widget.
- **Sticks to sections.** The widget is stickable, so it moves with what it's placed on.

## How to use

1. In FigJam, add **Markdown Notes** from the widgets menu.
2. Click **+** to write a note. It saves as you type.
3. Use the search box to find a note, and expand the list to see them all.

## Development

The widget is built with [Create Figma Plugin](https://yuanqing.github.io/create-figma-plugin/), Preact and Tiptap.

```sh
npm install
npm run watch   # rebuilds on change
npm run build   # production build
```

The build generates `manifest.json` and a `build/` folder. To run it locally, open the Figma desktop app and choose **Widgets → Development → Import widget from manifest…**, then pick the generated `manifest.json`.

| Path | What it is |
| --- | --- |
| `src/main.tsx` | The widget on the board: note list, search, new-note button |
| `src/ui.tsx` | The note editor window |
| `src/Tiptap.tsx` | The Markdown editor |

---

Made by [Tekeste](https://tekeste.dev) · [More plugins on Figma Community](https://www.figma.com/@tkmadeit)

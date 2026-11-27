# Local Type Kit

A Figma plugin for teams whose typeface lives on their own machines, not on Figma's servers. Licensed brand fonts often may not be uploaded to a shared font service. Figma's desktop app can still use them, and this plugin does the repetitive work around them across a whole file.

![Local Type Kit, Fonts tab](docs/screenshots/01-fonts.png)

It does four things:

1. **Fonts** lists every font the file uses, in text layers and in local text styles, and marks the ones that are not installed on your machine.
2. **Replace** swaps fonts everywhere: loose text, components, instance overrides and local styles, including mixed text runs. Components change first, so instances only keep the overrides they really have. Text that uses a style follows the style. Preview shows the counts before anything changes.
3. **Styles** creates or updates text styles from a variable collection and binds family, size and line height to the variables.
4. **Assign** gives loose text the one local style that matches its family, weight, size and line height exactly. Where more than one style fits, it leaves the text alone and tells you.

| Replace | Styles | Assign |
|---|---|---|
| ![Replace tab](docs/screenshots/02-replace.png) | ![Styles tab](docs/screenshots/03-styles.png) | ![Assign tab](docs/screenshots/04-assign.png) |

## Safe by design

- No network access. The manifest allows no domains.
- Nothing is uploaded. Fonts load from your machine through the desktop app, the same way Figma uses them anyway.
- Every change has a preview, and every run is one undo step.
- Layers whose font family is bound to a variable are skipped and listed, never unbound.
- The configuration is stored in the file, so the next person runs the same setup.

One limit belongs to Figma, not to the plugin: people without the font installed see it as missing. Local Type Kit tells you where that is the case; it cannot make a font appear on someone else's machine.

## Install

From the Figma Community: open the [plugin page](https://www.figma.com/community/plugin/1698988995876300994) and click *Open in…*

From source:

1. Download or clone this repository.
2. In the Figma desktop app: Plugins → Development → Import plugin from manifest, and pick `manifest.json`.
3. Open a design file and run Plugins → Development → Local Type Kit.

Local fonts need the Figma desktop app, or the Figma font installer when you work in the browser.

## Styles configuration

The Styles tab takes JSON. Variable names are `<group><sizeSuffix>` and `<group><lineHeightSuffix>`; the family comes from a string variable or a fixed name.

```json
{
  "collection": "Typography",
  "sizeSuffix": "/font-size",
  "lineHeightSuffix": "/line-height",
  "styles": [
    { "name": "heading-1", "group": "heading-1", "familyVariable": "font/heading", "style": "Bold" },
    { "name": "body", "group": "body", "family": "Inter", "style": "Regular", "description": "Running text" }
  ]
}
```

## Scripting

The functions in `code.js` are plain Plugin API code and also run without the plugin window, for example from a script or an automation that executes Plugin API code in a file. Set the flag, include `code.js`, then call the functions directly:

```js
globalThis.LOCAL_TYPE_KIT_NO_UI = true;
// … contents of code.js …
const { used } = await scan();
const mapping = [{ from: { family: "Inter", style: "Regular" }, to: { family: "Brand Sans", style: "Regular" } }];
const preview = await replaceFonts(mapping, false, "document"); // "selection" | "page" | "document"
await replaceFonts(mapping, true, "document");
await stylesFromVariables({ collection: "Typography", styles: [{ name: "body", familyVariable: "font/body", style: "Regular" }] });
await assignStyles(true);
await applyMarkedStyles(true); // text layers marked with setSharedPluginData("localtype", "style", "<style name>"), also inside instances
```

The menu command "Replace marked fonts" swaps fonts across the file without the window, by a mapping a script stores on the document with `figma.root.setSharedPluginData("localtype", "replace", JSON.stringify([{ from: { family, style }, to: { family, style } }]))`; the result is written back as `replaceResult`. The menu command "Apply marked styles" runs the last call without the window. It lets a script that cannot load local fonts mark text layers, for example labels inside library instances whose font family is bound to a variable, and leaves the font work to the machine that has the fonts. Bound font variables on a marked layer are released before the style is set. A text style can also carry properties as JSON in setSharedPluginData("localtype", "props", ...); the command sets textCase, letterSpacing, textDecoration and paragraphSpacing on that style first.

### Listening: local fonts without a click

The menu command "Start listening" keeps the plugin running without a window. Start it once per working day in the Figma desktop app, the computer that has your fonts. A script run through Figma's MCP server stores a job on the document, the plugin picks it up, runs it with the installed fonts and writes the result back:

```js
// in use_figma, which runs on Figma's servers
figma.root.setSharedPluginData("localtype", "job", JSON.stringify({
  id: "job-1", // change it for every job
  type: "replaceApply", // scan, replacePreview, replaceApply, markedPreview, markedApply, assignApply, styles, variables, context, code
  args: { mapping: [{ from: { family: "Inter", style: "Regular" }, to: { family: "Brand Sans", style: "Regular" } }], scope: "document" },
}));
// a moment later, in a second call
JSON.parse(figma.root.getSharedPluginData("localtype", "jobResult")); // { id, result } or { id, error }
```

No network access and no extra software are needed, so it works in the Community version. The plugin checks the document every two seconds and on document changes. Type `code` runs an async function body with `figma`, given as `code`; whether the plugin sandbox allows that is not verified. It works on the file it was started in and runs until you stop it. Tested in the desktop app: a `replaceApply` job swapped Inter to ES Rebond Grotesque in one run, and a `code` job listed the local fonts. The plugin writes the time to `listening` every 15 seconds, so a script can check that it still runs. A script sees the result only in a later `use_figma` call, not in the one that stored the job, because Figma freezes the document state while a call runs.

Outside the plugin there is no undo step per run, and the saved configuration is not available.

## Contributing

Issues and pull requests are welcome. The plugin is two files, `code.js` and `ui.html`, with no build step and no dependencies. Please keep it that way, and keep the manifest free of network domains.

## License

MIT, © 2026 David Latz

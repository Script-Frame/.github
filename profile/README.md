<p align="center"><img src="https://raw.githubusercontent.com/Script-Frame/.github/main/profile/assets/sframe.png" width="74" alt="SFrame"></p>
<h1 align="center">SFrame</h1>
<p align="center"><strong>A video editor for AI agents.</strong></p>
<p align="center">AI agents can turn a script into an editable video with SFrame’s CLI or MCP tools.<br>Watch each agent work on the timeline, then take over to fine-tune the cut.</p>
<p align="center"><a href="https://github.com/Script-Frame/sframe-plugin-system-skills/tree/main/plugins/sframe-edit">Editor MCP</a> &nbsp; · &nbsp; <a href="https://github.com/Script-Frame/sframe-plugin-system-skills/tree/main/plugins/sframe-cli">CLI</a> &nbsp; · &nbsp; <a href="#sdks">SDKs</a> &nbsp; · &nbsp; <a href="#plugins">Plugins</a></p>

<p align="center">
  <a href="https://raw.githubusercontent.com/Script-Frame/.github/main/profile/assets/editor.png"><img src="https://raw.githubusercontent.com/Script-Frame/.github/e77ec46130bfc068b5821fbef1231a42db1caff3/profile/assets/editor-actions.webp" width="100%" alt="Illustrated SFrame demo with three cursors. Codex adds a shot, Claude Code moves it to a new track, and Antigravity trims it. You scrub the timeline to review the cut."></a>
</p>

## Edit with AI agents

**Follow each cursor.** When several agents edit the same project through MCP, you can tell them apart by the logo and color of each cursor. Customize the cursors in **Settings → MCP → Cursor**.

**In the editor.** Mark a region in Preview and copy the request to your agent. With edit access through MCP, the agent can inspect the frame, adjust the timeline and capture the result. You can undo the edit in SFrame.

**From the terminal.** Give your agent a project folder. The CLI can inspect scenes, edit clips and render a video without opening the desktop app.

```sh
sframe scene list . --json
sframe annotations list . --json
```

## Made with SFrame

<p align="center">
  <img src="https://raw.githubusercontent.com/Script-Frame/.github/main/profile/assets/mai-mochi.png" width="49%" alt="Mai and Mochi, a 3D animated short">
  <img src="https://raw.githubusercontent.com/Script-Frame/.github/main/profile/assets/doggerland.png" width="49%" alt="Doggerland, an illustrated documentary"><br>
  <img src="https://raw.githubusercontent.com/Script-Frame/.github/main/profile/assets/hanoi.png" width="49%" alt="Hanoi in 1954, an animated history film">
  <img src="https://raw.githubusercontent.com/Script-Frame/.github/main/profile/assets/railway.png" width="49%" alt="An illustrated steam train on the Saigon–My Tho railway">
</p>

## SDKs

Build clips with HTML, CSS and JavaScript. Each SDK includes a versioned browser bundle.

| SDK | What you can build |
| --- | --- |
| [SFrame](https://github.com/Script-Frame/sframe-sdk) | A clip that plays and seeks to an exact frame. |
| [Film](https://github.com/Script-Frame/sframe-film-sdk) | A sequence of shots with camera moves and timed performances. |
| [Character](https://github.com/Script-Frame/sframe-character-sdk) | A reusable character with a rig, swappable outfits and actions. |

## Plugins

In **Settings → Plugins**, download **System Skills** first. To add another pack, paste its repository URL into **Add plugin** and select **Download**.

| Pack | What's inside |
| --- | --- |
| [System Skills](https://github.com/Script-Frame/sframe-plugin-system-skills) | Agent instructions for the editor, CLI, media and sound. |
| [Filmmaking Skills](https://github.com/Script-Frame/sframe-plugin-skills) | Workflows for animation, documentaries and storytelling. |
| [Characters](https://github.com/Script-Frame/sframe-plugin-character) | Characters with editable skins and gestures. |
| [Compositions](https://github.com/Script-Frame/sframe-plugin-comp) | Motion templates with live previews. |
| [Captions](https://github.com/Script-Frame/sframe-plugin-captions) | Subtitle styles with preview images. |
| [Clips](https://github.com/Script-Frame/sframe-plugin-clips) | Titles, stickers, filters, effects and transitions. |

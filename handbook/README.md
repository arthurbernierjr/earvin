# Earvin handbook artwork

Open `artifacts/handbook/index.html` after running `npm run docs` at the Earvin root. The handbook includes source listings. Keep it private. The offline copy uses local posters, short silent videos and screenshots. It works without a web server. The deployment CLI does not use the studio.

## Update a visual step

1. Read the Markdown procedure. Run the corresponding CLI in a disposable environment. Use example domains and hide addresses, filenames and credentials before recording. For a command that needs a real deployment, show the command alone and label it **Command example**.
2. Add the terminal PNG in `media/shots`. Put a matching `kind` and selectable `text` in `terminals.json`. Omit prompt characters from commands. Keep the selection arrow in menus. Check the image and text for sensitive information.
3. In `placements.json`, choose the Markdown file and generated heading ID. A terminal entry has a position, image stem and a caption explaining what to check. Diagram entries have a position and scene name. Positions are `p` for the first paragraph, a quoted number for the matching code block, or `end`. In the introduction, `lead` uses the first paragraph if present. Use `graph` to replace an existing text diagram while retaining its source. An asterisk selects the first matching graph in the file.
4. Rebuild. From the root, with the repository dependencies and Playwright Chromium installed, run `node -r mambascript/register handbook/check.mamba`. Check the chapter in a browser too. A code block can change meaning while keeping its position.

## Render a Remotion scene

The normal handbook build copies the rendered files. Install the isolated studio dependencies only when changing a scene. Use Node 24 and Chromium with Fira Sans and Fira Mono available. Earvin supplies the MambaScript compiler from the parent installation. Set `EARVIN_CHROME` to your Chromium executable if you use a local browser.

```sh
cd handbook
npm ci --ignore-scripts
node -r mambascript/register render.mamba rollback
cd ..
npm run docs
```

Edit the lesson, labels and connector layout in `scenes.json`. Use `scene.mamba` for the drawing and timing. The example regenerates both rollback files. Without a scene name the renderer fills in missing outputs. A shared design change needs a named render of every affected scene. Keep both the still and its matching six-second clip in `media/plates`. Review layout, labels and direction at full size before distributing the handbook.

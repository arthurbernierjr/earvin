# Earvin handbook artwork

Run `npm run docs` from the Earvin root and open `artifacts/handbook/index.html`. Follow the moving highlight from one card to the next. Select **Pause diagram** to study a step or **Full size** to open a still vector you can zoom in on. **Read the diagram** lists the steps in order.

The page starts still if your device requests reduced motion. You can play an individual diagram whenever you like. Without JavaScript, the picture, full-size link and transcript still work. Everything needed for reading ships with the handbook, including the terminal screenshots. Check the included source listings before sharing a build from a private checkout.

## Update a visual step

1. Read the Markdown procedure. Run the corresponding CLI in a disposable environment. Use example domains and hide addresses, filenames and credentials before recording. For a command that needs a real deployment, show the command alone and label it **Command example**.
2. Add the terminal PNG in `media/shots`. Put a matching `kind` and selectable `text` in `terminals.json`. Omit prompt characters from commands. Keep the selection arrow in menus. Check the image and text for sensitive information.
3. In `placements.json`, choose the Markdown file and generated heading ID. A terminal entry has a position, image stem and a caption explaining what to check. Diagram entries have a position and scene name. Positions are `p` for the first paragraph, a quoted number for the matching code block, or `end`. In the introduction, `lead` uses the first paragraph if present. Use `graph` to replace an existing text diagram while retaining its source. An asterisk selects the first matching graph in the file.
4. Rebuild. From the root, with the repository dependencies and Playwright Chromium installed, run `node -r mambascript/register handbook/check.mamba`. Check the chapter in a browser too. A code block can change meaning while keeping its position.

## Change a diagram

Edit the wording, step order and layout in `scenes.json`. The build draws each scene with `diagram.mamba`. It puts the SVG directly in the chapter and saves a standalone copy under `artifacts/handbook/media/plates`. After rebuilding, follow the arrows and compare the steps with the transcript. In a two-row sequence, read the bottom row from right to left.

The highlight moves along the connectors using the `earvin-flow` keyframes in `tools/manual.css`. The MambaScript in `tools/playback.mamba` pauses offscreen figures and handles each reader's motion preferences. The CLI has no dependency on this code.

## Export a clip for another channel

Only a standalone PNG or MP4 export needs Remotion. Use Node 24 and Chromium with Fira Sans and Fira Mono available. Earvin supplies the MambaScript compiler from the parent installation. Set `EARVIN_CHROME` to your Chromium executable if you use a local browser.

```sh
cd handbook
npm ci --ignore-scripts
node -r mambascript/register render.mamba rollback
cd ..
```

This example renders the rollback scene to `media/plates`. Running the renderer without a name fills in missing files. Name each scene you want to refresh after a drawing change. These optional exports stay outside the website.

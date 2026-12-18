<!--
Use this guide when checking the executable that npm installs or preparing
the files a server owner will receive. It connects the compiler output to
the package entry point, the Linux kit and the destination host check.
The last section explains how to read and check the source offline.
-->

# Preparing the Earvin executable

The root build compiles the engine and CLI first. Its last step runs [cli.mamba](cli.mamba) to prepare `dist/cli/earvin.js` for the `earvin` binary declared in the root package. The tool keeps any existing interpreter line, otherwise prepends `#!/usr/bin/env node`, then sets mode `0755` on every run.

From the repository root with Node 24 and the locked dependencies installed, run

```sh
npm run build
dist/cli/earvin.js --help
```

A missing output file means the compiler needs to finish first. Check the CLI output directory in the root build command. If invoking the file directly fails while invoking it through Node succeeds, check the first line, executable permissions and the Node version selected by the shell.

When changing the binary name or layout, update the root package's `bin` entry, this tool's relative path and the service unit paths together. Run `npm run test:install` from the root to check an actual packed installation in a separate directory.

## From the checkout to a host

Run `npm run kit -- /absolute/path/to/a-new-file.tgz` from the repository root. [kit.mamba](kit.mamba) packs Earvin, resolves its production dependency in an empty directory and includes the running Node binary. Treat the printed hash as a separate check on what arrives. Compare the server to the signed build target with [check-host.mamba](check-host.mamba) using the [first deployment instructions](../docs/linode.md).

## Read offline

Run `npm run docs` in a trusted checkout. [site.mamba](site.mamba) renders the authored Markdown and links to escaped copies of the source alongside each chapter. [manual.css](manual.css) keeps the diagrams and command blocks readable on phones. Open `artifacts/handbook/index.html` locally. Check which source files are included before sharing a build from a private checkout.

[visuals.mamba](visuals.mamba) places each SVG beside its instructions and gives the arrows unique IDs so multiple diagrams can share a chapter. [playback.mamba](playback.mamba) controls when the CSS animation runs. Test the diagrams, zoom links, transcripts and terminal screenshots with `node -r mambascript/register handbook/check.mamba` after installing Playwright Chromium.

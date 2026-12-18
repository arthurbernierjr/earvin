# Media for the offline handbook

Follow a chapter from its heading in `../placements.json` to a screenshot in [shots](shots/) or a diagram in [plates](plates/). The offline build copies these files to the reader’s computer. Keep account data, server addresses and live credentials out of every capture, including the expanded transcript.

Run `npm run docs` from the repository root and then `node -r mambascript/register handbook/check.mamba`. An unreferenced capture fails the media count. Open the chapter too. A picture can load correctly yet illustrate the wrong step.

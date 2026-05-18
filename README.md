# Channel Exporter
A Vencord plugin to export messages from any Discord channel you can see.

## Features
- Export messages to `.txt` and `.json` or a `.zip` folder containing both
- Limit by message count or date
- Runs entirely inside discord client

## Installation
1. Copy the `channelExporter` folder into your Vencord `src/userplugins/` directory
2. Run `pnpm build` in your Vencord folder
3. Run `pnpm inject` in your Vencord folder
    * If it says it's already patched, ignore it and press enter to repatch
4. Enable **Channel Exporter** in Vencord settings > Plugins

## Usage
Click the small Download button at the top right, which will bring up a modal. Choose the setting in the modal, and the export method. Click the export button to export.

## License
GPL-3.0
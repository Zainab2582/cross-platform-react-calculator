![Project Banner](docs/images/readme-banner.svg)

# Cross-Platform React Calculator

A legacy cross-platform calculator app that shares React-based code across web, desktop, and mobile targets.

## Project Type

Web, desktop, and mobile app

## Tech Stack

- React
- React Native
- NW.js
- Electron
- Flux
- Grunt
- Webpack

## Key Features

- Shared calculator logic for multiple UI targets
- Web, NW.js, Electron, iOS, and Android entry points
- Flux-style state management and legacy React routing
- Existing Grunt, Webpack, Jest, and React Native scripts

## Folder Structure

- src/ - shared calculator source code
- android/ and ios/ - mobile project files
- config/ - build and platform configuration
- test/ - Jest tests
- package.json - legacy npm scripts and dependencies

## Installation

- Use an older Node.js environment compatible with the package versions.
- Run npm install from the project folder.
- Some native/mobile targets may require legacy React Native tooling.

## Run Command

- npm run serve-web
- npm run serve-nw
- npm run serve-electron
- npm start starts the React Native packager

## Build Command

npm run build

## Usage

Use this repository as a focused project workspace. Start with the files listed in the folder structure section, then follow any project-specific notes in nested README files or configuration files.

## Screenshots

No verified screenshots are included yet. Add real application or notebook screenshots under docs/images/ when available.

## Deployment Notes

The web distribution can be generated with the build script. Desktop and mobile packaging require their respective legacy toolchains.

## Credits and Attribution

The README banner is an original local SVG created for this repository at docs/images/readme-banner.svg. No external image assets were used.

## Disclaimer

The package metadata points to an existing MIT-licensed open-source calculator project. Keep upstream attribution and license information when publishing.

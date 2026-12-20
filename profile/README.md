<p align="center">
  <a href="https://iofabrik.com/"><img src="https://avatars.githubusercontent.com/u/258942474?v=4&amp;s=160" alt="IOFabrik website" width="96" height="96"></a>
</p>

<h1 align="center">IOFabrik</h1>
<p align="center"><strong>Git for industrial automation</strong></p>
<p align="center">
  <a href="https://github.com/IOFabrik/IOFabrik-CE/releases/latest"><img src="https://img.shields.io/badge/Download_for_Windows_x64-0969da?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="Download IOFabrik for Windows x64"></a>
</p>
<p align="center">
  <a href="https://iofabrik.com/docs/getting-started/installation/">Installation</a>
  · <a href="https://iofabrik.com/docs/">Documentation</a>
  · <a href="https://github.com/IOFabrik/IOFabrik-CE">Desktop app</a>
  · <a href="https://github.com/orgs/IOFabrik/discussions">Discussions</a>
</p>

[IOFabrik Community Edition](https://github.com/IOFabrik/IOFabrik-CE) helps PLC and HMI engineers review changes before they share a project. Edit in your usual engineering software, then compare revisions and save your work locally. Connect to GitHub when you want a teammate to review it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://iofabrik.com/img/diff-screenshot-dark.png">
  <img src="https://iofabrik.com/img/diff-screenshot-light.png" alt="A ladder comparison shows a contact moving from a parallel branch into series and an operand changing from Cooker1 to Cooker2.">
</picture>

In this rung, the contact for `Cooker1.BIT_Logic[3].8` moved out of a parallel branch. The revised logic now requires that contact to be true for the coil to turn on.

## Work with Logix Designer files

- **Review a project.** [Open a project folder](https://iofabrik.com/docs/getting-started/open-a-project/) in IOFabrik to compare ladder logic, electrical drawings, images, and text.
- **Build a viewer.** [Ladder Visualizer](https://github.com/IOFabrik/ladder-visualizer) provides a TypeScript parser and React components for displaying and comparing `.L5X` exports.
- **Generate an ACD preview.** [LDSDK Service](https://github.com/IOFabrik/LDSDK-Service) uses the Logix Designer SDK on Windows to export a saved `.ACD` file. Teammates can inspect a verified preview without the SDK.

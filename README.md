# EMF Cloud

EMF Cloud provides open-source building blocks for modeling tools that run in VS Code, Eclipse Theia or any web app, on a server or entirely in the browser. Text, diagrams and forms edit one live model, and AI agents can work on it through the same API as the editors.

Most new tools and migrations start with [Hydranium](https://github.com/eclipse-emfcloud/hydranium), one language server built on [Langium](https://langium.org/) that serves this model to every editor. [Model Hub](https://github.com/eclipse-emfcloud/modelhub) and the [EMF Model Server](https://github.com/eclipse-emfcloud/emfcloud-modelserver) cover narrower cases.

For more information, please visit the [EMF Cloud website](https://eclipse.dev/emfcloud/) and try the [live demo](https://eclipse-emfcloud.github.io/hydranium/), which runs completely in your browser. If you have questions, contact us on our [discussions page](https://github.com/eclipse-emfcloud/emfcloud/discussions) and have a look at our [support options](https://eclipse.dev/emfcloud/support/).

<div align="center">
  <a href="https://eclipse-emfcloud.github.io/hydranium/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://eclipse.dev/emfcloud/assets/img/shots/demo-workbench-dark.webp">
      <img src="https://eclipse.dev/emfcloud/assets/img/shots/demo-workbench-light.webp" alt="The order-flow demo: text, diagram and form editors on one workspace, with the server log of the web worker below." width="85%">
    </picture>
  </a>
  <br/>
  <a href="https://eclipse-emfcloud.github.io/hydranium/"><b>Open the live demo</b></a>
</div>

## Getting started

Create a new Hydranium project with the CLI:

```sh
npx @hydranium/cli init
```

The [getting started guide](https://eclipse.dev/emfcloud/documentation/hydranium/adopting/getting-started/) walks through the next steps. Please note that Hydranium is still alpha: the API changes between releases, so pin exact versions and use the same version for every `@hydranium/*` package (see [status and limitations](https://eclipse.dev/emfcloud/documentation/hydranium/adopting/status/)).

If you are coming from Eclipse RCP and EMF, the [migration guide](https://eclipse.dev/emfcloud/migration/) maps each part of an RCP modeling tool to its counterpart in this stack. To find out which component fits your situation, have a look at the [components overview](https://eclipse.dev/emfcloud/components/).

## Components

* [hydranium](https://github.com/eclipse-emfcloud/hydranium): text, diagrams and forms on one live model, for modeling languages built on Langium
* [modelhub](https://github.com/eclipse-emfcloud/modelhub): TypeScript model management with JSON Patch commands, undo and redo, for tools without text editing or reference indexing
* [emfcloud-modelserver](https://github.com/eclipse-emfcloud/emfcloud-modelserver): Java server that exposes existing EMF models to web editors over REST and JSON-RPC
  * [modelserver-node](https://github.com/eclipse-emfcloud/modelserver-node)
  * [emfcloud-modelserver-theia](https://github.com/eclipse-emfcloud/emfcloud-modelserver-theia)
  * [modelserver-glsp-integration](https://github.com/eclipse-emfcloud/modelserver-glsp-integration)
  * [model-validation](https://github.com/eclipse-emfcloud/model-validation)
  * [emfjson-jackson](https://github.com/eclipse-emfcloud/emfjson-jackson)

Further repositories:

* [theia-tree-editor](https://github.com/eclipse-emfcloud/theia-tree-editor)
* [jsonforms-property-view](https://github.com/eclipse-emfcloud/jsonforms-property-view)
* [ecore-glsp](https://github.com/eclipse-emfcloud/ecore-glsp)
* [coffee-editor](https://github.com/eclipse-emfcloud/coffee-editor)

## Built on

* [Eclipse Langium](https://langium.org/)
* [Eclipse GLSP](https://eclipse.dev/glsp/)
* [Eclipse Theia](https://theia-ide.org/)
* [VS Code](https://code.visualstudio.com/)
* [JSON Forms](https://jsonforms.io/)

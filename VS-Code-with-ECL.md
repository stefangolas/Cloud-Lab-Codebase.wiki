First, install VS Code [here](https://code.visualstudio.com/download)

Next, follow [these](https://github.com/WolframResearch/vscode-wolfram) instructions to install the Wolfram syntax highlighting package in VS Code.

Now you will be able to use the .wl ending to specify Wolfram syntax highlighting. From here, you can edit code to then paste into the Command Center.

### Syntax highlighting instructions
<!--  filter me START -->
Install the Wolfram Language extension from the [Visual Studio Code Marketplace](https://marketplace.visualstudio.com/items?itemName=WolframResearch.wolfram).

The extension must be installed from Wolfram Research.
<!--  filter me END -->

LSP functionality uses a Wolfram kernel to run as a language server.

This requires Wolfram System 12.1 or higher.

The Wolfram Language extension depends on [LSPServer paclet](https://github.com/WolframResearch/lspserver) to provide LSP functionality.

Install LSPServer paclet and its dependencies by running this Wolfram Language code:
```
PacletInstall["CodeParser"]
PacletInstall["CodeInspector"]
PacletInstall["CodeFormatter"]
PacletInstall["LSPServer"]
```

If properly setup, you should have syntax highlighting and linting of Wolfram Language `.wl` files.

Test this by typing this into a new `.wl` file and saving it:
```
Which[a, b, a, b]



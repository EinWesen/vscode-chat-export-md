# vscode-chat-export-md
This is just a small plugin mainly for my personal use.

Maybe someone els efind it usefull as well.

## Features

Adds a icon to chat view and command to the command palette to export the copilot chat as a markdown file instead of json.

Tool-call output can be set to **Full** (include inputs and outputs), **Summary only** (show the invocation and available tool/MCP names without payloads), or **Omit tool calls**. Choose **Always ask** to select a mode for each export; **Summary only** is preselected. Configure this with `einwesen.chat-export-md.defaultToolCallMode`, which defaults to **Always ask**.

Set `einwesen.chat-export-md.preferredToolCallMessage` to choose between the invocation wording and the past-tense wording. It defaults to **Invocation message** and falls back to the other wording when the preferred one is unavailable.

Thinking blocks can be included with `einwesen.chat-export-md.preferredThinkingBlockMode`. Set it to **Full** to include them, **Omit thinking blocks** to exclude them, or **Always ask** to choose for each export. It defaults to **Omit thinking blocks**.

`einwesen.chat-export-md.thinkingBlockDetectionMode` controls which text is treated as thinking. **Explicit thinking parts only** is the default. **Include pre-tool progress** opts into a heuristic that treats untagged assistant messages before tool calls as thinking blocks.


## Known Issues

None so far


## Acknowledgements

The logic for creating the markdown file was converted with Copilot from the following project:
https://github.com/peckjon/copilot-chat-to-markdown/

Thanks for the great work :)
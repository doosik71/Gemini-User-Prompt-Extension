# Gemini User Prompt Extension

## Overview

- This is a simple browser extension to manage and use custom text summary prompts for Gemini.
- The extension allows users to store, update, and delete prompts in the browser's local storage and interactively paste those prompts into the Gemini input area.

## Features

- **Prompt Management**: Add, update, delete, and view a list of predefined prompts.
- **Local Storage**: Prompts are saved in the browser’s local storage for persistence between sessions.
- **Dynamic Prompt Insertion**: Prompts can be inserted into the Gemini input area, with text templates dynamically filled using clipboard content.
- **User Interface**: Includes buttons and a dropdown for managing prompts.
- **Keyboard Shortcut**: Pressing `F9` triggers automatic pasting of the selected prompt.

## Usage

- This extension operates on Gemini.com.
- Press "⊞" button on the right top corner to open prompt panel.
- Select a prompt to execute.
- You must have text in clipboard to paste into "{{text}}".
- Press "▶️" button to execute prompt.
- If the prompt ends with a ' ' (space character), automatic execution is disabled and it waits for the user's additional input.

Once installed, you will see a button labeled "Open Prompt" at the top right of your browser. Clicking this button opens a popup that lets you:

- **Add a new prompt**: Add a custom summary prompt by typing into the text area and clicking "Add \[➕]".
- **Update an existing prompt**: Select a prompt from the dropdown, modify it, and click "Update \[🖊️]".
- **Delete a prompt**: Select a prompt from the dropdown and click "Delete \[❌]".
- **Paste text**: Use the "Paste \[▶️]" button to paste clipboard content into the currently selected prompt, automatically replacing `{{text}}` placeholders.

### Example Prompts

Here are some example prompts you can manage with this tool:

```text
Please explain the following in detail.
---
{{text}}
```

```text
Please summarize the key points using Markdown bullet style.
---
{{text}}
```

## Conclusion

- This tool streamlines the process of managing and using predefined prompts within Gemini.
- By leveraging local storage, dynamic UI elements, and prompt templates, users can efficiently interact with Gemini, enhancing productivity for tasks like content summarization, code generation, and language translation.

## Version History

- v0.0.1

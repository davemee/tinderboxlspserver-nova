# Tinderbox Action Code LSP

A Language Server Protocol (LSP) implementation for Tinderbox Action Code, providing rich editing features in VS Code.

## Features

### 1. Code Completion
- **Operators**: Autocomplete for all standard Tinderbox operators (e.g., `linkTo`, `collect`).
- **Attributes**: Suggestions for System Attributes (e.g., `$Name`, `$Text`) and User Attributes.
- **Keywords**: Completion for reserved words (`if`, `else`, `var`, `function`).
- **Variables & Functions**: Dynamic completion for locally declared variables (`var:string vStr`) and functions.
- **Snippets**: Function completion includes argument placeholders.
![Completion](https://github.com/fryagbye/tinderboxlspserver/raw/main/images/completion.gif)

### 2. Hover Documentation
- **Operator Details**: Hover over an operator to see its syntax, return type, and description.
- **Attribute Info**: View descriptions and types for System Attributes.
- **Bilingual Support**: Toggle between English and Japanese descriptions via `tinderboxActionCodeServer.language`.
![Hover](https://github.com/fryagbye/tinderboxlspserver/raw/main/images/hover.gif)

### 3. Validation / Diagnostics
- **Syntax Checking**: Detects unclosed strings and missing semicolons (heuristic-based).
- **Reserved Words**: Warns if a reserved word (e.g., `number`, `if`) is used as a variable name.
- **Smart Quotes**: Warns about smart quotes (`“`, `”`) which are invalid in Action Code.
- **Case Mismatch**: Warns if an identifier has incorrect casing (e.g., `$name` vs `$Name`).



### 4. Definition & References
- **Go to Definition**: Jump to the definition of user-defined functions, variables, and arguments within the document.
- **Scope Awareness**: Context-sensitive jumping that correctly resolves variables even when multiple functions share the same identifier names.

## Configuration

| Setting | Description | Default |
| :--- | :--- | :--- |
| `tinderboxActionCodeServer.maxNumberOfProblems` | Maximum number of problems reported. | `1000` |
| `tinderboxActionCodeServer.language` | Language for descriptions (`en` or `ja`). | `en` |

## Usage
- Files with the `.tbxc` extension are automatically recognized as Tinderbox Action Code and will provide full IDE support.
- If you are working with other file types (like `.txt`), you can manually set the language mode to **Tinderbox Action Code** via the Language Mode selector in the VS Code status bar.

## Requirements
- VS Code 1.75.0 or higher.


## Known Issues
- The parser is regex-based, so complex nested structures may occasionally trick the validation logic.

## Release Notes

### 0.1.9
- Fix: Resolved a crash (`Invalid regular expression`) caused by unescaped special characters (like unclosed parentheses) during hover/completion.

### 0.1.8
- Feature: **Go to Definition** (Scope-aware jumping for functions/variables).
- Fix: Hover for chained expressions (e.g., `$Text(aID).eachLine()`).
- Fix: Enhanced hover for untyped variables, loop variables, and arguments.
- Fix: Robust operator name matching (cleaner identification of iterators).

### 0.1.7
- Doc: Added information about `.tbxc` extension support.
- Doc: Improved layout for release notes.

<details>
<summary>Earlier Releases</summary>

### 0.1.6
- Fix: Localization (Japanese setting now works).
- Fix: Validation (Smarter semicolon check).

### 0.1.5
- Fix: Data Type Hover (shows type info in `var:type`).
- Fix: Packaging configuration.

### 0.1.4
- Fix: Robust Dot Completion (Scope, Chains, Arguments).
- Fix: Double Insertion (Parens, $).
- Fix: Global Function Hover.

### 0.1.3
- Feature: Type-aware Dot Completion (filters based on scoped types).
- Fix: Attributes excluded from dot completion suggestions.
- Fix: Expanded Operator Scope logic (IsDotOp/OpScope).

### 0.1.2
- Fix: CSV parsing issues (TextJa display, $Name hover).
- Doc: Updated license attribution.

</details>

## Acknowledgments
The data used in this extension (reserved word, operators, functions and attributes) is adapted from [A Tinderbox Reference File ('aTbRef')](https://atbref.com/) by Mark Anderson, which is licensed under a [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/). Modifications were made to format the data for this LSP server.


<!--
👋 Hello! As Nova users browse the extensions library, a good README can help them understand what your extension does, how it works, and what setup or configuration it may require.

Not every extension will need every item described below. Use your best judgement when deciding which parts to keep to provide the best experience for your new users.

💡 Quick Tip! As you edit this README template, you can preview your changes by selecting **Extensions → Activate Project as Extension**, opening the Extension Library, and selecting "tinderboxlspserver-nova" in the sidebar.

Let's get started!
-->

<!--
🎈 Include a brief description of the features your extension provides. For example:
-->

**tinderboxlspserver-nova** provides deep integration with **An Important Language**, including the most important feature, something that's really helpful, and _a little-known secret!_

<!--
🎈 It can also be helpful to include a screenshot or GIF showing your extension in action:
-->

![](https://nova.app/images/en/dark/editor.png)

## Requirements

<!--
🎈 If your extension depends on external processes or tools that users will need to have, it's helpful to list those and provide links to their installers:
-->

tinderboxlspserver-nova requires some additional tools to be installed on your Mac:

- [Node.js 8.2.0](https://nodejs.org) and NPM 5.2.0 or newer

<!--
✨ Providing tips, tricks, or other guides for installing or configuring external dependencies can go a long way toward helping your users have a good setup experience:
-->

> To install the current stable version of Node, click the "Recommended for Most Users" button to begin the download. When that completes, double-click the **.pkg** installer to begin installation.

## Usage

<!--
🎈 If your extension provides features that are invoked manually, consider describing those options for users:
-->

To run tinderboxlspserver-nova:

- Select the **Editor → tinderboxlspserver-nova** menu item; or
- Open the command palette and type `tinderboxlspserver-nova`

<!--
🎈 Alternatively, if your extension runs automatically (as in the case of a validator), consider showing users what they can expect to see:
-->

tinderboxlspserver-nova runs any time you open a local project, automatically lints all open files, then reports errors and warnings in Nova's **Issues** sidebar and the editor gutter:

![](https://nova.app/images/en/dark/tools/sidebars.png)

### Configuration

<!--
🎈 If your extension offers global- or workspace-scoped preferences, consider pointing users toward those settings. For example:
-->

To configure global preferences, open **Extensions → Extension Library...** then select tinderboxlspserver-nova's **Preferences** tab.

You can also configure preferences on a per-project basis in **Project → Project Settings...**

<!--
👋 That's it! Happy developing!

P.S. If you'd like, you can remove these comments before submitting your extension 😉
-->

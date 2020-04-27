This page outlines the changes in line for the next release of XPath Embedded.

***

# Features

- Formatting
  - Generic XML now also formatted
  - Where there is no formatting, new lines are added as well as indents
- XML Well-Formedness Checking
  - See issue: [#6](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/6)
- Diagnostics
  - Unused variables and parameters highlighted
    - XSLT
      - Variables
      - Global Parameters
      - Function and Template Parameters
    - XPath
      - Let, For, Some and Every Expression variable declarations
      - Anonymous function parameters
  - Warnings for unresolved references to variables
  - XPath bracket-matching errors reported
  - XPath if/else matching errors reported
- Code Snippets
  - Boiler-plate code for common XSLT instructions/structures
- Saxon XSLT Task Provider
  - New presets for resolving problem item locations
- Syntax Highlighting
  - XMLNS declarations have new token type
  - Anonymous functions have dedicated token type
- Outline View
  - XSLT elements tree-view shown in the VSCode Outline view
  - 'BreadCrumb' view showing context of current XSLT element selection
- Symbol Features
  - XSLT can be navigated using symbol-name lookup
    - XSLT Function names
    - XSLT Variable and Parameter names

# Resolved issues

- Syntax highlighting for attributes with {{ was corrupt

# Screenshots demonstracting a few features

*Outline View*

![screenshot](images/outline-view.png)

*Symbol Lookup*

![screenshot](images/symbol-lookup.png)

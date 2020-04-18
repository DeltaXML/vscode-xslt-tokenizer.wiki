This page outlines the changes in line for the next release of XPath Embedded.

***

# Features

- Formatting
  - Generic XML now also formatted
  - Where there is no formatting, new lines are added as well as indents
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
- Task Provider
  - New presets for resolving problem item locations
- Syntax Highlighting
  - XMLNS declarations have new token type
  - Anonymous functions have dedicated token type

# Resolved issues

- Syntax highlighting for attributes with {{ was corrupt

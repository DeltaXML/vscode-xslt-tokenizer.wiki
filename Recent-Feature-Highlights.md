## Language
- XSLT 4.0 (proposed) support updated to align with Saxon 12
- Special support for `parse-html()` function

## Editing
- Locking source XML file for auto-completion
- Improved auto-completion for source XML elements/attributes
- Auto-completion trigger is now more targetted
- Improved syntax highlighting
  - Map lookup names
  - Map keys
  - Wild-card operator for name-tests: `@*:class`

## Refactoring
- Extract function
- Extract template
- Extract variable

## Debugging
- Support for `ext:print()` function inside `<xsl:message>` instructions

## Navigation
- Selection of any part of an attribute triggers symbol-selection

## Linter
- Reports 'missing context' problems inside XSLT functions

## Running XSLT
- New SaxonJS task properties
- New 'QuickPick file' commands available for variable substitution in XSLT tasks
  - Source XML
  - XSLT
  - Result File

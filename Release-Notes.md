[XSLT/XPath extension for VS Code](https://marketplace.visualstudio.com/items?itemName=deltaxml.xslt-xpath)
## Release 2.4.0
*Not yet released*

## Features
- **XProc 3 pipelines**: `.xpl` and `.xproc` files are now supported, following XProc 3.1 as XML Calabash implements it. XPath is highlighted and checked in expressions and value templates, with the options and variables in scope. Problems are shown as you type, with their XProc error codes: unknown steps, options and ports, required options and input ports that are missing, values that aren't allowed, and connections - a step or port that can't be read there, loops, and duplicate step names - and an `href` whose file isn't found. A stylesheet written inside the pipeline, for a step's `stylesheet` port, is checked as an XSLT file is. Auto-completion offers the standard steps, XML Calabash's extension steps and those the pipeline declares or imports, each inserted with its required options and ports - and options and their values, ports, step names and XPath - with hover help for steps, options, ports and functions. Quick fixes add a required option, connect an input port or import an extension step's library. Go to Definition, Find All References and Rename Symbol work for step names, ports, options, variables and step types, with links for `href` and an Outline showing each step's name and type. An XProc 1.0 pipeline is only checked as XML. See [XProc](https://deltaxml.github.io/vscode-xslt-xpath/xproc.html)
- **Running XProc pipelines with XML Calabash 3**: with the new `XSLT.tasks.xmlCalabashPath` setting - the folder XML Calabash is installed in - **XProc: Quick Run with XML Calabash**, or the play button in the editor's title bar, runs the pipeline in the active editor. The first run asks for the input files and saves an `xproc` task in `tasks.json`, which later runs reuse; each run asks for the result file and the values of required options. **XProc: Edit Quick Run Task (XML Calabash)** opens the task, to set the pipeline's inputs, outputs, options, serialization and other XML Calabash options. Above each `p:input` and `p:output` of the pipeline is the file its task has for that port - for a result file picked at each run, the one picked last - which opens when clicked. The `XSLT.resources.catalog` XML catalog is passed to XML Calabash, and errors are listed in the Problems view. A workspace folder must be open. See [Running a pipeline](https://deltaxml.github.io/vscode-xslt-xpath/xproc.html#running)
- **The documents of each XProc step**: **XProc: Run and Show Step Documents** runs the pipeline as Quick Run does, then shows links above each step to the documents it read and wrote, and to compare its input with its output - for each run of a step in a loop, for the steps before an error, and for the steps of imported libraries. See [Seeing what each step did](https://deltaxml.github.io/vscode-xslt-xpath/xproc.html#step-documents)
- **`@value` tags for enumeration types**: in the `xdoc-md` documentation note of an `xsl:item-type` with an enumeration type, `@value` documents each value, as `@field` does each field of a record type - e.g. `@value red for warnings`, or `@value 'dark red'` for a value that isn't an NCName. A value's text is shown in hover help on a string literal that's a value of the type, e.g. `'red'` in `select="'red'"`, with each value in the hover help on the type - or a variable, parameter or record field with it - and with the values in auto-completion; for a type declared as another, or as a choice of types, the text comes from the type declaring the value. Rename Symbol (F2) on a value renames its `@value` tags too, and works from a tag; Find All References lists them. Within a note, `@` offers `@value` for an enumeration type, and `@value` the values not yet documented; **Add documentation note** adds an `@value` for each value; and an unknown or duplicate `@value`, or one where there's no enumeration type, is a warning - once a note has `@value` tags, the values without one are reported, with an **Add missing @value** quick fix. The `describe_type` MCP tool gives each value's documentation too. See [Code Documentation](https://deltaxml.github.io/vscode-xslt-xpath/xslt40-notes.html)

## Bugfixes
- In a CDATA section, `]]` not followed by `>` - e.g. the end of nested predicates in `<![CDATA[a[b[1]] < 2]]>` - was taken as the end of the section, so a `<` after it was read as the start of a tag: false problems were reported, e.g. a start tag with no matching close tag, and the rest of the file was highlighted wrongly. Only `]]>` now ends a CDATA section, also after more `]` characters, e.g. `]]]>`
- In XPath, a keyword after a wildcard lookup - e.g. `satisfies` in `every $i in $map?* satisfies $i gt 0`, or `and` in `$a?* and $b` - was taken as a node name, so valid expressions had false errors
- The problem for a file that isn't found - e.g. *Included/imported file 'b.xsl' not found* - stayed after the file was created, until the stylesheet was edited. It now goes when the file is created, and is shown again if the file is deleted - also in Schematron and XSpec files

## Release 2.3.0
*Dec 08 2026*

**This release adds Invisible XML support - editing, checking and navigating `.ixml` grammars, and a grammar builder that parses a sample input as you type - auto-completion from the document for XML files and literal result elements, checks of built-in functions' options maps, XSLT match patterns and chained queries in Find Nodes with XPath, and XSpec runs in the tested stylesheet's timeline, and fixes `invisible-xml()` when run from VS Code.**

## Features
- **Invisible XML grammars**: `.ixml` files have syntax highlighting - rule names colored by whether they make an element, an attribute or nothing (hidden) - and problems shown as you type, with clear messages where CoffeeFilter, Saxon 13's parser, often says only *Failed to parse grammar*: syntax errors, rules used but not defined or defined twice, empty strings, encoded characters that aren't characters, bad ranges and character classes, and an attribute root - with warnings for unused rules, rules that can't match and empty sets. Auto-completion of rule names, Unicode character classes and new rules; quick fixes to create an undefined rule or change to the closest name; refactorings to change a rule's mark or output name; Outline, Go to Definition, Find All References, Rename, Call Hierarchy and folding; and hover showing the shape of the XML a rule makes, and an encoded character's code point and class. AI assistants can check a grammar with the `lint_file` MCP tool. See [Invisible XML](https://deltaxml.github.io/vscode-xslt-xpath/invisible-xml.html)
- **Invisible XML grammar builder**: **Invisible XML: Open Grammar Builder** shows the grammar above an input, with the XML the input parses to beside them, parsed again as you type in either. The builder's editors are named so they can't be mistaken for files - e.g. `(ixml input) dates` - and it keeps each grammar's input for you. An input that doesn't match is marked where the parse failed, with what was expected; clicking in the input or the output highlights the matching part of the other, and the rule in the grammar; an ambiguous parse is marked at the characters the ways differ on, naming the rules that can match them - e.g. *the line end can be matched by 'newline' or by 'url'* - with links to them in the grammar. Beside the output, `(ixml reference)` is a cheat sheet of ixml's syntax, marks and common patterns - closed, it stays closed until **Show Syntax Reference**. To get started, **Invisible XML: New Grammar from Example...** opens one of eight example grammars, each with an input and showing an idea - marks, separators, precedence, insertions, Unicode classes, renaming, and the extension's own grammar for `xsl:note` documentation - or a new grammar; **Save Grammar As** saves it as an `.ixml` file when it's ready. Works with any SaxonJ edition, including Saxon-HE, using CoffeeFilter from the Saxon download's `lib` folder. See [Grammar builder](https://deltaxml.github.io/vscode-xslt-xpath/invisible-xml.html#builder)
- **Options of built-in functions**: the options map of a built-in function, e.g. `parse-json($json, map { 'liberal': true() })`, is checked against the options the function has, as Saxon 13 implements them - for `parse-json`, `json-doc`, `json-to-xml`, `xml-to-json`, `serialize`, `transform`, `load-xquery-module` and `map:merge`, and in XSLT 4.0 `map:build`, `deep-equal`, `doc`, `doc-available`, `parse-xml`, `parse-xml-fragment`, the `unparsed-text` functions, `path` and `apply-templates`. An option the function doesn't have is reported, with quick fixes for the closest names - a warning, as Saxon ignores it, or an error when the stylesheet is run with Saxon's syntax extensions (XSLT 4.0, or item types), as Saxon then raises XPTY0004. A value of the wrong type is reported, e.g. `'indent': 'yes'`, or `'initial-template': 'main'` for a QName, and a value that isn't allowed, e.g. `'duplicates': 'retain'` for `parse-json`. `transform`'s `serialization-params` is checked as `serialize`'s options. Auto-completion within the map offers the options not yet used, and the values of each, and hover over an option shows its type, purpose and default. The `xpath_function` MCP tool lists a function's options too. See [Options of built-in functions](https://deltaxml.github.io/vscode-xslt-xpath/editing-xslt.html#function-options)
- **`system-property()` names**: auto-completion and hover for the system properties in the XSLT namespace, e.g. `xsl:supports-streaming`, with the stylesheet's prefix for it - and a warning for a name in the XSLT namespace that isn't a system property, as the function returns an empty string for it
- **XML files with the `lint_file` MCP tool**: an AI assistant can check an XML file - `.xml`, or another file VS Code opens as XML, e.g. `.xsd` - for its well-formedness, and when [Red Hat's XML extension](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-xml) is installed, for its validity against the schema or DTD associated with it, whether or not the file is open. Red Hat's problems are marked as its, a problem both report is given once, and the result says what the file was checked with, e.g. that no schema is associated with it. A file outside the workspace folders that has changed since VS Code opened it is checked for well-formedness only, as VS Code doesn't reload it. See [AI assistants](https://deltaxml.github.io/vscode-xslt-xpath/ai-assistants.html)
- **XML completion from the document**: in an XML file without a schema, auto-completion offers the names the document itself uses, in place of the general element snippets. After `<`, the child elements that other elements with the parent's name have - inserted with their end tag, or self-closed if always empty, and the attributes they always have; in a start tag, the attributes that other elements with its name have, `xml:lang`, `xml:space` and `xml:base`, and on the root `xmlns:xsi`, then the `xsi:` attributes; in an attribute value, the values the attribute has elsewhere, where they repeat. Typing `<` opens the list where there are names to offer. As in XSLT, `<!` offers an XML comment - and within the root element a CDATA section - and `<?` a processing instruction; before the root element, `<?` also offers an `xml-model` processing instruction associating a Schematron schema, as **Schematron: Validate** reads it, and at the start of the file the XML declaration. With [Red Hat's XML extension](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-xml) installed, a file with a schema or DTD gets its names from Red Hat's extension instead, and the comment, CDATA section and XML declaration Red Hat's extension offers aren't offered again. See [Auto-Completion](https://deltaxml.github.io/vscode-xslt-xpath/editing.html#xml-completion)
- **Literal result element completion**: in XSLT, auto-completion offers the names the stylesheet's literal result elements use, as in an XML file, with XSLT instructions taken as if they weren't there - in `<tr><xsl:for-each …><td>`, `td` is a child of `tr`. After `<`, with the XSLT instructions: first the children that other literal result elements with the parent's name have, inserted with their end tag, or self-closed if always empty, and the attributes their start tag always has - then, after the instructions, every other name the stylesheet uses, the most used first, as an element's children are often written in another template. In a start tag, the attributes others with its name have - also those an `xsl:attribute` with a literal name adds - and in an attribute value, the values it has elsewhere, where they repeat, e.g. a `class`; not attribute value templates. Top-level data elements and `xsl:note` content are left out. Within an HTML element, in a stylesheet whose output is HTML - by `xsl:output` `method="html"` or `"xhtml"`, the XHTML namespace, or an `html` or `body` element - HTML's names are offered too, after the stylesheet's, with descriptions and MDN links: the elements HTML allows in the parent, e.g. only `li` in a `ul` and phrasing elements in a `p`, the element's and the global attributes, and the values HTML has for an attribute, e.g. `input`'s `type`. See [Literal Result Elements](https://deltaxml.github.io/vscode-xslt-xpath/editing-xslt.html#literal-result-elements)
- **XML highlighting of CDATA sections and namespace declarations**: in an XML file, a CDATA section's `<![CDATA[` and `]]>` are now colored as tag punctuation and its content as text, as in XSLT - VS Code's XML grammar colors the whole section as a string - and a namespace declaration's name, e.g. `xmlns:xsi`, has a color of its own, not that of an attribute name. Everything else keeps the XML grammar's colors. Semantic highlighting is now on by default for XML, as for XSLT, so this works with any theme; `"[xml]": { "editor.semanticHighlighting.enabled": false }` turns it off
- **AI assistants: understanding an XML file**: the `xslt-xpath` skill now has AI assistants summarize an XML file before writing XSLT for it - a transform's source, a lookup file, or its expected output - rather than reading it, which for a large file may not be possible. With the `evaluate_xpath` MCP tool, it gives a line for each element name: how many there are, the elements they're in, their attributes and whether they have text - with the namespaces the file uses - and then, where it matters, the values of an attribute or element with how often each occurs. It works with any Saxon edition, and its length depends on the number of element names, not the size of the file
- **Record types through arrays and maps**: a lookup chain into an array or map of records - e.g. `$people?1?`, `$people?*?` or `$people?(1)?` for `array(person)`, or `$byName?ada?` for `map(xs:string, person)` - now has auto-completion of the record's fields, as a lookup on a record did, also further along the chain, e.g. `$people?1?address?`, and for a record field that is an array of records, or a function's result. A field name at the end of such a chain is checked against the record type, with hover, Go to Definition and Rename
- **Schematron rule contexts with an XQuery binding**: with an XQuery query binding, e.g. `queryBinding="xquery31"` for XQS, a rule's context is an expression evaluated from the document node, not an XSLT pattern - so `context="foo"` selects only a root `foo` element, where with an XSLT binding it matches every `foo`. A context that starts with a relative step - a name, `*`, `@` or a kind test, also in a branch of a union - is now shown as information, with a quick fix that inserts `//`, which means the same with either binding. See [Schematron checks](https://deltaxml.github.io/vscode-xslt-xpath/schematron.html#checks)
- **XSpec runs in the tested file's timeline**: each XSpec run is now also shown in the **Timeline** view of the stylesheet or Schematron schema the XSpec file tests - with that XSpec file's counts and name, e.g. *XSpec run: 3 passed, 1 failed* · `tests.xspec`, and one entry for each XSpec file that tests it. **Delete**, or clearing the file's entries, removes the XSpec file's results from the run, in both timelines. Runs from before this release aren't shown there, as they don't record the tested file. See [XSpec Timeline](https://deltaxml.github.io/vscode-xslt-xpath/xspec.html#timeline)
- **Find Nodes with XSLT match patterns**: the query file's status bar item now chooses between XPath 3.1 or 4.0 expressions and **XSLT 3.0** or **XSLT 4.0 Patterns** (**XML: Choose Query Kind**). As patterns, each query finds every node it matches - as an `xsl:template`'s `match` would - so a pattern can be tried out on the XML file before it's written into a stylesheet; what a pattern can't contain, e.g. most function calls, is Saxon's error in the Problems view. See [XSLT match patterns](https://deltaxml.github.io/vscode-xslt-xpath/xpath-queries.html#patterns)
- **Find Nodes: chained queries**: an expression indented under another runs on that one's results, and its **▶ Run** says so, e.g. *▶ Run on results of //order[@status = 'late']*. An XPath expression runs with each result as its context item, its nodes put together in document order; a pattern finds what it matches within the results. Auto-completion offers the names in that context, and a `declare namespace` applies to the expressions indented under it. See [Running on the results of another expression](https://deltaxml.github.io/vscode-xslt-xpath/xpath-queries.html#chaining)

## Bugfixes
- The extension failed to start in VS Code (or VSCodium) releases before 1.145, with *Extension 'deltaxml.xslt-xpath' CANNOT use API proposal: timeline*: there, the Timeline API is still proposed. The extension now starts, without the XSLT Profiles and XSpec Runs history in the Timeline view. Until 2.3.0 is published, a build of 2.2.0 with only this fix is available as a VSIX from the [2.2.0 for VS Code before 1.145 / VSCodium](https://github.com/DeltaXML/vscode-xslt-tokenizer/releases/tag/v2.2.0-vscodium) release
- XSLT 4.0's `invisible-xml()` function failed when the stylesheet was run from VS Code with Saxon-PE or Saxon-EE 13 - Quick Run, a task, the debugger, XSpec, Schematron or Find Nodes with XPath - with *NoClassDefFoundError: org/nineml/coffeefilter/InvisibleXml*: Saxon parses with CoffeeFilter and CoffeeGrinder, the jars in the `lib` folder of the Saxon download, which weren't on the classpath. They're now added with the Saxon jar of the `XSLT.tasks.saxonJar` setting, or the task's `saxonJar`, when they're beside it. A Saxon jar without a `lib` folder, e.g. from Maven, needs them in the task's `classPathEntries`
- A lookup after one with an integer key, e.g. `$data?1?courses` for JSON - an array of maps - was reported as an unexpected `?` - and in XPath 4.0 after one with a string literal key, e.g. `$m?'a b'?c`
- Auto-completion after the condition of an `if`, e.g. `if (empty(@id)) `, offered the keyword operators - `cast as`, `instance of` and the rest - where only `then` can follow. It now offers `then` - and after an operand in the `then` branch, `else` as well as the operators, e.g. `if (empty(@id)) then 'none' `, as in XPath 4.0 after the braces of a braced `if`, e.g. `if (empty(@id)) { 'none' } `
- The MCP tools `profile_configuration` and `trace_configuration` gave commands with the Saxon jar of the `XSLT.tasks.saxonJar` setting even when the stylesheet's Quick Run task names a jar of its own - so profiling was refused when the setting's jar was Saxon-HE, though the task runs with Saxon-PE. They now use the jar the task runs with, and `run_configuration` says when a task's jar isn't the setting's. The MCP server's instructions now also give an assistant the user's Saxon jar, with its edition and version, so it uses that one when it runs Saxon itself - e.g. XQuery over many files - rather than another it finds
- In the Find Nodes with XPath query file, typing `/` after a step, e.g. `/article/section/`, offered only the cursor's location in the XML file - not the element and attribute names, or the axes, that can follow. The location is now offered first, with the rest after it
- `--` inside an XML comment, which XML doesn't allow, is now reported where it is - also `--->` at a comment's end. Before, the rest of the file was taken as part of the comment, and the only problem reported was *Start tag 'xsl:stylesheet' has no matching close tag* on the first line
- New checks for problems that Saxon otherwise reports only when it parses or runs the stylesheet:
  - a character reference to a character XML doesn't allow, e.g. `&#x1;` or `&#0;` - in text, an attribute value or XPath. A document with an XML 1.1 declaration may refer to control characters, other than `&#0;`
  - `char()` or `codepoints-to-string()` with an integer that isn't an XML character, e.g. `char(0x1F)` or `codepoints-to-string(31)`, which fail with FOCH0001 - a warning, as a processor set up for XML 1.1 allows control characters
  - with `expand-text` off, text that looks like a text value template - a variable reference or a lookup, e.g. `{$name}` or `{?value}` - which is output as written: shown as information, suggesting `expand-text="yes"`, or `xsl:expand-text="yes"` on a literal result element
- The `xslt-xpath` skill for AI assistants now tells them to check a function with `xpath_function` whenever they aren't sure of it, to try an expression on literal strings - e.g. a regular expression - with `evaluate_xpath`, and to check a declared record type with `describe_type`. It also covers how XPath regular expressions differ from those of other languages when porting code: in XPath, `\w` matches symbols such as `+` and `$` but not `_`. And it tells them not to fetch the W3C XSLT and XPath specifications, which are too large to read whole - wasting tokens for nothing - and in the 4.0 drafts ahead of Saxon 13: instead, `xpath_function`, `lint_file`, and a small stylesheet run with the user's Saxon

## Release 2.2.0
*Nov 24 2026*

**This release adds a profiler, XSpec test times and checking and debugging of Schematron files as SchXslt2 runs them, mapping from an input file to the templates that processed it, improves XSpec editing - shared scenarios, file references and helper packages - and Find Nodes with XPath, which can now check and run expressions as XPath 3.1 or 4.0, and fixes false problems reported by the linter.**

## Features
- **Profiler**: **XSLT: Profile Stylesheet** runs the stylesheet as Quick Run does, with Saxon's timing profile, and shows the time of each template, function and global variable in the **Profile** view - the slowest first, by net time, with each one's share of the time, sortable columns, and a click to go to its declaration. The view shows what the times depend on: the XML source and its size, and the parameters, with the values entered. While the view is open, each declaration shows its times above it in the editor. With the new `XSLT.tasks.profileRuns` setting, the transform runs more than once, and the first, warm-up run is left out of the times. Each profile is kept in the stylesheet's **Timeline** view, to show again and compare. Needs Saxon-PE or Saxon-EE (SaxonJ or SaxonC). See [Profiler](https://deltaxml.github.io/vscode-xslt-xpath/profiler.html)
- **Profiling a Schematron schema**: **Schematron: Profile: the XML Context File** - in the editor title's menu or the Command Palette - compiles the schema as for debugging, runs it on its XML context file with Saxon's timing profile, and shows the time of each rule and global `sch:let` in the same **Profile** view - with its pattern, calls, net and gross time, and a click to go to the rule. The rules of an abstract pattern are added up over each rule that extends it. While the view is open, each rule shows its times above it in the schema, and each profile is kept in the schema's **Timeline** view. The functions of the XSLT modules the schema uses are shown as for a stylesheet; SchXslt2's own templates and functions are left out. Time is per rule - not per assertion - as Saxon times templates, functions and globals. Needs Saxon-PE or Saxon-EE
- **XSpec test times**: with Saxon-PE or Saxon-EE, the Test Explorer shows how long each test took - its scenario's time, with XSpec's `measure-time` - and an XSpec file's **Timeline** shows how long its tests took on each run, not counting Java starting or compiling. See [Test times](https://deltaxml.github.io/vscode-xslt-xpath/xspec.html#times)
- **Clearing the Timeline view**: **XSLT: Clear Profiles and XSpec Runs from Timeline (Current File)** - in the **Timeline** view's title menu, or the Command Palette - removes the file's profiles and XSpec runs, **(All Files)** removes them for every file, after asking, and **Delete** in an entry's context menu removes that one. Only the extension's own entries are removed, never those of Git or Local History
- **XSpec shared scenarios**: the `label` of `x:like` has auto-completion of the scenario labels (shared scenarios first), Go to Definition, hover showing what the scenario brings in, Find All References and Rename - across the XSpec files imported, and those importing the file. A label no scenario has, or more than one has, or that of the scenario the `x:like` is in, is reported, as XSpec stops the run for it
- **XSpec variables** are now checked as XSpec scopes them: a scenario's `x:variable` and `x:param` are in scope after the declaration, in its scenario and the scenarios within it - and through `x:like`, in both directions, including across imported files
- **Path completion in `href`s**: `xsl:import` and `xsl:include`, and the files an XSpec file refers to - e.g. `x:import`, `stylesheet`, `schematron` and `x:context` - list the folders and the files of the right kind, relative to the base URI that `xml:base` sets
- **XSpec `x:import`**: an imported file that isn't an XSpec file, or an `href` that's a folder, is reported; Go to Definition on any XSpec `href` opens the file, and hover over an `x:import` shows its scenarios and shared scenarios
- **XSpec helper packages**: `x:helper` `package-name` and `package-version` have auto-completion, hover and Go to Definition, as `xsl:use-package` does, and a package that isn't found is reported. Find All References and Rename for a package's functions include their uses in XSpec files with the package as a helper
- **XSpec element snippets**: auto-completion of an XSpec element inserts it with the attributes it needs, in each form it's commonly written - e.g. `x:expect` with `label` and `select`, `test`, or content; `x:call` with `function` or `template`; `x:context` with content, `href` and `select`, or `mode`; and `x:like`, `x:import` and `x:helper` self-closing - with the list of values shown straight away where they have completion, e.g. `x:like`'s scenario labels or `x:import`'s files
- **XSpec test data in variables**: the `x:variable` completion - and `x:param` in `x:description` or `x:scenario` - gives a declaration with `name` and `as`, for a value in `select` or as content, e.g. XML. Auto-completion where XPath is expected, e.g. in an `x:param`'s `select`, lists the variables in scope as XSpec scopes them, with the type of each - of the enclosing scenarios, and those `x:like` brings in. In a shared scenario, it lists those that every scenario using it declares, and a variable that only some of them declare is reported, as XSpec fails to compile the others
- **XSpec scenario hover**: hover over an `x:scenario`'s name or label for a summary - what it runs, with the function or template and its parameters, or the context, as XSpec merges them with the enclosing scenarios' (and which scenario they're from), its variables, expectations and nested scenarios, whether it's shared, pending or focused, and for a shared scenario the `x:like` elements using it
- **XSpec mode references**: Find All References and Rename for a stylesheet's mode include the `x:context mode="…"` that use it in XSpec files, as they already did for `x:call`'s function or template. From an XSpec file, Find All References and Rename on `x:call`'s function or template, or `x:context`'s mode, now work too - across the stylesheets and XSpec files, each keeping its own prefix
- **XSpec template parameters**: renaming a named template's parameter also renames the `x:param` that sets it in the XSpec files calling the template - including in an inner scenario's `x:call`, which calls the template of an outer one - and Rename and Find All References work from that `x:param` too
- **XSpec duplicate labels**: a warning for sibling scenarios, or a scenario's expectations, with the same label - XSpec runs them, but the report and the Test Explorer show the same name for each
- **XSpec variable navigation**: Go to Definition, Find All References, Rename and hover for the variables an XSpec file declares - `x:variable`, and `x:param` of `x:description` or `x:scenario` - as XSpec scopes them, across the XSpec files gathered with it. In a shared scenario, a variable reference goes to the declaration of each scenario that uses it with `x:like`
- **XSpec required attributes**: an XSpec element without an attribute XSpec requires is reported, with a quick fix to add it - an error where XSpec fails without it (`x:import` `href`, the label of `x:like`, and the `name` of an `x:param` for a template or in `x:context`), and a warning where the test runs but is almost certainly wrong, e.g. an `x:variable` without a `name`, or an `x:scenario` or `x:expect` without a label
- **XSpec function calls**: an `x:call` of a function with a number of parameters the stylesheet doesn't declare it with is reported, as XSpec then fails to compile the tests (XPST0017) - counting the parameters as XSpec merges the `x:call` elements of nested scenarios
- **XSpec expectations**: an `x:expect` whose `select` uses `$x:result`, e.g. `select="$x:result eq 2"`, is reported - `select` is the expected result, so this compares the result with a boolean - with a quick fix that makes it the `test`
- **XSpec pending and focus**: code actions on an `x:scenario` mark it as pending or focus on it, and remove either - and a `focus` attribute is shown in the Problems view, as every other scenario in the file is then pending, with quick fixes to remove it, or every `focus` in the file
- XSpec: a variable that isn't declared, where an `x:import` that isn't found may declare it, is reported as a warning, not an error - the `x:import` is the error
- **Validate with Schematron**: **Schematron: Validate** - or **Validate with Schematron** in the editor's **More Actions** (**...**) menu - validates the XML file in the editor with a Schematron schema, as SchXslt2 - the Schematron processor XSpec uses - validates it, with the Saxon of the `XSLT.tasks.saxonJar` setting. Each failed assertion and successful report is in the **Problems** view, at the element or attribute it's about, with its message and diagnostics, its severity from the assertion's `severity` or `role`, and a link to the assertion in the schema - its id, in the problem's hover and the Problems view, and a **Show the assertion** quick fix. The schema is the one an `xml-model` processing instruction associates with the file, else the one last used for it, or one chosen - and once validated, the file is validated again when it, or the schema, is saved - or changed outside VS Code, e.g. by a script, when the results are cleared if it can't be: the schema, or the file, is gone. **Validate with Schematron (Choose Phase)...** validates with one of the schema's phases, or `#ALL`, instead of its default phase - kept for the file and schema. In the schema, above each rule: the nodes it fired for, with its failures, those it was suppressed for - as an earlier rule of its pattern matched them first - or that it never fired, and above each pattern, how many of its rules fired. See [Validating an XML file](https://deltaxml.github.io/vscode-xslt-xpath/schematron.html#validating)
- **Schematron validation result in the status bar**: while a validated XML file - or the schema, for its XML context file - is in the editor, the status bar shows the last validation's result: a tick and the schema's name when the file is valid, or the number of problems with an error, warning or info icon, and the time it was validated in the hover. A click validates again - or, with problems, shows them in the Problems view. After an edit of the file, the schema or a file it includes, an empty circle shows the result may be out of date, until it's validated again
- **Schematron checking**: Schematron files are now checked as you edit them, as SchXslt2 - the Schematron processor XSpec uses - runs them, with the problems in the **Problems** view. See [Schematron](https://deltaxml.github.io/vscode-xslt-xpath/schematron.html)
  - XPath in `context`, `test`, `select`, `value` and the other expression attributes is checked, with the variables of `sch:let` and `sch:param` in scope as SchXslt2 declares them - the schema's and a phase's are global
  - Namespace prefixes: those declared with `sch:ns`, the only ones SchXslt2 declares - a prefix declared only with `xmlns`, or not at all, is reported once, e.g. `xs` in `xs:integer(@n)`, with a quick fix that adds the `sch:ns`
  - XSLT in the schema: an `xsl:function` or `xsl:key` is checked as in a stylesheet, and the functions and variables of the modules `xsl:include` and `xsl:import` bring in are known. XSLT that SchXslt2 ignores is reported - a top-level `xsl:param`, `xsl:variable` or `xsl:template`, or `xsl:variable` in a rule - as is XSLT it copies into the report without running it, e.g. `xsl:value-of` in an assertion's message, or `xsl:for-each` within other elements in a diagnostic - with quick fixes to `sch:let`, `sch:param` and `sch:value-of`. An `xsl:variable` with content becomes an `sch:let` with that content only when it has an `as` type: without one, its value is a document node, which `sch:let` doesn't give. A top-level declaration SchXslt2 ignores has a quick fix that moves it - or each of them - into an XSLT module beside the schema, e.g. `rules-declarations.xsl`, which the schema includes, as SchXslt2 copies `xsl:include`: it then works as it did, e.g. a variable with a lookup table for `key()`. A mode with no template rule isn't reported for XSLT in a message, as it isn't run
  - A `subject` that's a sequence, e.g. `subject="., ../b"`, on an assertion, report or rule is reported as an error: SchXslt2 reports the location with `path()` of it, a call with more than one argument, so Saxon fails to compile the schema (XPST0017)
  - A schema that seems to be written for the old ISO Schematron skeleton with its `allow-foreign` parameter on - with more than one of a top-level XSLT declaration SchXslt2 ignores, XSLT within other elements in a message, and a mode the skeleton generates, e.g. `schematron-get-full-path` - has a note saying so, as the reason for its other problems
  - `xsl:note` in a declaration SchXslt2 copies, e.g. `xsl:function`: XSpec's `auto` setting for syntax extensions now turns them on for a Schematron's tests when it has one - or `queryBinding="xslt4"`, or includes a module that needs them - as Saxon reports XTSE0010 for the note without them. A note is reported, with a quick fix adding `use-when="false()"`, when the Saxon of the `XSLT.tasks.saxonJar` setting is Saxon-HE or before 13, or the setting turns them off
  - An included module that declares the unnamed mode with `use-accumulators` is reported, as Saxon reports XTSE0545 with SchXslt2's own, and one that declares accumulators, which SchXslt2's modes don't use
  - Abstract patterns and rules: an abstract pattern's parameters aren't reported as variables, and an abstract rule and the rules that extend it share their `sch:let`. References are checked as SchXslt2 resolves them, with the files `sch:include` brings in - an error where it stops, e.g. `is-a` that isn't the id of an abstract pattern, a parameter it declares that isn't supplied, or `extends` for a rule that isn't abstract, and a warning where it ignores one, e.g. `active` for a pattern that isn't declared, or `diagnostics` that aren't - with Go to Definition from each reference
  - Required attributes: an element without one ISO Schematron requires is reported, with a quick fix that adds it - an error where SchXslt2 fails without it, e.g. a rule's `context` or an assertion's `test`, else a warning, e.g. a phase with no `id`. Auto-completion inserts each Schematron element with the attributes it requires, in each form it's commonly written, e.g. `sch:rule (abstract)` with `abstract="true"` and `id`
  - Auto-completion in XPath offers the variables in scope - the schema's, the pattern's and the rule's - and element and attribute names from the data the schema validates: the XML file last validated with it, else one whose `xml-model` names it - not the schema's own. A rule that never fires is reported: one with the same context as an earlier rule of its pattern, or for elements after a rule with `context="*"`
  - XSpec tests of a Schematron: an expectation's `id` - `x:expect-assert`, `x:expect-report`, `x:expect-rule` and the `not` forms - has auto-completion from the schema's assertions, reports or rules, Go to Definition and hover, and one the schema doesn't have is reported, as the expectation always fails, or always passes. `role`, and `x:expect-rule`'s `context`, have auto-completion too. From the schema, Find All References and Rename on an id include the XSpec tests
  - Navigation: auto-completion of ids in references - e.g. the abstract patterns for `is-a`, the abstract rules for `extends`, an assertion's `diagnostics`, and the parameters of a pattern with `is-a` - and Find All References and Rename for ids, across the files the schema includes, and for `sch:let` and `sch:param` variables, scoped as SchXslt2 scopes them. The Outline shows each element by what identifies it, e.g. a rule by its context and an assertion by its id or test
  - Hover help for reviewing a schema: on a pattern's `is-a`, the abstract pattern's parameters and its rules and tests with this pattern's values in place; on `extends`, the abstract rule's content; on a rule, its context and the earlier rules of its pattern, which a node matches first; on an assertion, when it's reported, its severity, message and diagnostics; and on a variable, its `sch:let` or `sch:param` - as well as function signatures, as in a stylesheet
  - The `href` of `sch:include` and `sch:extends` is a link to the file, as `xsl:include`'s and `xsl:import`'s are, and a file that isn't found is reported, as SchXslt2 stops
  - Elements in other namespaces, e.g. Schematron QuickFix's `sqf:fix`, aren't checked against Schematron's schema, and a file that `sch:include` includes may start with any Schematron element, e.g. `sch:pattern`
  - An XSLT attribute of a Schematron element, e.g. `xsl:use-when` on a pattern, is reported as ignored by SchXslt2, with a quick fix that removes it - `xsl:expand-text` too, unless the `XSLT.schematron.allowExpandText` setting allows it, with a quick fix that opens the setting
- **Schematron auto-completion** follows ISO Schematron 2025, as SchXslt2 implements it: e.g. `sch:group`, `sch:param`, `severity`, `properties`, `visit-each`, and a phase's `from` and `when` - with the XSLT declarations SchXslt2 copies into its validation stylesheet, e.g. `xsl:function` and `xsl:key`. It now also works in files with no prefix for Schematron - the namespace as the default, as most are written - or with a prefix other than `sch`. `visit-each`, `documents`, and a phase's `from` and `when` are highlighted as XPath, and `role`, `flag` and `severity` as attribute value templates, as SchXslt2 copies them into its report. A new Schematron file is offered a schema with a pattern
- **Schematron text value templates**: with the `XSLT.schematron.allowExpandText` setting, a message can use text value templates instead of `sch:value-of`, as in XSLT - e.g. `Order {@id} has an invalid date: {@date}` with `xsl:expand-text="yes"` on the schema, or on a pattern, rule or assertion, inherited as in XSLT. It's a non-standard extension, so the setting is off by default; for a Schematron file, the status bar shows `tvt:on` or `tvt:off`, and opens the setting. Text value templates are highlighted and checked as XPath, with auto-completion and Go to Definition, Find All References, Rename and hover for their variables. **Schematron: Validate** and XSpec tests of a schema rewrite them as `sch:value-of` before SchXslt2 compiles it - each file `sch:include` brings in with its own `xsl:expand-text`, so a library's braces stay text, and an abstract pattern's parameters are replaced in them too. **Schematron: Export Standard Copy...** writes a copy of a schema as standard ISO Schematron, for other processors, and the stylesheet it uses, `expand-text.xsl`, can be run on its own. See [Text value templates in messages](https://deltaxml.github.io/vscode-xslt-xpath/schematron.html#text-value-templates)
- **Schematron 1.5**: a schema in Schematron 1.5's namespace has a quick fix, **Convert to ISO Schematron**, that changes the namespace, a pattern's `name` to its `title` - which SchXslt2 reports - and `sch:key` to `xsl:key` - and in ISO Schematron's namespace, a pattern with Schematron 1.5's `name`, e.g. after the namespace is changed by hand, has quick fixes that replace it with a title, for the pattern or each one
- **Schematron XML context file**: a schema has an XML context file, as a stylesheet does - the XML file it's developed for - shown in the status bar for a Schematron file, and chosen with a click or **Schematron: Choose XML Context File...**, with the files whose `xml-model` names the schema first. Until one is chosen, it's the file last validated with the schema, else an open file whose `xml-model` names it - validating another file from its own editor doesn't change a chosen one. It gives the element and attribute names for XPath auto-completion, and with a Schematron file in the editor, **Quick Run** - the editor title's ▶ button - validates it with the schema. A file `sch:include` brings in has its schema's context file. A file more than one schema includes belongs to the one in the nearest folder, unless another is chosen with **Schematron: Choose Including Schema...** - or the Schematron Includes view's title button - for that schema's tree or the file alone, as for a module's top-level stylesheet; it gives the file's context file, and what's in scope for checking and navigation
- **XSpec tests from a schema's XML context file**: in a Schematron file, code actions create XSpec scenarios - for a rule, an assertion or report (where it fails and where it passes), or each rule of the schema - with a node of the XML context file as `x:context`, with its ancestors, and expectations from the schema's results for that data, so the tests pass when they're made and describe what the schema does. With more of the document when the node alone doesn't give the result, e.g. for an id that must be unique; an assertion with no id is expected by its message; a rule no node fires for gets a pending scenario. See [Creating tests from the XML context file](https://deltaxml.github.io/vscode-xslt-xpath/xspec.html#schematron-generated)
- **Schematron debugging**: with a Schematron file in the editor, the debug button in the editor's title bar - or **Schematron: Debug: the XML Context File** - validates the schema's XML context file in the XSLT debugger, in the schema's phase, shown in the status bar. SchXslt2 compiles the schema to a stylesheet, but breakpoints, pauses and stepping are at the schema's own lines. See [Debugging a schema](https://deltaxml.github.io/vscode-xslt-xpath/schematron.html#debugging)
  - Breakpoints on a rule, a let, an assert or report, or a `value-of` in a message, in the schema or a file it includes - on a rule, it pauses each time the rule fires, with the node it fired for as the context item. Conditions and logpoints work as in a stylesheet. A breakpoint with nothing to pause at is moved when it's added - before a session starts - keeping its condition, to the step it's in: e.g. from a line of an assertion's message to the assertion, or from a pattern's `param`, which SchXslt2 replaces with its value, to the pattern - or removed if there's none, e.g. on the schema's title or a global `let`, whose value is in Globals. A breakpoint in a pattern that isn't active in the phase isn't verified, and says why
  - **Failed Assertions** and **Successful Reports** in the Breakpoints view pause at each one, on the node it's for, with its message shown at the assertion - with a condition to pause only for some roles or severities, e.g. `error fatal`
  - Stepping goes from one of the schema's steps to the next - a rule, its lets, then its assertions and reports - not through SchXslt2's code. The Variables view shows the schema's variables only, and Watch, the Debug Console and hover evaluate XPath with the rule's node as the context item
  - Abstract patterns: the call stack names the pattern using the abstract pattern, e.g. `rule order - order-dates (is-a required)`, with its parameter values in a **Parameters** scope. In Watch, the Debug Console and a hover, a parameter, e.g. `$required`, is replaced by its value, as SchXslt2 replaces it. A breakpoint in an abstract pattern pauses in each pattern that uses it
  - Empty steps: while paused in a rule, the first step of a path in its lets, tests and messages after which the path is empty is faded, with why in its hover - including a path that starts with an abstract pattern's parameter, checked with the parameter's value
  - When the session ends, its result is shown as a validation's: in the Problems view and above the schema's rules
- Schematron: hovering over a parameter in an abstract pattern - also in a file `sch:include` brings in - shows the value each pattern with `is-a` for it gives, from the schemas that include it
- **From the input to the templates**: after a debug session - or **Run Without Debugging** - with SaxonJ, hovering over an element's start tag in an input file shows the template rules that processed it, its attributes and its text, with a link to each, and Go to Definition (F12) goes to them. Above each template rule, a CodeLens shows how many nodes it processed - click it to list them. After debugging a schema, the hover shows the Schematron rules that fired for the element, and the bar in the gutter is blue, not green - a rule checked the element, which isn't that it's valid - and in XSpec tests of a stylesheet run with **Debug Test** or **Run with Coverage**, it works for an `x:context` with an `href`. Elements are found by their position in the document, not their line, so the hover still works after the input is formatted or edited. Only nodes of parsed documents are mapped, not those of temporary trees. See [From the input to the templates](https://deltaxml.github.io/vscode-xslt-xpath/debugger.html#input-nodes)
- **From the output to the input**: in the debugger's output view, the inlay hint at the cursor names the input node that part of the output was written for - the context item of the instruction that wrote it - as well as the instruction, e.g. `→ report.xsl:4 · input: order, orders.xml:12`, and **Go to XSLT Input** in the editor's context menu opens the input file at that node
- New setting `XSLT.debug.mapInputNodes` (on by default): turn it off to save time and memory when debugging with very large inputs or outputs - it turns off both mappings
- **Schematron Includes**: for a Schematron file, the Imports view in the Explorer - **XSLT Imports** for a stylesheet - shows the schema that includes it, found from the workspace's `.sch` files, with the files it brings in: with `sch:include`, `sch:extends` `href`, and `xsl:include` and `xsl:import` - each XSLT module with its own imports and includes - expanded down to the file in the editor. A file that `sch:include` brings in, e.g. one whose outermost element is a pattern, is now checked with what's in scope where it's included - the schema's `sch:ns` prefixes, the variables of the schema, its phases and the elements containing the `sch:include`, and the XSLT functions the schema declares or includes - and for the XSLT SchXslt2 ignores, and Schematron 1.5's namespace, as a schema is. A schema's variable used only in a file it includes is no longer reported as unused. Go to Definition, Find All References, Rename and hover for a variable work across these files: from a file the schema includes to the schema's declaration, and from the declaration to its references in the files it includes. For a call of an XSLT function - in the schema, or a module it includes - Go to Definition goes to its declaration, and Find All References and Rename find its calls in the stylesheets and the Schematron files that use it, from either side
- **XSpec node names**: auto-completion of element and attribute names in an XSpec file's XPath, e.g. in an `x:expect`'s `test`, offers those of the test data - in `x:context`, `x:expect`, `x:param` and `x:variable`, and the documents their `href` attributes refer to - and no longer XSpec's own elements and attributes, e.g. `x:scenario` or `@label`
- XSpec files with `xslt-version="4.0"` on `x:description` are checked as XPath 4.0, as XSpec runs them
- The functions and variables of XSpec's runtime utilities, which every XSpec test runner includes, e.g. `x:UQName()` and `$x:apos`, are now known in XSpec files
- **Find Nodes with XPath - XPath version**: the status bar shows the query file's XPath version, 4.0 or 3.1 (as in XSLT 3.0), and clicking it switches between them. Expressions are checked, auto-completed and run as that version - so you can check that an expression works with Saxon-HE, or in an XSLT 3.0 stylesheet. See [Find Nodes with XPath](https://deltaxml.github.io/vscode-xslt-xpath/xpath-queries.html#version)
- **Find Nodes with XPath - results**: the whole result is shown in the **XPath Query** output panel, formatted as `xdm:debug()` does, with each item, map entry and array member on a line of its own - for any type of value, not only nodes. The panel is cleared for each run, and queries run faster after the first, as Saxon is kept running between them
- **Imports with a `_href` shadow attribute**: when each expression in an `xsl:import` or `xsl:include` `_href` is a static parameter or variable with a string literal value, e.g. `_href="{$dir}/common.xsl"` with `<xsl:param name="dir" static="yes" select="'lib'"/>`, the module is used as for `href` - by the linter, auto-completion, navigation and the **XSLT Imports** view. For any other `_href`, which can't be resolved, templates, functions and other declarations not found are reported as warnings, as they may be in that module. See [Imports with a _href shadow attribute](https://deltaxml.github.io/vscode-xslt-xpath/editing-xslt.html#shadow-href)
- New check: a map constructor entry that's only a string or number with no `:`, e.g. `map {'a', 'one'}` with a `,` typed for `:`, as Saxon reports error XPTY0004 - not in match patterns, where it's an XSLT 4.0 type pattern
- **Node names in a relative path**: auto-completion of element and attribute names in a relative path, e.g. `item/` or `../`, now offers the names below the node its context sets, from the XML context file - not every name in the file. The context is that of the `match` of the `xsl:template`, then the `select` of each `xsl:for-each` and `xsl:iterate` within it - an absolute `select` starts again - when each is a simple path, e.g. `order/item`, or a variable with one. Where that isn't known - e.g. `match="a|b"`, a function call, or within `xsl:for-each-group`, `xsl:analyze-string` or the `xsl:sort` of an `xsl:apply-templates` - or it finds no names, the names are those of the whole file, as before
- **MCP server in a workspace with several folders**: **Set Up MCP Server for Claude Code** for a folder makes the server's relative paths - and the paths it shows - start from that folder, the one Claude Code is started in, not the workspace's first. The server still sees all the folders, and the assistant is told their paths when it connects - `run_configuration` lists them too. In a workspace with one folder, nothing changes. To use Claude Code in another folder, or one added to the workspace later, run the command again and choose it
- **Debugger values written as in XPath**: the Variables view, Watch, hovers, inline values and logpoints now write values as `xdm:debug()` does: a string as an XPath literal in single quotes (`'Ada'`, with a `'` in it doubled), a boolean as `true()` or `false()`, an attribute as `@id="A-100"`, and a map or array that fits on a line in full - e.g. `{'a': 1, 'b': [1, 2]}` - else with its size, as before (`map{12 entries}`). A string value can be copied into an XPath expression as it is.
- **MCP tools `list_declarations` and `evaluate_xpath`**: `list_declarations` gives an assistant every function, named template, variable, mode, key and other component a module can use - its own and those of the modules and packages it imports, includes or uses - with parameters, types, location and the first line of each one's documentation, so it can reuse what exists before writing a stylesheet. `evaluate_xpath` evaluates an XPath expression on an XML file with your Saxon jar, as **Find Nodes with XPath** does (in a process of its own), and gives the number of items and the first 100 as the debugger shows values - to check a stylesheet's input, a match pattern or a `select` expression. It is safe for an assistant to call: no extension functions (Java, EXPath), no `collection()`, no network, and files only in the workspace folders; and it is evaluated as in a stylesheet - the document's default namespace isn't bound unless the assistant gives the stylesheet's `xpath-default-namespace`, and `map`, `array` and `math` are predeclared. `evaluate_xpath` lists each node found with the line and column where it starts in the XML file (from the extension's own outline, not Saxon's end-of-start-tag position), answers several requests sent at once one after another, and stops an expression that takes more than 30 seconds
- **MCP tool `test_configuration`, its summary**: a failed expectation's expected and actual values are written out as XML - an element with only attributes was shown as nothing - and an expectation with a `test` shows its condition.
- **MCP tools `test_configuration` and `validation_configuration`**: like `run_configuration`, they run nothing: they give an assistant the commands that run XSpec tests, or a Schematron validation, as the Test Explorer and **Schematron: Validate** do - with your Saxon jar and the options the extension works out - writing to a folder in the temporary files, not the project, and a command that summarises the result as text, as these runs exit with 0 even when tests or assertions fail. The commands for an XSpec file are its compile, run and, for a Schematron's tests, preparation steps; for a validation, one run of Saxon with the schema compiled by SchXslt2, in the phase chosen
- **MCP tool `run_configuration`, for tasks**: with `tasks`, it also gives the XSLT tasks in `.vscode/tasks.json` - the stylesheet's, or all - with their problems (a file that isn't there, a property a task doesn't have, an undefined `${input:...}`, a parameter without a name or value, a label used twice), and the properties each kind of task has, with what each does, from the extension's own task definitions - so an assistant asked to change how a stylesheet runs doesn't guess the names.
- **MCP tool `output_origin`**: for a line of a stylesheet's output, or text in it, an assistant gets the instruction that wrote each part, the template or function it's in, with its match and mode, and the input node it was written for, as an XPath - from your last **Run and Debug** or **Run Without Debugging** with SaxonJ, as the debugger's output view maps it. It lets an assistant find the code behind wrong output, even when the output is computed. When there's no run yet - or the stylesheet has changed since - the tool asks whether the extension should run it: a notification with **Run Without Debugging**, **Always Run for This Workspace** (no more asking there) or **Not Now**, and the tool waits for the run - its result goes to the temporary files, so you aren't also asked where to write it. `input_rules` does the same. The new user setting `XSLT.mcp.runForAssistant` (`ask`, `always`, `never`) and the command **XSLT: Ask Before Running a Stylesheet for an AI Assistant** control it. The `xslt-xpath` skill has a section on using it.
- **MCP tool `input_rules`**: for an element of an input file, an assistant gets what processed it, its attributes and its text in your last run - template rules with their match, mode and priority, `xsl:for-each`, `xsl:for-each-group` and `xsl:iterate`, and built-in rules where no template matched, with what each built-in rule did - as the input file's hover shows it. For a whole file, it lists how many elements each rule processed, and the elements left to built-in rules: the usual cause of stray text in the output.
- **MCP tool `trace_configuration`**: gives an assistant the command that runs a stylesheet as Quick Run does with logpoints, and no VS Code - the debugger's adapter, from the command line. At each logpoint, it prints the local variables, or a message with `{XPath}` parts, each time it's reached, then how many times each was reached - so an assistant can see values inside templates and functions, and whether a template runs at all, without adding `xsl:message` to the stylesheet. Conditions and a limit on the messages shown for each logpoint are options, and `--rules` adds, for each input file, the rules that processed its elements and the elements only built-in rules did - the summary `input_rules` gives from your run - for when there's no run of yours. In both, an element that only built-in rules processed is listed with its descendants they processed too, and what the rule did (e.g. its text copied to the output) - and the elements nothing selected, where the stylesheet stopped applying templates.
- **MCP tools `debug_status` and `debug_evaluate`**: read-only access for an assistant to your XSLT debug session - where it's paused, the call stack, a frame's variables and context item, and XPath evaluated in a frame, as the Debug Console does. `debug_status` can wait for a pause, while you run to a breakpoint the assistant asked for. The assistant can't step, continue or change breakpoints, and its expressions have Saxon-HE's functions only - the standard functions and the stylesheet's own - whatever edition the session runs on, by default: the new user setting `XSLT.mcp.debugEvaluateExtensions` is `restricted`; `unrestricted` allows Saxon-PE/EE's extension functions, as in your Debug Console, and `never` turns evaluation off.
- **MCP tool `profile_configuration`**: for a slow stylesheet, it gives an assistant the command that runs it as Quick Run does with Saxon's timing profile (Saxon-PE or EE) - on the XML source the assistant gives, or the stylesheet's own - several times, so the first run, the Java VM's warm-up, can be left out, and a command that summarises the profile as text: the templates, functions and global variables ranked by net time, each with its share, calls, gross time and where it is declared. Like the other configuration tools, it runs nothing and writes to the temporary files. The `xslt-xpath` skill has a section on profiling.
- **Skills for AI assistants**: the extension has four skills that tell an assistant how to use the MCP tools together - `xslt-debugging` (find the code behind wrong or missing output with `output_origin` and `input_rules`, see values with logpoints or in your paused debug session, and profile a slow stylesheet), `xslt-xpath` (find the XSLT version and never raise it, reuse what `list_declarations` shows, check XPath with `evaluate_xpath`, lint after each change, run with the command from `run_configuration`, and the habits that avoid common errors), `xspec-testing` (write scenarios, run them with `test_configuration`, read the summary and not the exit code, and decide whether the stylesheet or the expectation is wrong) and `schematron` (write rules as SchXslt2 runs them, lint, validate with `validation_configuration` and find each problem's line with `evaluate_xpath`). For GitHub Copilot in VS Code 1.147 or later - in earlier versions it has the tools without the skills - the MCP server serves them itself (skills over MCP, a Beta extension of the protocol): VS Code may ask to allow them the first time, and lists them on the Skills tab of the Customizations editor (**Chat: Configure Custom Agents...**), under the server, once it has started the server - when you use Copilot chat, or press **Start**. For Claude Code, **Set Up MCP Server for Claude Code** also installs them in `~/.claude/skills` (or `CLAUDE_CONFIG_DIR`); each is updated with the extension while it is as installed, an edited copy is left alone, and a skill a later version adds is installed when the command is run again
- **XSpec: a stylesheet that uses a package**: XSpec imports the stylesheet it tests into its test runner, and an `xsl:use-package` can't be in an imported stylesheet - at its top level, or in a module it imports or includes (XTSE3008). The `stylesheet` attribute of `x:description`, or of an `x:helper`, is now reported when it is so, with the module that has the `xsl:use-package` and the package: keep the `xsl:use-package` in a top-level stylesheet, test the modules with the logic, and give the test runner the package with `x:helper package-name`. Not reported with `run-as="external"` or for a package under test, which has its own check
- **Analyse as Package... reports the XSpec tests the conversion affects**: the tests of the library, which becomes a package (they need `run-as="external"` or an `x:helper`), of a top-level stylesheet that gets an `xsl:use-package` (they stop with XTSE3008: test its modules instead), and of a module that imported the library (they need an `x:helper package-name` for the package, which **Convert to Package...** adds, after the file's `x:import` and `x:helper` elements - the report lists the files it changes) - in a new **XSpec tests** section of the report. The other two are for you to change after converting
- **Schematron schemas in `lint_file` and `lint_files`**: the MCP tools check a Schematron schema (`.sch`) with the extension's Schematron checks, as they do an XSLT module or XSpec file - `lint_files` includes `.sch` files in its default pattern
- **Problems show their source**: the problems the extension reports for XSLT, XPath, XSpec, Schematron and DCP files now have **dx.xslt-xpath** as their source in the Problems view, so it's clear which extension a problem comes from - e.g. when reporting a false one, or in an editor built on VS Code. Problems from Saxon, Schematron validation and the workspace check keep their own sources
- **MCP server on version 2 of the MCP SDK**: needed to serve skills. It serves clients on the new 2026-07-28 protocol and on the 2025 protocols - such as Claude Code's - as before. Turning the server off now also closes the connections a client has open, such as a notification stream on the new protocol
- **MCP server starts with the workspace**: with `XSLT.mcp.enabled` on, the extension now also activates - and the server starts - for a workspace that contains XSLT, XSpec or Schematron files, without one being opened first, so Claude Code can connect straight after a reload. The MCP server is no longer called experimental
- **MCP tool `run_configuration`**: how you run stylesheets, for an assistant that runs Saxon itself - so it gets the same result as you: the Saxon jar, with its edition, version and licence, the XML catalog, the XSpec installation and the XSLT packages, and for a stylesheet its Quick Run - the XML context file, the parameters, and the exact `java` command line, with the options the extension adds, e.g. `--allowSyntaxExtensions`, `-catalog` and `-lib`. It's made from the stylesheet's Quick Run task, the one in `tasks.json` or the one Quick Run would create, as Quick Run makes its command. See [MCP server](https://deltaxml.github.io/vscode-xslt-xpath/ai-assistants.html#mcp)
- **`run_configuration` for a new stylesheet or package**: a stylesheet with no Quick Run task yet no longer passes off the last XML file picked in the editor as its source - the output says it was only the last one picked, or that no XML file is known. For an `xsl:package` it notes that Saxon runs one only through what it makes public, and lists the public named templates and modes it could be started from
- **MCP server - a server for each window**: each VS Code window now has an MCP server of its own, for its workspace - so with a window for each project, an assistant started in a project's folder uses that project's window, not the first window opened. A window's port is the same each time its workspace is opened: one of the 999 after `XSLT.mcp.port`, chosen for the workspace, or the next free one. GitHub Copilot uses each window's server by itself. For Claude Code, **XSLT: Set Up MCP Server for Claude Code** now offers **This project** first: run it in each project's window. A project already set up for Claude Code is set up again with its window's address when the window opens. One set up for all projects still has the old address, `XSLT.mcp.port`, which only a window with no folder open now uses: run the command again - for each project, or for all projects, which then use that window's server. See [A server for each window](https://deltaxml.github.io/vscode-xslt-xpath/ai-assistants.html#mcp-windows)
- **XSLT as the default namespace**: a stylesheet module written with XSLT as its default namespace, e.g. `<stylesheet xmlns="http://www.w3.org/1999/XSL/Transform">` with `<template>` and `<function>`, is now checked, highlighted, formatted and navigated as one with the `xsl` prefix is - and its functions, templates and variables are known in the stylesheets and Schematron schemas that include or import it. Its elements with no prefix are its XSLT instructions, and literal result elements are those with a prefix. A literal result element that undeclares the default namespace, e.g. `<x xmlns="">`, is still taken as an XSLT instruction
- **Private package components**: using a function, template, variable or attribute set that's private in a package the stylesheet uses - e.g. one whose visibility was just narrowed - is now reported as private in the package, not as *not found*, with a quick fix that makes it public in the package's module - in the module with the `xsl:use-package`, the modules it imports or includes, and XSpec files with a helper package. See [Using a private component](https://deltaxml.github.io/vscode-xslt-xpath/xslt-packages.html#check-users)
- **Checking files that aren't open**: **XSLT: Check Problems in Workspace**, and **XSLT: Check Problems in Folder** in the Explorer's context menu, check the XSLT and XSpec files that aren't open and show their errors in the Problems view - e.g. the uses a rename or a narrowed visibility breaks. **XSLT: Check Modules Using Package**, or the **used by … modules - check for problems** CodeLens on an `xsl:package`, checks only the modules that use the package and those they import or include. Their problems are removed when a file is opened or changed, and **XSLT: Clear Workspace Check Problems** - or **Clear** in the notification - removes them all. New setting `XSLT.workspaceCheck.includeWarnings` shows warnings too. See [Checking files that aren't open](https://deltaxml.github.io/vscode-xslt-xpath/editing-xslt.html#check-files)
- New check: an `xsl:import` or `xsl:include` of an `xsl:package` module, as Saxon reports error XTSE0165 - a package is used with `xsl:use-package`

- **A mode that nothing applies**: a hint on a template rule's mode that no `xsl:apply-templates` in the stylesheet's modules applies, and no `default-mode` names - often a mode added to a template rule but not to the `xsl:apply-templates` meant to reach it, so the built-in rules run instead. Not for a mode with a `match="/"` template rule (the initial mode, as a rule), nor a package's public or final mode (its `xsl:mode` visibility, or the package's `xsl:expose`) - a private one is checked, as only the package can apply it. AI assistants see it with `lint_file`.

## Bugfixes
- Problems are reported only for a file to fix - a file, a new untitled document, or a document of a writable file system, e.g. a remote one - not for a read-only copy of a file, whatever shows it: an AI agent's diff (Claude Code's, GitHub Copilot's chat edits, or another's), as for a source control diff. They stayed in the Problems view after the change was made, and opened the old version when clicked. A copy's problems also go as soon as its tab is closed.
- A package created, or changed or deleted, while a stylesheet that uses it is open - e.g. a new `xsl:package` file for an `xsl:use-package` just added - no longer leaves that stylesheet's problems out of date, e.g. *function not found* for a function the package declares: the open stylesheets are checked again. They stayed until the stylesheet was next edited
- MCP tools `lint_file`, `lint_files` and the other tools that take a file check it as it is on disk. A file changed outside VS Code - e.g. by an AI assistant that edits files directly - and not open in an editor could still be checked as VS Code last had it, giving problems the change had fixed, until VS Code reloaded it - for a file outside the workspace, not at all. A file with unsaved edits in an editor is still checked as it is there
- XPath 4.0: `array:get($array, $position)` with two arguments was reported as a function that isn't found in an XSLT 4.0 stylesheet - Saxon's function documentation lists only the 3-argument form, with `$default`, for XPath 4.0. Both forms are accepted, and `$default` shows as optional in hover help and signature help
- **Convert to Package...** and **Analyse as Package...** check the modules they read - the library's, and those of every stylesheet that uses it, in all workspace folders - for errors first, with the linter's, and show them as items to rework first: the conversion starts from modules without errors, so that a problem after it is one it made. Warnings don't block it. A progress notification shows the check, which can be cancelled
- **Convert to Package...** and **Analyse as Package...** say when the module is a part of a larger library: if a module that isn't a top-level stylesheet imports or includes it, and other modules too, the analysis has a decision - converting only this module leaves the others as imports - naming the module to convert to convert them all. The package name proposed for such a module has its file name added, e.g. `http://example.com/ns/lib/xdm-parser`, as it has the namespace of the rest of the library - and so does one whose name another package in the workspace has already. The name is taken from the library's own function namespaces - not one the language or a processor defines, e.g. `xs`, `map`, `array`, `math`, Saxon's or EXSLT's - and where it declares none, a placeholder to replace is proposed: `http://example.com/packages/` and the module's name
- **Convert to Package...**: a module that several of the stylesheets share, and that declares what the library uses - e.g. a module of helper functions - is now included in the package, with the modules it imports, and removed from the stylesheets' imports. Before, its declarations were moved out of the module into the `xsl:override` of every stylesheet, which each then had a copy of - and the module was left without them. A module that imports the library is reported as a decision, to convert it instead, and one that stylesheets which don't use the library import too as needing rework first. What it adds to the library - abstract declarations, and the `xsl:include` of a shared module - is indented as the library's content is: before, by the indentation of the root element's last attribute, when its start tag is over several lines, which was far too deep
- After **Convert to Package...**, the modules of the converted library could show errors for functions of the other modules of the package, until the window was reloaded. A module was still checked with a stylesheet that had imported it - one that now uses the package instead, and is no longer checked with it - so it didn't have its sibling modules' declarations. The stylesheet remembered as a module's parent is now checked against what it imports now
- **Analyse as Package...**: the report now says that only the stylesheets in the workspace are converted - any other stylesheet that imports or includes the library, e.g. in another repository, must use the package with `xsl:use-package` - and that the components made public because a stylesheet uses them can be narrowed afterwards, with the uses that then fail reported
- The older version of a stylesheet shown in a source control diff is no longer checked for problems, and the problems of any such read-only copy are removed when it's closed. Before, they stayed in the Problems view, linking to a document that was no longer shown. The problems of the files of a folder removed from the workspace are removed too, unless the file is still open in an editor - then they're removed when it's closed. The same for the problems of **Schematron: Validate** on an XML file - and its status and the counts above the schema's rules - when the file is in no workspace folder
- A file with the extension `.xsl` whose root element isn't an XSLT module, e.g. the `test:suite` of XSLT unit tests with `xsl:` elements within it, is reported with one warning on its root element - not an error for each `xsl:` element and XPath expression in it. A root with an attribute in the XSLT namespace, e.g. `xsl:version` of a simplified stylesheet, is still checked as XSLT
- `processing-instruction(name)` in an `as` attribute, e.g. `as="processing-instruction(pi)"`, is no longer reported as an invalid type
- XSpec: a variable referred to with another prefix for its namespace, or as an EQName, is no longer reported as unresolved
- XSpec: elements in test data whose prefix is bound to another namespace, e.g. SpreadsheetML's `x:`, or named `x:...` in a file with another prefix for XSpec, are no longer reported as XSpec elements that aren't allowed
- The linter no longer reports these, found with the W3C XSLT test suites:
  - with `use-when`: two declarations with the same name, when either has `use-when` or `_use-when`, as only one may be compiled; and anything within an element whose `use-when` is always false, e.g. `false()` or `element-available()` of an element that isn't an XSLT instruction
  - names written with different prefixes for the same namespace, or with a namespace declared on an inner element - they're now matched by namespace, as Saxon does, for called templates, attribute sets, character maps, accumulators, modes, keys in `key()`, `xsl:with-param` names and variable references
  - `$err:code` and the other error variables in the `select` attribute of `xsl:catch`
  - an `xsl:with-param` that the template doesn't declare, in an XSLT 1.0 stylesheet, where it's ignored
  - `.()`, a dynamic call of the context item; `@ *`, with whitespace after `@`; and `@*-5`
  - whitespace around a type, e.g. `as=" xs:integer "`, which was also highlighted as a node name
  - a comment or processing instruction in a text value template, e.g. `{$p <!--old--> + 1}`
- Code actions in a new untitled XSLT file no longer use the declarations of a closed one with the same name, e.g. `Untitled-1`
- A stylesheet no longer reports its XSpec file - e.g. one the **Create XSpec scenario** code action created - as an included or imported file not found once the XSpec file is deleted. The same applies to a deleted stylesheet that imported or included it
- The **Timeline** view no longer stays at *Loading...* for a stylesheet - it could when the extension had no XSpec runs to show for the file (a VS Code 1.145 issue, worked around)
- Formatting: in a stylesheet whose prefix for XSLT isn't `xsl`, e.g. `x:template`, or an XSpec file whose prefix for XSpec isn't `x`, the end tags of its elements are outdented again - they were indented as deeply as the element's content
- XSpec: the files of a deleted folder are removed from the Test Explorer - they stayed listed
- XSpec: a failed expectation's expected and actual results that are XML are highlighted as XML in the Test Results diff, and aren't checked, so no problems are listed for them
- XSpec: debugging a test, the Debug Console shows the stylesheet's `xsl:message` output, not the test runner's own messages, e.g. *PENDING* for each scenario not run
- Debugger: a local variable with a single item, e.g. `as="xs:decimal"`, is now shown with its value in the Variables view and as an inline value once the stylesheet has used it - it stayed *not evaluated yet*
- Debugger: a breakpoint in an XML comment is moved to the first instruction after the comment, keeping its condition, hit count or log message - it was unverified. Not past the end of the element the comment is in, e.g. from a comment at the end of a template into the next one
- Debugger: the output written so far is no longer checked as a stylesheet, so its problems aren't listed in the Problems view
- XML files: typing `<` no longer opens a list of general element snippets (`block-start-end-tag` and the rest) - with no schema, they don't know the document's elements. They're still there with Ctrl+Space. The suggestions the extension opens as you type - e.g. after `<` in a stylesheet, or `$` - now follow VS Code's `editor.suggestOnTriggerCharacters` setting, which can be set for one language, e.g. `"[xml]": { "editor.suggestOnTriggerCharacters": false }`
- Debugger: faded empty path steps no longer flicker back to full brightness at each step - the last pause's fades stay until the new pause's are ready, and then replace them in one go
- Schematron (`.sch`) files are formatted as you type - e.g. Enter indents the new line for its context - and on paste, as XSLT, XML and XSpec files are, and Tab on an empty line indents it for its context. They had no editor defaults, so VS Code's were used, with these off
- Debugger: **Run Without Debugging** (Ctrl+F5) with no `launch.json` no longer pauses at breakpoints and errors - it ran as **Start Debugging** did
- The warning for an `xsl:apply-templates` mode that no template rule has now says what's wrong - *No template rule has the mode 'm'* - instead of *Template mode 'm' not used*, which suggested the mode was declared but unused
- Schematron: SchXslt2, which runs Schematron files and their XSpec tests, is updated to 1.11.3. In a pattern with three or more rules for the same node, the third and later rules no longer fire after the second is suppressed - they gave false reports. `sch:name` is now evaluated for the rule's context node, not for its `subject`

## Release 2.1.0
*Nov 05 2026*

**This release adds a step-through XSLT debugger for SaxonJ, and XSpec testing.**
<p align="center">
<img alt="Screenshot showing linting of `as` attribute" src="images/debugger-xpath-step.jpg" width="850px">
</p>

Set breakpoints in a stylesheet, then debug it as Quick Run runs it - stepping through templates, functions and even multi-line XPath expressions, and inspecting variables as you go. It works with Saxon 12 or later, any edition, including Saxon-HE. See [XSLT Debugger](https://deltaxml.github.io/vscode-xslt-xpath/debugger.html) in the User Guide.

Run, debug and measure the coverage of XSpec tests from VS Code's Test Explorer, with XSpec files checked as you edit them. XSpec 4.1.2 is included, so there's nothing else to install. See [XSpec Tests](https://deltaxml.github.io/vscode-xslt-xpath/xspec.html) in the User Guide.

## Debugger
- **XSLT: Debug Stylesheet with SaxonJ** (the debug button in the editor title, or `F5` with no `launch.json`) debugs the active stylesheet with its XML context file - or from `xsl:initial-template` - using its Quick Run task's settings. With no `launch.json`, the **Run and Debug** view offers it, and a configuration for each `xslt` task in `tasks.json`; `launch.json` configurations use the `xslt-saxon` debugger type
- Breakpoints, with XPath conditions, hit counts and logpoints - `{xpath}` in a logpoint's message is replaced by its value, and `{$*}` by the local variables in scope - checked against the stylesheet, so that one where there's nothing to stop at is shown as unverified, with the reason
- Function breakpoints: stop when a stylesheet function, e.g. `f:total` or `f:total#2`, or a named template is called - wherever it's declared
- Step Over, Step Into and Step Out, through template rules, named templates, functions and global variables, and `xsl:for-each`, `xsl:for-each-group` and `xsl:iterate` - including line by line through multi-line XPath expressions, and into inline functions, e.g. one passed to `fold-left()`
- The Variables view shows the local variables and parameters in scope (including tunnel parameters), the context item, `position()` and `last()`, `current-group()`, `current-grouping-key()` and `regex-group()`, the global variables and parameters, and which result is being written to
- Inline values: while paused, the values of the variables declared earlier in the template or function are shown at their declarations
- XPath is evaluated in the Watch view, the Debug Console and on hover, with the in-scope variables, namespaces and the stylesheet's functions - `current()`, `current-group()`, `current-grouping-key()` and `regex-group()` give their values where execution is paused
- Pausing on dynamic errors - including `xsl:message` with `terminate="yes"` - with the error's code and message, and optionally on errors caught by `xsl:try`. For a stylesheet with static errors, which can't run, the notification gives the first of them
- Saxon's error messages are linked to their source in the Debug Console, and listed in the Problems view - removed for a file when it's edited
- The output written so far - the principal result and each `xsl:result-document`, indented - opens beside the stylesheet and is updated at each pause
- An **XSLT Debugger** log, in the Output panel, shows how each session was launched, and why one didn't start

## XSpec
- **Running tests**: the Test Explorer lists the XSpec files in the workspace, with their scenarios and expectations - run a file, or one scenario on its own with XSpec's `force-focus`. Each Saxon command and its messages are shown in the **XSpec** output channel, and **XSpec: Open Report** opens XSpec's HTML report
- **Failed expectations**: the expected and actual results are shown side by side as a diff, as XSpec compares them - without namespace declarations, with attributes in name order and maps in the expected order, and with what an expected `...` matches shown as `...`
- **Debugging tests**: debug a test with the XSLT debugger, with breakpoints in the stylesheet under test, or on an `x:scenario`, `x:call`, `x:context` or `x:expect` in the XSpec file - with `$x:result` in the Variables view at `x:expect`
- **Coverage**: **Run with Coverage** shows the lines of the stylesheet, and the modules it imports or includes, that the tests ran - with the coverage of each function and template
- **Schematron**: XSpec tests of a Schematron with an XSLT query binding are run as XSpec's command line runs them, with SchXslt2
- **Editing XSpec files**: checked as you type, against XSpec's schema and the stylesheet they test - its functions, templates, modes and parameters, and the XPath in `select` and `test` attributes - with auto-completion, hover help and links for the files they refer to
- **Creating tests**: the code action **Create XSpec scenario for …** on a function, named template or template rule adds a scenario testing it, and one on `xsl:stylesheet` or `xsl:package` creates a test file with a scenario for each. Auto-completion in an XSpec file offers the functions and templates that have no scenario yet
- **Navigation**: Go to Definition from `x:call`, `x:param` and `x:context` to the stylesheet; Find All References and Rename Symbol on a function or named template include its uses in the XSpec files that test it
- Tests are run with the Saxon jar of the `XSLT.tasks.saxonJar` setting, and with the Saxon settings of the stylesheet's task, if it has one - e.g. its classpath for extension functions, or its configuration file
- **XSpec: Delete Generated Files** deletes the files a run leaves in the `xspec` folders
- **Run history**: each XSpec run is listed in the **Timeline** view, with its pass and fail counts - hover over a run to see the tests that failed (VS Code 1.145 or later)
- The new `XSLT.xspec.legacyCompatibility` setting runs tests written for XSpec before 1.0 as that ran them, and `XSLT.xspec.allowSyntaxExtensions` sets when Saxon's syntax extensions are on for the tests

## Features
- **MCP server for AI assistants** (experimental, off by default - the `XSLT.mcp.enabled` setting): tools that an assistant such as Claude Code or GitHub Copilot can call to check stylesheets that aren't open, find declarations and references, show a module's imports, and describe item types and built-in functions. **XSLT: Set Up MCP Server for Claude Code** adds the server to Claude Code. See [AI assistants](https://deltaxml.github.io/vscode-xslt-xpath/ai-assistants.html#mcp)
- The extension can run in Visual Studio Code's Agents window, with the `extensions.supportAgentsWindow` setting - see [AI assistants](https://deltaxml.github.io/vscode-xslt-xpath/ai-assistants.html#agents-window)
- **XSLT packages**: packages in the workspace are found by their `xsl:package` name and version - no setting needed - and passed to Saxon when a stylesheet is run or debugged. A stylesheet sees a package's components as Saxon does, by their visibility, `xsl:expose` and `xsl:accept`, and problems with `xsl:use-package`, `xsl:accept`, `xsl:override` and package modes are reported as you edit, most with quick fixes. Package names are auto-completed, and packages are shown in the **XSLT Imports** view. See [XSLT Packages](https://deltaxml.github.io/vscode-xslt-xpath/xslt-packages.html)
- **Overriding package components**: the **Override Package Components...** refactoring, auto-completion and quick fixes write each overriding declaration from the package's signature; abstract components that aren't overridden are reported; Go to Implementations, Go to Declaration, Find All References and a CodeLens move between components and their overrides
- **Analyse as Package...** reports what would have to change for an imported library to become an `xsl:package`, and **Convert to Package...** makes the changes across the workspace, shown in the Refactor Preview first
- **`xdm:trace()`** traces a value anywhere within an XPath expression, formatted as `xdm:debug()` does, with **Wrap with xdm:trace()** and **Remove xdm:trace()** refactorings
- **Find Nodes with XPath** runs XPath expressions on an XML file from a query file, with the nodes found listed to step through - replacing Goto XPath
- Problems are kept up to date for every stylesheet open in a tab, not only the active one - so an AI assistant sees the problems of the stylesheets it changes
- The XML context file is now remembered for each stylesheet, and a new **XSLT: Edit Quick Run Task** command opens a stylesheet's Quick Run task
- Call Hierarchy (`⌥⇧H` / `Shift+Alt+H`) for stylesheet functions and named templates
- Hover over a mode shows where it's applied from, and a warning is shown for an `xsl:apply-templates` without a mode in a template rule with a mode
- Stylesheets that use a prefix other than `xsl` for the XSLT namespace, and modules that use different prefixes for the same namespace, are now supported throughout
- Character maps: `use-character-maps` names are checked, with auto-completion and go to definition. Entity references have auto-completion, hover help and highlighting
- New `XSLT.validation.externalFunctionPrefixes` setting: calls of functions with these prefixes, e.g. Java extension functions, aren't checked - the quick fix for a function that isn't found adds its prefix
- The linter supports forwards compatible mode: unknown XSLT elements and attributes from a later version are accepted where the specification allows
- New check: an empty attribute value where Saxon reports a static error - e.g. `href=""` on `xsl:import` or `xsl:include`, which imports the module itself, an empty `mode` or `priority`, or an empty `order` on `xsl:sort` - but not where an empty value is allowed
- New warning: a template rule whose union pattern has branches with different default priorities, where XSLT 4.0 gives the rule one priority, the highest (Saxon's SXWN9052) - so another rule may be chosen. Reported for XSLT 4.0 stylesheets, and for those run with Saxon's syntax extensions - or for every stylesheet, with the new `XSLT.validation.xslt40UnionPriorities` setting
- `allowSyntaxExtensions40` set to `auto` (the default) in a Saxon task now turns on Saxon's syntax extensions only for a stylesheet that needs them - XSLT 4.0, or using item types or notes, in any module - as with them on, Saxon 13 runs a stylesheet before XSLT 4.0 with some of 4.0's rules
- A **Set Up XSLT For SaxonJ** walkthrough, on VS Code's Welcome page, takes you through installing Java and SaxonJ, setting the Saxon jar path, and running or debugging a first stylesheet
- New file icons for XSLT, XPath, XSpec and Schematron files, shown when no file icon theme is installed
- Debugging: `xdm:debug()` output now shows the path of a JNode, e.g. `/lines/*[2]/sku`, above its value - as it does for an XML node

## Bugfixes
- Added support for symbol-rename for enum values - including values with a doubled quote, e.g. `'it''s'`, where a rename writes the new value in the form each literal uses (`''` or `&quot;`)
- `xdm:debug()` no longer fails with error FOTY0013 for a JNode, e.g. a variable declared `as="jnode(*, customer)"`
- Quick Run: an `xsl:param` default is no longer copied to the generated task when Saxon's command line can't evaluate it - e.g. when it refers to variables or to stylesheet functions - so the stylesheet's own default applies
- An `as` attribute on a literal result element, e.g. an aliased `<axsl:item-type as="{$type}"/>`, is no longer checked as a type
- Formatting: continuation lines of a multi-line XPath 4.0 string template that start with an enclosed expression are no longer re-indented
- Hover help and signature help no longer show indentation or excess whitespace from declarations that span several lines
- Icon now added for the XSLT imports view
- Support the `xsl:catch` variables: $err:additional, $err:stack-trace and $err:map
- The XSLT 4.0 functions `apply-templates`, `character-map` and `current-merge-key-array` are now recognised in XSLT 4.0 stylesheets
- A global variable can now refer to itself within an inline function, e.g. for a recursive function, as XSLT 4.0 allows
- A duplicate `xsl:map-entry` key in an `xsl:map` with a `duplicates` attribute is now a warning that says the attribute handles it
- `xsl:evaluate/@trusted` and `xsl:stylesheet/@main-module` are now reported as invalid attributes, as Saxon 13 doesn't implement them
- Auto-completion no longer duplicates text for a name with `-` or `:` - e.g. typing `$discount-th` and choosing `$discount-threshold` gave `$discount-$discount-threshold`, and `map:ke` gave `map:map:keys`. These names are now whole words, also for highlighting their other occurrences, Find and `⌘D` / `Ctrl+D`
- Auto-completion after a lone `$` or `@` no longer inserts a second one, e.g. `$$total`, and the `{` of an attribute or text value template in an XSLT 4.0 stylesheet now has the full list of completions
- The paths in settings - the Saxon jar, the HTML parser jar, the SaxonC path, licence file and library paths, and the XML catalog - can now have quotes around them, as Windows Explorer's **Copy as path** gives
- A missing, stray or misspelt end tag now gives one problem rather than a cascade, the outline stays correct, and a problem for an element left unclosed names it
- Well-formedness problems in `.xml` files are no longer reported twice when the Red Hat XML extension is validating them
- Formatting: indentation follows the same recovery from nesting errors as the linter, and Format Unchecked still splits one-line malformed XML
- Pressing `Enter` re-indents the line just finished, e.g. an `else` after `then`, and VS Code's auto-indent no longer adds extra blank lines or 20-space indents. Format-on-save with `modifications` no longer reformats whole one-line documents
- `Tab` on an empty line now indents it to the correct level
- Checking two stylesheets at once no longer gives false errors, e.g. lost global variables or the wrong XSLT version
- Extract Function uses the stylesheet's own imported declarations for its parameters
- Import precedence: a declaration in a later `xsl:import` now takes precedence over the same one in an earlier import, as in Saxon
- Problems with the `href` of `xsl:include`, `xsl:import` and the name of `xsl:use-package` are shown on the element name, so the squiggle isn't hidden by the link underline
- A missing `name` on XSLT instructions that require one, and a missing `href` on `xsl:include` and `xsl:import`, are now reported
- The linter no longer reports these, found with the W3C XSLT test suites:
  - a close tag with whitespace before `>`, e.g. `</xsl:stylesheet >`
  - a type whose prefix is declared after it in the same start tag, e.g. `as="xs:integer*" xmlns:xs="…"`
  - unprefixed XML Schema types, e.g. `string`, where `xpath-default-namespace` is the XML Schema namespace - also with `xsl:xpath-default-namespace` on a literal result element
  - shadow attributes for any attribute of an XSLT element, e.g. `_use-accumulators`
  - `xsl:original` with another prefix for the XSLT namespace, e.g. `t:original`
  - comments within an `as` type, `function() as xs:string`, a nillable element test such as `element(item, xs:untyped?)`, and `1&#60;=2`
  - multiplication by the context item after a constructor call, e.g. `(xs:dayTimeDuration('P1D')*.)`
- Arrow operators written with character references, e.g. `=&gt;`, `=!&gt;` and `-&gt;`, are no longer reported as invalid names or as calls of functions that aren't found; `&lt; =`, with a space, is now reported, as Saxon does
- EQNames with a `/` in the namespace URI, e.g. `Q{http://example.com/ns}main`, are no longer cut at the last `/` - this gave false problems for named templates, parameters and functions, e.g. for every scenario call in an XSpec compiled stylesheet, and broke Go to Definition and Find All References for them. The outline now shows a package's whole name
- An XPath file (`.xpath`) whose expression is only `.` or `/` no longer causes an internal error in the linter
- An EQName function after an arrow operator, e.g. `$m => Q{http://www.w3.org/2005/xpath-functions/map}find('a')`, is no longer reported
- An occurrence indicator after a prefixed type in a record type, e.g. `record(ids as my:id*)`, is no longer reported as an extensible record type
- A missing quote in an XPath string literal, e.g. `map { 'id': 'A1, 'lines': 2 }`, is now reported once, at the literal, with where the quote may be missing - not as a cascade of 'unexpected token' errors and an unmatched bracket
- Schematron (`.sch`) and DCP files now use the XML editing settings, as XSLT files do: a quote typed in an attribute value is closed, **Toggle Block Comment** gives `<!-- -->`, and `<?region?>` folding works
- The linter no longer reports an occurrence indicator on a kind test - e.g. `instance of element()*`, `treat as node()+`, or an inline function's parameter type such as `function($m as map(*)*)` - or multiplication after a kind test, e.g. `text() * 2`

## Release 2.0.0
*Oct 02 2026*

**This is a significant new release with important new features, improved and updated XSLT 4.0 support and bugfixes.**

The headline addition is **Quick Run**: run the active stylesheet with Saxon straight from a shortcut or toolbar button, with no task to configure first - it creates one for you with XSLT params pre-populated with any defaults.

This is backed up by signature help for built-in functions, hover help for user-defined ones, a rethought `xdm:debug()` output for xsl:message diagnostics, improvements to the linter, and fixes for a couple of long-standing auto-completion bugs.

## Features
- Updated and extended XSLT/XPath 4.0 support (see below)
- New signature help (parameter hints) while typing arguments, for built-in XPath/XSLT functions, user-defined `xsl:function`s and named templates in `xsl:call-template` - including those in imported/included stylesheets 
- Hover help and signature help for user-defined functions and named templates show the defaults of optional parameters, e.g. `$scale as xs:double := 1`
- Hover help now also shows the signature of user-defined `xsl:function`s, including those declared in imported/included stylesheets - not just built-in functions - and hover help for built-in functions links to their definition in the W3C specification
- **New Quick Run command** (`⌘⌥R` / `Ctrl+Alt+R`, or the editor toolbar button) runs the active stylesheet with Saxon without configuring a task first - the first run creates a task you can edit, and later runs reuse it
- New SaxonC support: an `xslt-c` task type runs stylesheets with the SaxonC command-line `Transform` executable (set with `XSLT.tasks.saxonCPath`), and a new Quick Run with SaxonC command
- Debugging: the `xdm:debug()` auto-complete for `xsl:message` replaces multiple `ext:print()` calls with a single function covering all in-scope variables, with better-formatted output including more detail on types, node content and node-paths
- Accumulators: names in `use-accumulators` attributes are checked against declared accumulators, a warning is shown for an accumulator not listed in any `use-accumulators` attribute, and `use-accumulators` has auto-completion, go to definition and find references
- Improved auto-completion of element and attribute names from the context XML file
- When an XSLT task completes, the notification has an **Open** button for the result file - and for an HTML result, **Open in Browser**, to view it in VS Code's integrated browser
- XML selection commands (select current, parent, first child, preceding or following element, and Goto XPath) are now in an **XML Selection** submenu of the editor's context menu, and in a new **XML: Select Element...** quick pick (`⇧⌘2` / `Ctrl+Shift+2`)
- Auto-completion: an `xsl:with-param` element for each parameter not yet passed, within `xsl:call-template` and `xsl:next-iteration`
- Auto-completion: snippets for `for`, `let`, `some`, `every`, `if`, `map` and `array` expressions, and after an operand only keyword operators such as `cast as` and `instance of` are suggested
- Rename Symbol and Find All References for a parameter of a function or template now include its `@param` in a documentation note, and keyword arguments for it in calls of the function, e.g. `scale := 2`
- New **Wrap with...** refactoring (`⌥⇧W` / `Alt+Shift+W`): wraps the selected instructions, or the element at the cursor, in an instruction such as `xsl:if`, `xsl:choose` or `xsl:for-each`, or a literal result element - chosen from a list of the instructions allowed at that point, with the recently used ones first
- Inferred imports: for an XSLT module that another stylesheet imports or includes, the top-level stylesheet is now found by scanning the workspace's XSLT files in the background, so references to its declarations resolve without it being opened first (setting: `XSLT.resources.inferParentFromWorkspace`) - where there's more than one, **XSLT: Choose Top-Level Stylesheet...** chooses the one to use, saved for the workspace
- New **XSLT Imports** view in the Explorer: for the XSLT module in the active editor, its top-level stylesheet - including one inferred from the workspace - with the tree of imports and includes, expanded down to the module, and a Quick Run button for the top-level stylesheet
- Quick Run: for a module that depends on declarations in the top-level stylesheet that imports it, so it can't be run on its own, you're offered the choice of running that stylesheet instead
- **XML Catalog support:** a new `XSLT.resources.catalog` setting names an OASIS XML catalog file, used to resolve the `href` of `xsl:import` and `xsl:include` and the URIs of `fixed-namespaces` - e.g. mapping `http://example.com/lib.xsl` to a local file, so its declarations are available to the linter, auto-completion and go to definition, and its document link opens the local file. The catalog's `uri`, `rewriteURI`, `uriSuffix` and `nextCatalog` entries are used, and changes to the catalog files are picked up automatically. An imported URI the catalog doesn't map to a file is reported, naming the catalog - a warning for an `http:` URI, which Saxon fetches, otherwise an error - and its document link opens the catalog, to add an entry for it. Hover help for an `href` resolved by the catalog shows the entry that matched, and the catalog files it was found through. In a catalog file, the `uri` and `nextCatalog` entries are document links, and warnings are shown for the files and folders of its entries that aren't found. The catalog is also passed to Saxon (the `-catalog` option) by `xslt` and `xslt-c` tasks, including Quick Run tasks, that don't set their own `catalogFilenames`. With no setting, a `catalog.xml` XML catalog in the root of the workspace folder is offered, with **Use** and **Don't Ask Again**
- New linter checks: `or`, `and`, `eq` and `,` in patterns, duplicate keys in map constructors and `xsl:map`, invalid braced URI literals, the order of `xsl:param`, `xsl:on-completion` and `xsl:next-iteration` within `xsl:iterate`, and a warning for an `xsl:function` with no content, which always returns an empty sequence
- New snippets for a new stylesheet: `xsl:stylesheet` and `xsl:package`, for XSLT 3.0 and XSLT 4.0 - an identity transform, or a stylesheet starting from `xsl:initial-template` - each with a namespace for your own functions, listed with the XSLT version on the right
- Quick Run: a stylesheet that declares an `xsl:initial-template` now runs when no XML context file is set, starting from the initial template - previously the context file had to be set to **None** first
- Backticks are now auto-closed, and enclose a selection, in XSLT and XPath - for XPath 4.0 string templates, and Markdown code spans in documentation notes

## XSLT 4.0
Support for the XSLT 4.0 and XPath 4.0 features implemented in Saxon 13 - the linter reports XPath 4.0 syntax as an error in XSLT 3.0 stylesheets.
- New linter, auto-completion, hover-help, references and refactor support for `record` and `enum` types - including checks for duplicate field names and enum values
- New XPath 4.0 syntax: the pipeline `->` and mapping arrow `=!>` operators, braced `if` expressions, map constructors without the `map` keyword, the new `-or-self` axes, and choice, `enum`, `record` and `fn` item types
- User-defined types declared with `xsl:item-type`: type names are checked, duplicate and circular declarations are reported, and go to definition and find references are supported
- Record types: map constructors are checked against the declared record type, and auto-completion lists the record's field names after the `?` lookup operator
- Function syntax: `fn` and focus functions, keyword arguments (with auto-completion of the called function's parameter names), optional parameters and partial function application
- JNodes: the `jnode()` type, and checks and auto-completion of record field names in path steps on `jtree($var)/`, or on a variable declared as a JNode for a record type, e.g. `jnode(*, person)`
- Snippets for the new `xsl:switch` and `xsl:array` instructions - for an `xsl:switch` on an `enum` type, the linter reports values not tested, with a quick fix that adds an `xsl:when` for each
- **Documentation notes:** an `xsl:note format="xdoc-md"` (Markdown with `@param`, `@return` and other tags) for a function or template is highlighted, shown in hover and signature help, and checked against the declared parameters
- Documentation notes: references to other declarations - after `@see`, or as a code span, e.g. `@see my:area#2`, `` `$scale` `` or `` `template my:draw` `` - have go to definition, hover help, find references and rename, and auto-completion of the declarations' names - an `@see` that refers to nothing is a warning
- Documentation notes: an [Invisible XML](https://invisiblexml.org) grammar for notes, `xslt-resources/xdoc-md/xdoc-md.ixml`, for turning them into XML with the XPath 4.0 `invisible-xml()` function
- Functions in no namespace: an `xsl:function` name without a prefix, e.g. `name="double"`, called as `double(2)` - a Saxon 13 extension - is no longer reported in XSLT 4.0, except with Saxon-HE - a function with the name and arity of a built-in function, e.g. `count`, is a warning, as it replaces the built-in function in calls without a prefix
- `.xpath` files are now treated as XPath 4.0
- Saxon tasks: the `allowSyntaxExtensions40` setting has a new default value, `"auto"`, which enables XPath 4.0 syntax unless the processor is Saxon-HE

## Maintenance
- New test infrastructure
- Added tests for tokeniser

## Bugfixes
- [#153](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/153) - syntax-highlighting corrupted and linter problem reported when a line-break followed a character or entity reference 
- [#154](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/154) - linter now reports invalid numeric literals
- Auto-completion: fixed a race condition where fast typing could queue overlapping completion requests, causing suggestions to sometimes go missing or show stale results from an earlier keystroke
- Auto-completion: node-path completions (e.g. `$var/`) now resolve correctly for a variable reference when the variable's `as` attribute appears before its `select` attribute, and within `xsl:for-each`
- General linter improvements - focussed on reporting errors on types
- Auto-completion: XPath suggestions no longer appear while typing within a string literal
- Auto-completion: key and accumulator name suggestions were missing within the first argument of `key()` and `accumulator-before()`/`accumulator-after()`
- Auto-completion: names from imported stylesheets were sometimes duplicated in `use-attribute-sets` and `xsl:call-template` suggestions
- Auto-completion: the `xsl:key` snippet now includes the `match` and `use` attributes
- Auto-completion: parameter, template and mode names were missing within `name` and `mode` attributes in XSLT 4.0 stylesheets
- XML selection commands: the keyboard shortcuts now work on Windows and Linux (`Ctrl+Shift+0` etc.), and only apply in XML, XSLT and other XML-based editors
- Auto-completion: XPath suggestions were missing, or only listed variables, within empty braces - for the enclosed expression of a string template, and for attribute and text value templates, e.g. `{}` - and are no longer offered within the text of a string template
- Formatting: blank lines are no longer given trailing whitespace, the Markdown content of an `xsl:note` keeps its relative indentation (for nested lists and code blocks) when it's re-indented, and the continuation lines of multi-line string literals and string templates are no longer re-indented, as that changed the string's value
- Problems panel: when a module's last problem was fixed, the problems listed for other open modules were cleared too
- Linter: a predicate on a string literal, e.g. `'a'[$show]`, is no longer reported as an error
- Linter: no longer reports a missing context item for `collection()` within an `xsl:function`, or an error for a `function(*)` return type on an inline function
- Imports on Windows: an `xsl:import` or `xsl:include` with an absolute path, e.g. `C:\lib\a.xsl`, or a `file:` URI with a drive letter, e.g. `file:///C:/lib/a.xsl`, now resolves - previously the module's declarations weren't found, and it was missing from the XSLT Imports view
- Imports: an `href` with a character or entity reference, e.g. `a&amp;b.xsl`, or percent-encoding, e.g. `my%20file.xsl`, now resolves to the right file - also for the URIs of `fixed-namespaces`
- Imports: a `file:` URI with a host, e.g. `file://folder/a.xsl` (two slashes) instead of `file:///folder/a.xsl`, is now reported on the `xsl:import` or `xsl:include`, with the reason - Saxon can't resolve it either - while `file://localhost/...` now resolves
- Document links: the link for an `xsl:import` or `xsl:include` now covers just its quoted `href`, not the characters after it
- Saxon tasks: many errors reported by Saxon were missing from the Problems panel, including type errors for an `as` attribute, dynamic errors such as division by zero, syntax errors, and errors raised by `fn:error()` - and an error in an imported or included module in another folder is now shown for that module
- Saxon tasks: running a task with no editor open failed with 'Variable ${file} can not be resolved'
- Auto-completion: suggestions no longer appear after an end tag completed by typing `</` quickly
- Refactoring: the extract refactorings, e.g. to `xsl:variable`, were missing for a selected map constructor or string literal, and used the structure of the active editor's document when requested for another document

## Release 1.7
*May 23 2025*

## Improvements

<img alt="Screenshot showing linting of `as` attribute" src="images/linting-of-the-as-attribute.png" width="750px">

> *The `as` attribute now has linting and subtle syntax-highlighting*

- [Issue #144](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/144) 
Checking has been added for all XPath Data Model types declared within `as` attributes on XSLT instructions.
  - The [linter](https://deltaxml.github.io/vscode-xslt-xpath/editing-xslt.html#checking) highlights problem tokens within the `as` attribute as errors
  - Types from imported schemas: namespace prefixes are verified but type names are not checked by the linter
  - CodeAction for Github Copilot ('star' icon in margin) suggests, for example, a fix for an incorrect type name
  - Robustness of the lexer associated with checking type names has been improved
    - Function types using the `function` keyword are now distinguished from anonymous function declarations
    - The type `xs:anyAtomicType` is now recognised
    - Occurence indicators `*`, `+` and `*` on function types are now recognised
  - [Syntax highlighting](https://deltaxml.github.io/vscode-xslt-xpath/editing-xslt.html#highlighting): `simpleType` and `nodeType` semantic tokens within the `as` attribute by default minimise visual clutter, using similar colours to generic attribute-value tokens
  - The `as` keyword for declaring return types for a function type, uses the `operator` semantic token, token highlight colour deliberately contrasts with the `simpleType` and `nodeType` token types
  - [XSLT Dark Themes](https://marketplace.visualstudio.com/items?itemName=deltaxml.xslt-dark-themes): all themes defined in this extension have updated colours for `simpleType` and `nodeType` tokens

## Bugfixes

- [Issue #146](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/146): A 'missing context-item' error was reported spuriously on the `?` map lookup operator if it occurred within a function and followed another map lookup
- [Issue #147](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/147): For auto-completion, the type name `xs:anyAtomicType` was not included in the auto-complete list
- [Issue #148](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/148): For auto-completion, replacing `xs:string` with `xs:integer` from the completion list gives `xs:xs:integer` - if we've double-clicked on the `string` word - fix must avoid duplicating the `xs:` prefix

## Code maintenance
- [Pull Request #145](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/145): Code comments in `languageConfiguration.ts` referenced 'XProc' within exported classes where this was not the correct language name.

# Release 1.6.7 and Release 1.6.8
*11 May 2025*

*Release 1.6.8 is a rollback release*

*Release 1.6.7 published prematurely*

# Release 1.6.6
*27 April 2025*

## Bugfixes
- Linter: The '?' `ArgumentPlaceholder` token for a Partial Function was erroneously reported as an error with a 'context item missing' message - 
  as if it were a lookup operator.
- Linter: Spurious 'unexpected' errors were reported in XPath expressions within CDATA sections with more than one text-value-template.

# Release 1.6.5
*22 April 2025*

## Improvements
- Auto-completion: `xsl:map-entry` completion snippet now includes the `key` attribute and is an empty-element snippet

# Release 1.6.4
*19 April 2025*

## Bugfixes
- Auto-completion: The auto-complete list for the 'as' attribute was re-triggered immediately after selecting an
  auto-complete item in the attribute
- Linter: When referencing types in XPath expressions, the occurrence indicators `*` and `?` were incorrectly marked as
  errors when found inside an `array()` or `map()` type specifier: e.g. `$a instance of array(xs:integer?)`

# Release 1.6.3
*30 March 2025*

## Bugfixes
- [Issue #143](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/143) -
  XML namespace declarations with whitespace preceding the '=' character were not recognised - causing false reporting of namespace errors

# Release 1.6.2
*30 March 2025*

## Improved User-Settings for XSLT
- 'Out of the box' editor user-settings defaults for the XSLT language are now optimised for the extension

## Bugfixes
- Linter: A false-positive 'missing context' error was reported for `?` lookup operator if it followed a function call with no args
- Linter: No error was reported if the conditional for an 'if-else' expression was not properly closed with a ')' character
  before the `then` keyword
- Auto-completion: the completion-list with the cursor following the '[' token was only populated with XPath locations

# Release 1.6.1
*8 February 2025*

## Non-functional changes
Updates related to rebranding of product sponsor company from _**DeltaXML**_ to _**DeltaXignia**_.

## Bugfixes
- tasks.json auto-completion hints for xsl:param 'name' were on the 'value' property and incomplete
- variable auto-completion: removed dead code affecting minor adjustment for range selection

# Release 1.5.17
*5 December 2024*

## (Non XSLT) Improvements
- XML Compare Configuration (DCP) Updates
  - Updates for XML Compare 16.0
  - Now provides auto-completion for attribute values from schema
    - (Previous auto-completion was for elements and XPath only)


# Release 1.5.16
*18 November 2024*

## Bug fixes
- XSLT/XPath editing auto-complete: the xpath axis was not always included in the auto-completion list
- XSLT/XML tag rename: the close tag was not properly updated with copy/paste was used to update the start tag
- Code Assist: the 'quick fix' code assist for the `ext:print` function call was not always triggered
- XPath lexer: falsely reported error when map lookup '?' operator was not preceded by a variable etc.
- XPath lexer: did not report an error when map lookup '?' operator had no context item
- Issue [#140](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/140) - xs:NMTOKENS etc. missing from functions list

## Improvements
- Auto-completion: extended template for `xsl:accumulator`
- Auto-completion: extended template for `xsl:function`

# Release 1.5.15
*5 November 2023*

## Bug fixes
- XPath editor auto-complete: typing `@` to trigger suggestion-list for attributes caused `@@` to be entered on accepting the suggestion

## Improvements
- Supplemented the auto-complete list for `fn:serialize()` with the 'adaptive' option for the function
- Saxon SQL extension functions now have auto-completion and linter support 

# Release 1.5.14
*3 August 2023*

## Improvements
- xsl:message auto-complete: `serialize($var, map{'method':'adaptive'})` added to suggestion list


# Release 1.5.13
*11 June 2023*

## Bug fixes
 - [Issue #124](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/124) Lexer: fix specific minor cases where problems were not reported

# Release 1.5.12
*5 June 2023*

## Improvements
- xsl:message debugging
  - ext:print() function adds space separator for a sequence of text-nodes
  - ext:formatValue() function calculates width specially if ellipsis is required

## Bug fixes
 - xsl:import/xsl:include href starting with `file:/` as in `file:/path/to/file` was not resolved to a correct file path - now fixed

# Release 1.5.11
*21 March 2023*

## Bug fixes
- Linter: spurious 'missing {' error reported for `$a as function(*)`
# Release 1.5.10

## Routine Maintenance
- Updated NPM dependencies

*11 March 2023*

## Improvements
- xpath-result-serializer.xsl library
  - the `ext:print()` function now always shows the serialized element start-tag if the element path starts with `root()`

## Bug fixes
- Linter:
  - spurious 'missing context' problem reported for node-name test following map lookup operator e.g. `$map?x[@class]

# Release 1.5.9
*5 March 2023*

## Improvements
- SaxonJS Tasks:
  - Added `relocate` property corresponding to SaxonJS command-line arg `-relocate:[on|off]`
  - Added `timing` property corresponding to SaxonJS command-line arg `-t`
- Linter:
  - Added basic syntax checking for anonymous function: `function($a) {$a + 1}`

## Bug fixes
- Linter - fixed spurious 'missing context' errors: 
  - for array constructor that is given context like: `$nodes![@class]`
  - for alternative array constructor that is given context like: `$nodes!array{@class}`
  - for map constructor that is given context like: `$nodes!map {'x': @class}`

# Release 1.5.8
*24 February 2023*

## Improvements
- Support `unprefixedElementNames` property for SaxonJS Tasks

## Bug fixes
- [Issue #120](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/120) Problem was reported for empty `name` attribute of `xsl:namespace` instruction - now fixed.

# Release 1.5.7
*23 February 2023*

## Improvements
- Linter enhanced to report problem with trailing `/` char. E.g. `(/books/)`

## Bug fixes
- Linter did not report 'missing context' problems inside `every`, `for` and `some` range-variable expressions - now fixed
- Related to the above: The 'extract xsl:function' full-refactor code action did not fix context problems inside range-variable expressions
- Auto-completion was triggered after accepting from the completion-suggestions if completion-item was a type like `xs:string`


# Release 1.5.6
*16 February 2023*

## Improvements
- Auto-completion:
  - New 'XML Context' status bar item shows XML context file used for XPath auto-completion
  - XML context file is changed (from most recently used) by clicking on the status bar 'context' item
  - When setting context file, recently opened XML files are listed as well as previously used context files

## Bug fixes
- Auto-completion:
  - No suggestions if XPath location included element-name test '*:name' - now fixed
  - Variable names were in suggestion-list when types were expected - now fixed
  - Completion-list triggering did not occur following named operators like 'and'
  - Auto-completion list empty for XPath starting with `$param/` when referencing an `xsl:param` with no `select` attribute
  - Auto-completion for XPath starting with `$variable` sometimes only listed the root element

# Release 1.5.5
*13 February 2023*

## Improvements
- Auto-completion for XPath functions:
  - Increase cases where function completion suggestions are triggered
  - On accepting suggestion, don't overwrite the following token when it immediately follows the cursor position
  - Improve suggestion trigger for TVTs and AVTs
  - General improvements in consistency when triggering suggestion list
  - Include variable completion suggestions always - instead of just on the `$` char trigger

# Release 1.5.4
*7 February 2023*

## Improvements
- XPath Result Serializer:
  - Supports color for SaxonJS also
  - QuickFix for `ext:print()` now includes 'xpath-result-serializer-color.xsl' that explicitly enables terminal colors via ANSI escape sequences
- XSLT Tasks:
  - Uses extended Saxon command-line-interface to support color xsl:message output:
    - Uses version in SaxonJAR path to determine the extended class version to use Saxon99/Saxon10/saxon11/Saxon12
  - Force use of base Saxon command-line-interface with tasks.json property: `"messageEscaping": "on"`
# Release 1.5.3
*3 February 2023*

## Improvements
- XPath Result Serializer:
  - Upgraded to v0.1.0 of XSLT module - supports bracket-pair colorisation etc.
  - QuickFix xsl:include path for XSLT module is now relative
  - QuickFix xsl:include path for XSLT module uses existing xpath-result-serializer.xsl path if found already in workspace folder
  - Saxon TextEmitter used by default when Saxon version prior to 9.2.0.2 found (override with XSLT task setting 'messageEscaping:on'

## Bug fixes
  - [#119](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/119): `xsl:strip-space` - problem wrongly reported for leading/trailing whitespace in `elements` attribute

# Release 1.5.2
*31 January 2023*

## Improvements
- Refactoring:
  - 'Extract xsl:variable' has improved indentation for extracted multi-line expressions
- XSLT Diagnostics:
  - New xsl:message auto-complete expoits new `ext:print()` function
  - Serializes any XPath 3.1 item with colorisation (when supported) and formatting
  - A QuickFix on the function inserts the required `xsl:include` and `xmlns:ext="...` code 

# Release 1.5.1
*19 January 2023*

## Improvements
- XSLT 4.0:
  - Added `htmlParserJar` User Setting for path of `nu.validator.jar` or `htmlparser.jar`
  - A warning is now set on `parse-html` function if the `htmlParserJar` property is not set in User Settings
  - Support for the `slice()` XPath function has been removed as the specification for this is changing
- Refactoring
  - 'Extract xsl:variable' support added to existing 'Extract xsl:template' and 'Extract xsl:function' support

## Bug fixes
- PickFile Task Input Command:
  - If recently used files were picked from list they were not promoted to top of list for next time - now fixed
  - For 'Select XSLT' command: if current-file was not xml an 'undefined.range' error occurred when checking for xml-stylesheet - now fixed
  - Don't show QuickPick list if there are no options other than 'Pick File' - go straight to the 'Pick File' option

# Release 1.5.0
*16 January 2023*

## Improvements
- Updated XSLT 4.0 support for Saxon 12:
  - New XPath 4.0 functions
  - Fixed support for types: type() and atomic()
  - Allow types to be used in match patterns
- XSLT Task Pick Commands:
  - To help distinguish same-filenames in the 'recently used' list, long-paths are left-truncated at point where paths diverge
  - [#114](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/114): Command `xslt-xpath.pickXsltFile` includes `<?xml-stylesheet href... ?>` in the current file in the pick-list

## Bugfixes
- XPath 4.0 unwanted error because '->' operator did not supply context to function definition within {}

# Release 1.4.3
*12 January 2023*

## Bugfixes
- Namespace scoping issues [Issue #116](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/116):
  - erroneously reported a prefix error when xmlns declared on same element but after the error token
  - failed to report prefix error when preceding self-closed element was declared with same prefix in xmlns declaration
# Release 1.4.2
*11 January 2023*

## Improvements
- Improved clarity of file pick list
- More details in documentation on how to use new pickfile commands

## Bugfixes
- Recently used list was not cleared properly in workspacestate

# Release 1.4.1
*10 January 2023*

## Features
- [Issue #110](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/110): XSLT Tasks can prompt for file-selection via file-explorer or 'recent files' list
  - `"xsltFile":   "${command:xslt-xpath.pickXsltFile}",`              select from current file - if xslt - or recently used xslt files
  - `"xmlSource":  "${command:xslt-xpath.pickXmlSourceFile}",`         select from current file or recently used stage1 source files
  - `"xmlSource":  "${command:xslt-xpath.pickStage2XmlSourceFile}",`   select from recently used stage2 source files or stage1 result files
  - `"resultPath": "${command:xslt-xpath.pickResultFile}",`            save to recently used stage1 result files
  - `"resultPath": "${command:xslt-xpath.pickStage2ResultFile}",`      save to recently used stage2 result files
- New Command: `XSLT: Add XSLT inputs to Tasks File`
  - Adds 'inputs' property to `task.json` to provide convenient way to customise file-selection
- An information message is now shown when an XSLT task completes

User 'QuickPick' shown when task invoked referencing `${command:xslt-xpath.pickXsltFile}`:

![xslt-tasks-file](https://user-images.githubusercontent.com/2734234/211498633-703b0479-3245-49f0-8a8e-ebd67e79a0b7.png)

# Release 1.4.0
*2 January 2023*

## Features
- New Support for [VSCode Refactoring](https://code.visualstudio.com/docs/editor/refactoring):
  - **Extract instructions to xsl:function** - partial/full refactor + 
  - **Extract expression to xsl:function** - partial/full refactor +
  - **Extract instructions to xsl:template**:
    - Adds required arguments for the function call - notable context-properties include:
      - 'variables' where variable references are not resolved for the new function
      - 'context'   where context nodes are needed: node-name-test, axis, `base-uri()`, root, etc.
      - 'position'  where the `position()` function lacks context
      - 'last'      where the 'last()` function lacks context
    - Refactors `xsl:variable` to `xsl:sequence` if it is the last instruction within the new function
    - Adjusts code formatting for the new function
    - Adds appropriate `expand-text` attribute to the `xsl:function` instruction 
    - Triggers the *Rename Symbol* action for the newly created function name
- **Symbol-Outline** **BreadCrumbs**: 
  - selecting any part of an attribute now makes it the current symbol - previously only the attribute name was 'active'
- **Linter**: 
  - Expressions requiring the context-item are highlighted as problems when there is no context-item
- **Syntax-Highlighter**: 
  - More consistent highlighting for name-tests that include `*` wild card, like: `@*:class` or `@dev:*`

## Bugfixes
- 'Rename Symbol' did not work as expected when a call to a function with no arguments was selected
- Linter: The `axis` token in XPath expression like `child::text()` was not validated - now fixed
- Syntax-highlighter: the `name` attribute of `xsl:merge-source` was treated as an Attribute Value Template

# Release 1.3.8
*21 November 2022*

## Bugfixes
- XPath linter: the '+' occurrence indicator in `item()+` and `element('div')`+ was not given the correct token type - causing the linter to falsely report an error

# Release 1.3.7
*17 October 2022*

## Bugfixes
- A false problem was reported with `:=` operator if it was not preceded by whitespace
- A problem was reported for the '?' lookup operator following a '.' context-item selector - now fixed
- XSLT 4.0: 'map' and 'array' attributes on instructions like 'xsl:for-each' were not treated as expressions - now fixed

# Release 1.3.6
*9 October 2022*

## Features
- Auto-complete for XML Comments improved - now triggered by '!' character following '<'
- Auto-complete for CDATA section improved - now triggered by '!' character following '<'
- Auto-complete for Processing Instructions improved - now triggered by '?' character following '<'

## Bugfixes
- Problem was reported for '/' step operator following an attribute-name test e.g. `@attr/string()` - now fixed


# Release 1.3.5
*25 September 2022*

## Bugfixes
- Fixed 'Goto Definition' for `mode` symbol of `xsl:template`, `xsl:apply-templates` and `xsl:mode` instructions
- Fixed 'Goto References' for `mode` symbol of `xsl:template`, `xsl:apply-templates` and `xsl:mode` instructions
- Fixed 'Rename Symbol' for `mode` symbol of `xsl:template`, `xsl:apply-templates` and `xsl:mode` instructions


# Release 1.3.4
*13 September 2022*

## Bugfixes
- Regression: '`\`' step operator reported as invalid if it follows a variable: e.g. `$a/books` - now fixed


# Release 1.3.3
*12 September 2022*

## Bugfixes
- Regression: '`?`' lookup operator reported as invalid if it follows a map-lookup: e.g. `$a?top?title` - now fixed

# Release 1.3.2
*11 September 2022*

## Bugfixes
- __Sticky-Scroll__: `xsl:variable` did not stick while `xsl:sequence` did - now fixed
- __Lexer__: spurious `unexpected token` error for empty map constructor: `map{}`
- [Issue #105](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/105): linter in error when reporting on value of `use` attribute of `xsl:context-item` instruction - now fixed
- [Issue #106](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/106): when a function is referenced using the `?` map lookup operator, the arity of that function is not known statically and should therefore not be checked

## Features
- Linter now checks that token following a `=>` arrow operator is valid 
- Linter now checks that token preceding a `?` map lookup operator is valid 

# Release 1.3.1
*29 August 2022*

## Bugfixes
- [Issue #103](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/103) validation for `elements` in `xsl:preserve-space` and `xsl:strip-space` only accepted `*` value - now fixed
- Auto-completion for modes:
  - '#' char was repeated if it was the auto-complete *trigger* - for example: `##current`
  - did not split space-separated mode names
  - for `xsl:template` instruction did not include '#all'
  - modes used/defined in imported modules were not included in auto-complete list - now fixed

# Release 1.3.0
*9 August 2022*

## Bug Fixes
- [Issue #102](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/102): 'Goto Definition' command failed from a multi-line function call. Now fixed.

# Release 1.2.9
*12 June 2022*

## Bug Fixes
- XML formatter: Detected newline following internal DTD subset prevented line-formatting of the whole document - now fixed
- XML formatter: Adding an empty newline within an attribute value produced inconsistent indentation - now fixed

# Release 1.2.8
*2 June 2022*

## Features
- Document Comparator Pipeline (DCP) support extended for new CALS table processing features added in XML Compare 12.0

## Bug Fixes
- 'Select Element' command: selection included character following the element end
- 'Select Next/Previous Element' commands did not work reliably when repeated
- A spurious problem was reported for XPath comment following a ',' char in a complex expression

# Release 1.2.7
*22 May 2022*

## Features (improved linter)
- XSLT attribute values with enum types are now validated
- 'Document Comparator Pipeline` (DCP) elements and attribute names are now validated
- DCP attribute values with enum types are now validated

# Release 1.2.6
*16 May 2022*

## Bug Fixes
- The XPath linter could erroneously report variable reference problems if complex expressions, like an 'If Expression' occurred within a multi-part 'Let Expression', this issue has now been fixed

# Release 1.2.5
*5 May 2022*

## Features
- Improved auto-complete snippets for `xsl:try` / `xsl:catch` blocks

## Bug fixes
- Text for mouse-hover assistance on XSLT functions had missing space characters following `as` for return types

# Release 1.2.4
*30 April 2022*

## Bug fixes
- A spurious 'variable not defined' error was reported when an `IfExpr` was nested within a `LetExpr` - now fixed

# Release 1.2.3
*9 April 2022*

## Bug fixes
- XPath 4.0 expressions of the form: `for $member in $var...` were not supported by the DiagnosticsProvider - now fixed

# Release 1.2.2
*12 March 2022*

## Bug fixes
- `fn:count` and `fn:code-points-to-string` functions (using prefixes) were erroneously marked with an arity error - now fixed
- linter marked `&lt;=` and `&gt;=` as errors - now fixed
- Regression in last release cause 'expand-text' attribute on root element to be ignored - now fixed

# Release 1.2.1
*6 March 2022*

## Features
- Improved auto-complete for XSLT 4.0 xsl:switch instructions

## Bug fixes
- xsl:if instruction in XSLT 4.0 did not support 'then' and 'else' attributes - now fixed

# Release 1.2.0
*2 March 2022*

## Features
- Basic language support for [XSLT 4.0 (proposed)](https://www.saxonica.com/documentation11/index.html#!v4extensions)
  - Auto-completion for new functions and XSLT instructions
  - Hover assistance for new function signatures
  - Syntax-highlighting
  - Linter extended for new syntax, functions and XSLT instructions
  - New `allowSyntaxExtensions40` property for XSLT tasks (default:off)

# Release 1.1.1
*19 February 2022*

## Bug Fixes
-  _Rename Symbol_ and _Find All References_ features did not support `xsl:with-param` declarations inside `xsl:next-iteration`
-  _Rename Symbol_ and _Find All References_ features did not support `xsl:with-param` declarations inside `xsl:call-template`


# Release 1.1.0
*17 February 2022*

## Features
- __Rename Symbol__
  - All in-scope usages of the symbol will be renamed - across all imported stylesheet modules
- __Find All References__
  - View and navigate between all references for a selected symbol in the References Pane

# Release 1.0.2
*1 February 2022*

## Bug Fixes
- [Issue #93](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/93) - when the `=>` operator was used before an anonymous function call, the arity of subsequent calls to named functions was calculated as if the `=>` operator preceded them also, so a problem was reported in error

# Release 1.0.1
*29 January 2022*

## Bug Fixes
- Erroneous problem was reported for `map(*)` and `array(*)` used for type testing, because these were tokenized as functions - now fixed
- Auto-completion for `<xsl:text>` was a self-closing tag - now fixed

## Features
- Auto-completion for `<xsl:choose>` now includes a child `<xsl:when>` instruction
- [Issue #94](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/94) - don't report problems for functions in the 5 (legacy) EXSLT namespaces documented [here](https://developer.mozilla.org/en-US/docs/Web/EXSLT)

# Release 1.0.0
*15 January 2022*

*Version number set to 1.0.0 to re-baseline this release after 2 years development and 16K+ installs*

## Bug Fixes
- Error occurred when `initialTemplate` in tasks.json was set to an empty-string. Now fixed

## Features
- XSLT-JS Tasks: To export XSLT files to SEF without execution, a new (optional) 'execute' property can be set 'false' 

## Code Tidying
- Early preparation for web extension for taskproviders: avoid 'rootpath' and use of NodeJS path api

# Release 0.3.17
*20 December 2021*

## Bug Fixes
- [issue #92](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/92) Line breaks in XPath string literal caused 'unexpected token' problem to be reported erroneously (Originally reported in [XPath Notebook issue #6](https://github.com/DeltaXML/vscode-xpath-notebook/issues/6))

# Release 0.3.16
*28 November 2021*

## Bug Fixes
- [issue #91](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/91) A problem was erroneously reported when an ifElse expression, without enclosing brackets, was included in an XPath Map constructor.
- No problem was reported when a trailing `else` operator was found following an `ifExpr`
- For compound expressions like `forExpr`, no problem was reported when a `,` (comma) operator was found when an expression was expected

# Release 0.3.15
*2 November 2021*

## Features

- Added support for SaxonJS Interactive Extensions
  - Auto-completion for xmlns, extension instructions, extension functions and browser-events in modes
  - Problem reporting for extension instructions and extension functions
  - Interactive function signature/description shown on hover

# Release 0.3.14
*27 October 2021*

## Features

- Special syntax-highlighting for map-keys inside map-constructors that are strings
- Improved problem-reporting for problems inside map-constructors

## Bug Fixes

- Problem was reported spuriously for `*` occurrence indicator when declaring an arg for an anonymous function - e.g. `$a as node()*`

# Release 0.3.13
*2 October 2021 (update)*

Published with updated vsce tool as previous release did not appear to update properly in the VS Code Marketplace. Updated Readme.md.

# Release 0.3.12
*2 October 2021*

## Features

- Improved semantic token configuration to work better with 'Kary Pro' color them

## Bug Fixes
- [issue #89](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/89) VS Code froze when opening a new XSLT file in the editor or deleting all the context of an existing XSLT file in the editor

# Release 0.3.11
*12 September 2021*

## Features

- XPath location auto-completion can now use context from XPath Notebook variables

## Bug Fixes
- [issue #86](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/86) the `?` lookup operator was erroneously marked as an error at the start of a predicate


# Release 0.3.10
*6 September 2021*

## Patch for regression bug

- previous release caused XSLT function lookup to fail due to arity error - now fixed

# Release 0.3.9
*6 September 2021*

## Bug Fixes

- Auto-completion for XPath location node-name test following `..` step operator failed - now fixed
- Auto-completion for XPath location `*` wildcard and `node()` following `..` step operator failed - now fixed

# Release 0.3.8
*5 September 2021*

## Features

- XPath location auto-completion improvements:
  - Support union `|` and comma `,` operators in parenthesis: `/books/(paperback|hardback)/`
  - Support variables in XPath locations: `let $a := /countries, $b := $a/country return $b/...`
  - Add XPath location auto-completion support on lhs and rhs of expressions within parenthesis and functions

# Release 0.3.7
*3 September 2021*

## Features

- XSLT editor auto-completion improvements:
  - Provides auto-completion for XPath location steps using last active XML source
- Standalone XPath editor auto-completion improvements:
  - Improved trigger for auto-completion list
  - Provides auto-completion for XPath location steps using last active XML source
- New `Use Source File` user setting controls how completion-list for XPath node names is populated

## Bug Fixes
- [issue #83](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/83) references to imported functions erroneously reported as broken due to function arity problem
- [issue #84](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/84) when xslt editor lost focus - spurious problems were often reported in the non-focused editor
- [issue #85](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/85) XSLT Tasks: when xmlSource property was not supplied the -s: command-line arg was still used resulting in a Saxon error.

# Release 0.3.6
*10 August 2021*

## Features

- Links in documentation for new XPath Notebook companion extension
- Improved XPath problem-reporting
  - When scope of range-variables limited by ',' sequence concatanation op
  - In if/else block, when ',' sequence concatanation op found instead of 'else'
  - New 'Select first child element' command
  - Added Keyboard shortcuts for all 'XML: Select ... element' commands


## Bug Fixes
- 'Goto XPath' command did not work reliably - now fixed
- 'Select ... element' commands did not work reliably - now fixed
- 'EnableAssertions' setting in Saxon XSLT task caused an error when XSLT task was run
- 'Timing' setting in Saxon XSLT was confusing as it allowed any string - permitted strings now: 'on' and 'off'

# Release 0.3.5
*28 July 2021*

## Features

- New `xslt-xpath.selectXPathInDocument`: Opens file with `uri` arg and selects XML node indicated by the `xpath` arg

## Bug Fixes

- `Goto XPath` command, selected the node but did not scroll to the selection. This has now been fixed. 

# Release 0.3.4
*24 July 2021*

## Features
- new `setVariableNames` external command for XPath problem reporting and auto-completion (required by XPath Notebook)
- 'XPath Prolog' support for `%` prolog-separator (required by XPath Notebook)

## Bug Fixes

# Release 0.3.3
*9 July 2021*

## Bug Fixes
- [issue #78](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/78) When hovering over a higher-order function reference (e.g. `substring#2`) hover-assistance is now shown.
- Auto-completion snippet for `xsl:value-of` instruction is now a self-closed tag
- Spurious problem reported for `xs:numeric`
- Auto-completion list for types now includes `xs:numeric`

## Features
- New root-element auto-completion snippet for `xsl:package`
- Auto-completion snippet for `xsl:copy` no longer includes the `select` attribute (not commonly used)

# Release 0.3.2
*17 June 201*

## Bug Fixes
- [issue #74](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/74) Problems reported in a file after the document is no longer the active document. Problems were not reported when the file was the active document.
- The Auto-complete suggestions list was triggered when invoking the *Tag Close* feature by pressing `</` - this has now been fixed.
- Inferred imports - if a stylesheet module was indirectly imported, only the parent was imported, instead of the parent's parent etc.
- Syntax highlighting for attribute name was not right when entity reference was within the attribute value

# Release 0.3.1
*11 June 2021*

## Bug Fixes
- [issue #73](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/73) Spurious 'Invalid Name' problem reported in XPath for @*:data

## Features
- [issue #71](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/71) Saxon XSLT Tasks now support the `--feature` command-line arg: For example, to disable DTD validation: 
```
--parserFeature?uri=http%3A//apache.org/xml/features/nonvalidating/load-external-dtd:false
``` 
- [issue #72](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/72) Inferred `xsl:import` - when navigating from parent stylesheet to non-standalone stylesheet modules with missing `xsl:import`. Prevents spurious 'not defined' warnings, improves auto-completion etc.

# Release 0.3.0

*June 4 2021*

## Bug Fixes
- [issue #67](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/67): Error thrown in other extensions because parsing of task.json was not robust for JSONC
- [issue #68](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/68): Syntax highlighting of last char of an XPath within an attribute-value-template was not correct
- To prepare for remote environments (SSH etc) - file handling now uses the VSCode API instead of NodeJS

## Features
- New Documentation for the extension: [User Guide for XSLT/XPath in Visual Studio Code](https://deltaxml.github.io/vscode-xslt-xpath/)

# Release 0.2.9

*May 16 2021*

## Bug Fixes
- [issue #63](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/63): spurious errors reported for `map {$id: $name}` - caused by tokenizer problem with `$id:`
- [issue #64](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/64): `name` attribute for non self-closed `xsl:with-param` element with `tunnel="yes"` attribute was marked as invalid
- [issue #65](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/66): when running `xslt-js` tasks on Windows the terminal process exits with error code 193

## Feature Changes
- The `xslt-js` task now uses *npx* for running the `xslt3` package and thus no longer needs/uses the path specified at `nodeModulesFolder`

# Release 0.2.8

*May 15 2021*

## Bug Fixes
- XML error was reported when whitespace found outside root element - now fixed
- XPath formatting: If comma found at end of `else` block the block indentation was not reverted - now fixed
- [issue #56](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/56): `$err:line-number` variable reference not recognized
- [issue #57](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/57): `xsl:with-param` names for `xsl:call-template` no longer checked if there's a `tunnel` attribute
- [issue #58](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/58): `xsl:break` instruction not entered properly in schema - spuriously reported invalid `select` attribute
- [issue #59](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/59): `*` token following a `]` was not converted to `op:numeric-multiply` token - causing a spurious validation error for the following operand - now fixed
- [issue #60](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/60): spurious 'invalid entity name' warning for `&#9;`
- [issue #61](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/61): spurious 'undeclared prefix' warning for preix of a node-test in xpath when xmlns declaration is on same element
- [issue #62](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/62): Clash with [vs-code-bpmn-io](https://github.com/bpmn-io/vs-code-bpmn-io) extension - was overriding the 'bpmn' language id to 'xml' - causing said extension to not recognize BPMN files.

## Features
- Basic XML syntax checking for BPMN files
- Syntax highlighting for BPMN files - uses Semantic highlighting
- XML formatting for BPMN files

# Release 0.2.7

*May 1 2021*

## Bug Fixes
- there was no auto-completion for XSLT attribute names on new lines - now fixed
- no problem was shown if duplicate xmlns declaration was found on same element tag - now fixed
- auto-completion: excessive triggering of the suggestion list was distracting - suggestion list no longer triggered for space characters

## Features
- function signature and description shown on hover for built-in functions in XPath or XSLT

# Release 0.2.6

*March 20 2021*

## Bug Fixes
- as-you-type indentation for XPath files was erratic - this issue has now been fixed
- XPath expressions with `?` operator following a `!` operator were wrongly marked as invalid
- xsl:output method auto-complete now includes 'json' and 'adaptive'

## Features
- XSLT Tasks: Saxon-JS 2.1 `-json` command-line arg is now supported via the `useJsonSource` boolean property
- new command for extensions: `xslt-xpath.symbolFromXPath`
- All symbol-related features now support XML attributes
  - Outline View: XML attributes shown within an `attributes` container for each XML element
  - `Goto XPath` XPath locations ending in `/@attributename` navigate to the actual attribute instead of the containing XML element


# Release 0.2.5

*March 10 2021*

## Features
(bug fixes only)

## Bug Fixes
- The 'Goto Definition' feature for functions, variables and other symbols from an imported/included file did not work on Windows. This was due to character escaping issues when creating the file URI. This issue has now been fixed.

# Release 0.2.4

*March 6 2021*

## Features
(bug fixes only)

## Bug Fixes
- Attempt to resolve XSLT task issues associated with shell-specific escaping. The Saxon JS and Java tasks now use a processExecution instead of a shellExecution.

# Release 0.2.3

*February 25 2021*

## Features
(bug fixes only)

## Bug Fixes
- An entity-ref or character-ref in XPath string literal was shown as error incorrectly - this has now been fixed
- A `*` multiplication op was incorrectly tokenised as a wildcard - causing the following number token to be shown incorrectly as an error - this issue has now been fixed.

# Release 0.2.2

*February 24 2021*

## Features
- Standalone XPath editor diagnostics: Use XML namespace prefixes from last active XML document
- Goto XPath - quick input XPath location to select specific XML element
- Get XPath - show XPath location for current selection
- XML Element Editor Selection commands:
  - Current Element
  - Preceding Element
  - Following Element
  - Parent Element
- Extension Command - Select element for given XPath

## Bug Fixes
- For Windows OS, the 'follow-link' feature for `xsl:import` did not work - this has now been fixed

# Release 0.2.1

*February 10 2021*

## Features
- Formatting provider no longer attempts to fix indentation of CDATA content
- New auto-completion for CDATA, XML comments and XML processing instructions
- Stand-alone XPath editor:
  - new problem reporting exploits existing XSLT editor features for XPath
  - new XPath-only code formatter 

## Bug Fixes
- Issue [#37](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/37): String literal error was reported for `&quot;text&quot;`
- for/let expressions were not checked for `in`/`:=` operators

# Release 0.2.0

*January 23 2021*

## Features
- New auto-completion for 'xsl:message' to output formatted list of in-scope variable names/values
- Minor enhancements to token definitions - improves syntax-highlighting for some colour themes

# Release 0.1.9

*January 4 2021*

## Bug Fixes
- Issue [#27](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/27): Token error was reported when XML file was empty
- Auto-completion items: within `xsl:iterate` instruction, the `xsl:next-iteration` instruction is now shown
- Auto-completion items: only `xsl:param` names for `xsl:iterate` now shown within `name` value of `xsl:with-param` inside a `xsl:next-iteration`
- On accepting the `xsl:next-iteration` auto-completion item, the snippet inserted now includes an `xsl:param` instruction
- XML angle-brackets now have alternate `punctuation.definition.tag.xi` scope to support themes like **One Dark Pro**
- Triggering of auto-complete suggestions is not inhibited when following an auto tag-close

## Features
- Problem reporting for invalid XSLT instruction names - given the parent instruction
- Problem reporting for invalid XSLT attribute names on XSLT elements

# Release 0.1.8

*August 27 2020*

## Bug Fixes
- Issue [#27](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/27): TypeScript build issue affecting linux users (extension load error) - compiled version of xsltSchema.ts had incorrect case
- Issue [#27](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/27): getTextForToken causes unhandled error if token.startCharacter < 0

# Release 0.1.7

*August 23 2020*

## Features

- XML entity references within XPath string-literals now have special syntax highlighting
- Improved context-checking when triggering auto-completion
- Now supports auto-completion for mode in xsl:apply-templates
- Now supports auto-completion for xsl:with-param names within xsl:next-iteration
- Now checks xsl:with-param names within xsl:next-iteration

## Bug Fixes

- XML Well-formedness: entity references within XPath string-literals were not checked
- XML namespace prefixes for variable names were not checked, for example, `err` in `$err:code`
- Auto-completion data for mode names included 'stale' data from previous edits

# Release 0.1.6

*August 9 2020*

## Features

- Improved XPath Diagnostics
  - Show error when an XSLT attribute expecting XPathExpr is empty
  - Improved error reporting for missing operators in XPathEXPr
- For code-folding, added support for `region` and `endregion` processing instructions

## Bug Fixes

- Two-word XPath operators like 'instance of' were reported as errors

# Release 0.1.5

*August 6 2020*

## Features

- Resolves XSLT package names in `xsl:use-package` instructions
- More extensive XPath syntax checking
- Improved auto-completion

## Bug Fixes

- In some cases, there were duplicates in the auto-complete items list

# Release 0.1.4

*July 22 2020*

## Features

- More extensive built-in checking of XPath syntax within XSLT
- User settings can enable/disable XSLT tasks
- The XSLT TaskProviders `resolveTask` function is now implemented - to co-exist with other TaskProviders
- Trigger auto-complete for xmlns declaration

## Bug Fixes

- Incorrect tokenising of function names with 'Q' character
- Error was not reported for user-defined function name with no prefix
- Some valid operator tokens at end of XPaths were reported as errors
- Task providers did not handle trailing `,` inside tasks.json
- Auto-completion item for xsl:param inside xsl:function incorrectly included a `select` attribute


# Release 0.1.3

*July 12 2020*

## Features

- Saxon-JS Integration for Visual Studio Code (Stable)
- New options for Saxon (Java) XSLT Tasks - [Issue #17](https://github.com/DeltaXML/vscode-xslt-tokenizer/issues/17)
- Auto-completion added for XSLT literal-result elements/attributes
- Auto-completion for generic XML elements/attributes
- Auto-completion for XSLT elements with start/end tags now inserts cursor in new empty line between tags
- Added checks for token preceding an XPath string-literal, if any, is valid
- Added check for incomplete XPath string-literal at end of expression
- Added support for DeltaXML's [Document Comparator Pipeline (DCP)](https://docs.deltaxml.com/xml-compare/latest/dcp-user-guide-9340381.html) format

## Bug Fixes

- XPath variable declarations following string-literals in let-expressions were not checked/resolved
- In XPath, `/` `*` and `.` chars following a `,` char were marked as errors
- In XPath `?*` lookup operation was not tokenised properly - affected auto-completion/error reporting
- In XPath `$element/@xml:*` the `xml` prefix was marked as an error
- An XSLT non self-closed global variable declaration would be incorrectly marked as unused - when not followed by a self-closed element
- Attempted to load file even when XSLT import/include hrefs referenced a directory

# Release 0.1.2

*June 28 2020*

## Features

- XSLT Transforms can now be configured for and run by Saxon-JS 2.0 in Node. 

## Bug Fixes

- An uppercase 'Q' character in a variable name showed incorrect syntax highlight color and diagnostic error - was caused by a tokenisation issue.
- Undeclared namespace prefixes in node-name tests and attribute-name tests in XPath expressions were not being marked as invalid.
- Pasting content after the first non-whitespace char on a line caused that line to be indented incorrectly
- In XPath, the expression '?*' marked as the only part of the expression or at the end of an expression was marked as invalid.
- Auto-completion: xmlns declaration for XPath map namespace was assigning the 'array' prefix.
- Self-closing a start tag with no attributes did not cause the orphaned end tag to be deleted.
- XSLT Tasks: Specified parameters in task were duplicated in the command-line
- XSLT Tasks: Specified parameters were not properly enclosed in " (quote) characters.
- Diagnostic error was incorrectly shown for an XPath ending with `, .` or `, *` or `, /` 


# Release 0.1.1

*June 26 2020*

## Features

- Converting a start-tag (with a corresponding end-tag) to a self-closing tag by adding a '/' char results in the element contents up to and including the end tag being deleted. To keep the XML well-formed.

## Bug Fixes

- 'As-you-type' formatting was erratic within XPath expressions when adding a new-line. This issue has not been fixed.

# Release 0.1.0

*June 21 2020*

First release to Visual Studio Code Marketplace
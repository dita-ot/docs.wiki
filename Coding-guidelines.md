Please follow these guidelines when contributing changes to the [DITA Open Toolkit docs][1].

- [Coding conventions](#coding-conventions)
- [Terminology](#terminology)
- [Tagging](#tagging)
  - [DITA-OT parameters](#dita-ot-parameters)
  - [Plug-ins](#plug-ins)
  - [Ant targets](#ant-targets)
  - [\(Pre\)processing modules/steps](#preprocessing-modulessteps)
  - [DITA-OT error messages](#dita-ot-error-messages)
- [Style guidelines](#style-guidelines)
- [Information architecture](#information-architecture)
  - [Indexing](#indexing)

## Coding conventions

- **Use soft-tabs _(spaces)_ with a two-space indent.**  
   _(They're the only way to guarantee code renders the same in any environment.)_
- Nested elements should be indented once _(two spaces)_.
- Keep lines fewer than 120 characters.  
   _(This prevents horizontal scrolling in GitHub edit & unified diff views.)_
- Use UTF-8 encoding.
- Trim trailing white space on save.
- End each file with a blank newline.

**Note:** Most of these preferences are defined in the [oXygen][2] project file and an `.editorconfig` file, so if you use oXygen to edit the docs or a tool that supports the [EditorConfig][3] convention, your editor should do the right thing.

## Terminology

We consider “DITA Open Toolkit” a proper name, so we try to avoid the definite article:

- We refer to the product as ~~the~~ “DITA Open Toolkit” where the full name is justified.
- The same logic applies to the abbreviation: ~~the~~ “DITA-OT”.

The abbreviation for DITA Open Toolkit is hyphenated: **DITA-OT**. ⚠️ _Don't write “DITA OT” (with a space)._

To make text easier to read and avoid awkward repetitions of the full product name and/or abbreviation, we sometimes use generic references to “the toolkit” when the context is established.

The options for the DITA-OT transformations are called _“parameters”_, not properties or arguments.

In earlier toolkit releases, the full distribution package was called the _“full-easy-install package”_. Recent toolkit releases provide a single distribution package, with a `.zip` compressed version for both UNIX-based operating systems and Windows.

> Download the distribution package for your operating system from the project website at www.dita-ot.org.

DITA-OT output formats are called _“transformation types”_. Avoid abbreviating to “transtype” or “transform type” unless explicitly referring to elements or attributes by name:

> The `<transtype>` element defines an output format _(transformation type)_.

## Tagging

### DITA-OT parameters

- Use `<parmname>` for the name of the parameter (and for DITA-OT extension points).
- Use `<option>` for the permissible values for the parameter.
- Use `<option>` for transformation types (output formats), as these are options passed to the `transtype`/`--format` parameter.

For example:

```xml
<cmdname>dita</cmdname> <parmname>--input</parmname>=<filepath>sequence.ditamap</filepath> \
                        <parmname>--format</parmname>=<option>html5</option>
```

### Plug-ins

Use `<codeph>` or `<filepath>` for plug-in names. Rendering of both tags is currently identical in the distribution documentation output formats.

(Use `<filepath>` in cases where the plug-in _folder_ is meant.)

### Ant targets

Use `<codeph>` for Ant target names _(as in processing modules topics)_.

### (Pre)processing modules/steps

Use `<codeph>`.

### DITA-OT error messages

Use `<msgnum>`.

## Style guidelines

Use US English and the _IBM Style Guide_.

## Information architecture

### Indexing

Do not index container topics.

[1]: http://www.dita-ot.org/dev/
[2]: http://www.oxygenxml.com/
[3]: http://editorconfig.org/

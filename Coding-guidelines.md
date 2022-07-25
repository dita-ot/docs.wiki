Please follow these guidelines when contributing changes to the [DITA Open Toolkit docs][1].

<!-- MarkdownTOC -->

- [Coding conventions](#coding-conventions)
  - [Enforcing consistent formatting](#enforcing-consistent-formatting)
- [Terminology](#terminology)
- [Tagging](#tagging)
  - [DITA-OT parameters](#dita-ot-parameters)
  - [Plug-ins](#plug-ins)
  - [Ant targets](#ant-targets)
  - [\(Pre\)processing modules/steps](#preprocessing-modulessteps)
  - [DITA-OT error messages](#dita-ot-error-messages)
  - [Multi-platform tabs](#multi-platform-tabs)
  - [Avoid unnecessary markup](#avoid-unnecessary-markup)
- [Style guidelines](#style-guidelines)
- [Information architecture](#information-architecture)
  - [Indexing](#indexing)

<!-- /MarkdownTOC -->

## Coding conventions

- **Use soft-tabs _(spaces)_ with a two-space indent.**  
   _(They're the only way to guarantee code renders the same in any environment.)_
- Nested elements should be indented once _(two spaces)_.
- Keep lines fewer than 120 characters.  
   _(This prevents horizontal scrolling in GitHub edit & unified diff views.)_
- Use UTF-8 encoding.
- Trim trailing white space on save.
- End each file with a blank newline.

### Enforcing consistent formatting

Most of these preferences are defined in the [oXygen][2] project file and an `.editorconfig` file, so if you use oXygen to edit the docs or a tool that supports the [EditorConfig][3] convention, your editor should do the right thing.

We enforce these conventions with automated checks on pull requests, and provide [formatting tools][4] to apply these guidelines to the changes in each commit.

## Terminology

We consider “DITA Open Toolkit” a proper name, so we try to avoid the definite article:

- We refer to the product as ~~the~~ _“DITA Open Toolkit”_ where the full name is justified.
- The same logic applies to the abbreviation: ~~the~~ _“DITA-OT”_.
  - The abbreviation for DITA Open Toolkit is _always_ hyphenated: **DITA-OT**.
    ⚠️ Don't write _“DITA OT”_ (with a space).
- To make text easier to read and avoid awkward repetitions of the full product name and/or abbreviation,  
  we sometimes use generic references to “the toolkit” when the context is established.
- We use _“DITA Open Toolkit project”_ as a collective noun for the team of developers and maintainers.

The options for the DITA-OT transformations are called _“parameters”_, not properties or arguments.

In earlier toolkit releases, the full distribution package was called the _“full-easy-install package”_. Recent toolkit releases provide a single distribution package, with a `.zip` compressed version for both UNIX-based operating systems and Windows.

> Download the distribution package for your operating system from the project website at www.dita-ot.org.

DITA-OT output formats are called _“transformation types”_. Avoid abbreviating to “transtype” or “transform type” unless explicitly referring to elements or attributes by name:

> The `<transtype>` element defines an output format _(transformation type)_.

The documentation hyphenates "plug-ins" except when referring to the `<plugin>` element or otherwise mirroring a non-hyphenated spelling, such as "Plugins" in the the DITA-OT website menu.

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

Use only ASCII characters in error message copy because consoles displaying log messages may not support full Unicode.

### Multi-platform tabs

To enable multi-platform tabs in site output, add the `multi-platform` class to the `@outputclass` attribute value. The following cases are supported:

- `<choicetable>` where `<chrow>` elements have the `@platform` attribute.  
  The contents of the `<choption>` element is used as the tab text and `<chdesc>` as tab contents.
- `<steps>` where `<step>` elements have the `@platform` attribute.  
  Tabs will wrap the whole step sequence.
- `<codeblock>` with the `syntax-bash` class.  
  Directory separators in nested `<filename>` elements, multi-line command delimiters, and prompt characters are dynamically rewritten to match the platform.

### Avoid unnecessary markup

- Don't litter the source files with generated IDs
  - If your editor automatically generates ID values for elements, remove them before committing.
  - If you need to link to an element, choose an ID value that reflects the contents.
  This helps to keep code readable and makes links more understandable.
- Avoid block elements within list items unless the item contains more than one idea

## Style guidelines

Use US English and [_The IBM Style Guide: Conventions for Writers and Editors_][5].

For additional recommendations on syntax and markup conventions, see  
[_The DITA Style Guide: Best Practices for Authors_][6].

## Information architecture

### Indexing

This project uses the recommendations in "Chapter 10: Indexes" from _The IBM Style Guide_. The recommendations and any deviations are summarized here.

#### What to index

When creating or editing content, consider indexing:

1. Any titles (topic, table, section, etc.)
1. Any parameter, argument, option, or property
1. Any extension point
1. Any troubleshooting information, including error messages
1. Any plug-in
1. Any of these DITA elements:
   1. `<parmname>`
   1. `<xmlelement>`
   1. `<xmlatt>`
   1. `<filepath>`
   1. `<codeph>`
1. Any third-party tool (Saxon, Apache FOP, etc.)
1. Any deprecated feature
1. Any note, tip, caution, warning, etc.

#### Where to place `<indexterm>`

In short topics, place index terms in the `<prolog>` element. In longer topics, use inline entries to direct the reader to
the terms' usage. For more details, [Placement of `<indexterm>` affects findability](#Placement-of-indexterm-affects-findability).

<!-- A decision tree/flowchart would be helpful here. -->

1. Is there a `<section>` in the topic?
   1. If yes, then put the `<indexterm>` below the `<title>`.
   1. If not, then place the `<indexterm>` in `<prolog>`.
1. Is there a table or any list element?
   1. If yes, the put the `<indexterm>` inline  
      _(unless the table or list is short — fewer than five rows/items)_.
   2. If not, then place the `<indexterm>` in `<prolog>`.
1. Is the content in a warehouse topic of any sort?
   1. If yes, then put the `<indexterm>` inline in the warehouse topic.
   2. If not, then place the `<indexterm>` in the `<prolog>` of the destination topic. Do not put `<indexterm>` in the `<prolog>` of a warehouse topic. It will never be part of the finished output since warehouse topics have their processing-role set to resource-only.
1. Is the content part of conref-push?
   1. If yes, then put the `<indexterm>` inline with the source content of the conref-push. Some conref-push for “empty” elements will now have `<indexterm>` as the sole push content.
   2. If not, then place the `<indexterm>` in `<prolog>`.

#### Writing `<indexterm>` content

1. Use inline markup. For example, if something is `<parmname>` in the content, it should also be `<parmname>` inside `<indexterm>` (e.g., `<indexterm><parmname>dita.temp.dir</parmname></indexterm>`).
1. Use lowercase unless it's a proper noun or trademark.
1. Top-level entries should primarily be nouns and are always plural, unless the topic itself is singular (i.e., _installation_ not _installing_; _parameters_ not _parameter_).
1. Second-level entries may take the form of gerunds or end with a preposition. Be as concise and descriptive as possible.
1. Avoid third-level as much as possible.
1. Do not create fourth-level entries.
1. Use `@start` and `@end` to create index ranges.
1. Create nested entries for any item in the index with six or more locators.

#### Placement of `<indexterm>` affects findability

<!-- Placement is still under discussion and subject to change. -->

The default recommendation for most DITA topics is to place `<indexterm>` in the `<prolog>`. This generally good advice can lead to a findability issue. If the `<indexterm>` is in the `<prolog>`, the locator page number will be for a page number where the `<title>` for that topic is found. For short topics this is usually not a problem, although it can be. For long topics that span two or more pages this is a problem. It is a problem because people will use the page number to turn or click to that page. Then they begin scanning the page looking for the term from the index. For long topics where the `<indexterm>` is in the prolog the term may be two or more pages away. Users should not need to understand how the index was created and generated to know that they might need to read the entire topic to find what they’re looking for. Compounding the issue is the use of `<section>` elements whose `<title>` element is styled such that one stops reading thinking it must be a new topic or that the section belongs to the `<title>` above. This is made even worse by topics with numerous sections. By not finding the term or concept on the page from the index the trust in the index is reduced. If this happens more than a couple of times the index will be deemed worthless and not used.

Do not index container topics.

[1]: http://www.dita-ot.org/dev/
[2]: http://www.oxygenxml.com/
[3]: http://editorconfig.org/
[4]: https://github.com/dita-ot/docs#installing-formatting-tools
[5]: https://www.pearson.com/store/p/ibm-style-guide-the-conventions-for-writers-and-editors/P100001360354/9780132101301
[6]: https://www.oxygenxml.com/dita/styleguide/webhelp-feedback/

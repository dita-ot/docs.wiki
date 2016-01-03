## Terminology
The abbreviation for DITA Open Toolkit is _“DITA-OT”_, not DITA OT.

The options for the DITA-OT transformations are called _“parameters”_, not properties or arguments.

In earlier toolkit releases, the full distribution package was called the _“full-easy-install package”_. Recent toolkit releases provide a single distribution package, with a `.tar.gz` compressed version for UNIX-based operating systems and a `.zip` package for Windows.

> Download the distribution package for your operating system from the project website at www.dita-ot.org.

DITA-OT output formats are called _“transformation types”_. Avoid abbreviating to “transtype” or “transform type” unless explicitly referring to elements or attributes by name:

> The `<transtype>` element defines an output format _(transformation type)_.

## Tagging

### DITA-OT parameters

Use `<parmname>` for the name of the parameter. 

Use `<option>` for the permissable values for the parameter.

### Transformation types (output formats)

Use `<option>` for transformation types, as these are options passed to the `transtype` parameter.

### Ant targets

Use `<codeph>` for Ant target names _(as in processing modules topics)_.

### (Pre)processing modules/steps

Use `<codeph>`.

### DITA-OT error messages

Use `<msgnum>`.

## Style guidelines

Use the _IBM Style Guide_.

## Information architecture

### Indexing

Do not index container topics.


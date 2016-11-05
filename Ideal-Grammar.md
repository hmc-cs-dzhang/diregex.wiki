_This page contains my ideal grammar, corresponding to my [[ideal syntax|ideal-syntax]]_

This is just the grammar for the matching and extracting of dirs/files.
Operations with the files (e.g. mv, cp) are not yet supported.

```
<program> : <tree-pattern>

<tree-pattern> : <item> <relation>
               | <item>

<relation> : <relation-op> <tree-pattern>
           | (<relation> & <relation>)
           | (<relation> | <relation>)
Note: make unambiguous and encode precedence

<relation-op> : / | // | /<n>/ | ~

<item> : <descriptor>
       | <descriptor> = <capture-var>
       | $<capture-var>

<descriptor> : <regex-pattern>
             | <attribute>(<regex-pattern>)

<attribute> : file | dir | recursive-dir | (custom attribute?)

<regex-pattern> : normal regex patterns
                | _

<capture-var> : [A-z][A-z0-9_]*
```

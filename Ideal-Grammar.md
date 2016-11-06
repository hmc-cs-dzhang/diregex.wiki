_This page contains my ideal grammar, corresponding to my [[ideal syntax|ideal-syntax]]_

This is just the grammar for the matching and extracting of dirs/files.
Operations with the files (e.g. mv, cp) are not yet supported.
I am hesitant about this grammar because it doesn't directly
reflect the directory structure.  For example,
`foo1 (//bar & ~foo2)` is meant to suggest foo1 and foo2 are on the
same level.  But they're not.


```
<program> : <tree-pattern>

<tree-pattern> : <item> <relation>
               | <item>

<relation> : <relation-op> <tree-pattern>
           | (<relation> & <relation>)
           | (<relation> | <relation>)
Note: make unambiguous and encode precedence

<relation-op> : / | // | /<n>/ | ~
-- child, descendent-or-self, nth descendent, sibling

<item> : <descriptor>
       | <descriptor> = <var>

<descriptor> : <regex-pattern>
             | <attribute>(<regex-pattern>)

<attribute> : file | dir | recursive-dir | (custom attribute?)

<regex-pattern> : normal regex pattern
                | normal regex pattern =<var>
                | $<var>

<capture-var> : [A-z][A-z0-9_]*
```

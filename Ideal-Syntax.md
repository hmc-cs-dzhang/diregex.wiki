_This page contains my present ideal syntax for Diregex (subject to  change)_

## Syntax for _Matching_ Trees

Here are examples of the syntax, using the following directory structure:
(Imagine the current directory is `top`)

```
top
 |---foo
 |    |---bar1.txt
 |    |---bar2.txt
 |    |---bar3 (empty directory)
 |
 |---bendy
 |    |---flexy
 |    |    |---springy.txt

```
#### Pattern 1:

Matches every `bar` (i.e. any bar that is a descendant-or-self of root of top)
`top/**/bar*`

#### Pattern 2:

Matches a descendant of top, if it contains a text file
`top/**/*=var/*.txt`
#### Pattern 3:

Matches every child of `foo`, where `foo` is a sibling of `bendy`
`(foo/*=var, bendy)`

#### Pattern 4:

Capturing the foo and bendy folders, where foo and bendy are siblings
`top/(foo=var1, bendy=var2)`

#### Pattern 5:

Matches mydir if it has descendants bar1 and bar2 that are siblings
`*=mydir/**/(bar1, bar2)`

#### Pattern 6:

Matches mydir if it has descendants foo and and flexy, not necessarily siblings
`*=mydir/(**/foo, **/flexy)`

#### Pattern 7:

Matches mydir if it is the ancestor of bar and the sibling of something
that is the ancestor of springy.  Also extracts the sibling.
`(*=mydir/**/bar, *=sib/**/springy)`

#### Pattern 8:

Rename all .h's to .hpp's
`<*>.h=file`
`mv {file} \1.hpp`

(Experimental syntax)
`<*>.h=file`
`{file=\1.hpp}`

#### Pattern 9:

Move anything that has "test" to a new test folder
```
mkdir test -> not part of my language :)
src/*test*=testfile
mv {testfile} test
```
(experimental syntax)
```
mkdir test
src/*test*=^testfile
test/{testfile}
```

#### Pattern 10:

Given `*` and `*_test`, move them to their own folder
```
(src/<*>.cpp=foo, test/\1_test.cpp=foo_test)
mkdir \1
mv {foo} {foo_test} \1
```
(experimental syntax)
```
(src/<pat:*>.cpp=foo, test/\pat_test.cpp=foo_test)
<pat>/({foo}, {foo_test})
```

## Syntax for _Specifying_ Trees

`src/(foo, bar)`

will make
```
src
    foo
    bar
```

`project/(main/(header, src), test)`

will make

```
project
    main
        header
        src
    test

```

## Src and Dest trees

#### Example 1:
```
match (src/srcfile=<pat:*>.cpp, test/testfile=<\pat>_test.cpp)
dest <\pat>/({srcfile}, {testfile})
```
or
```
srcfile = <pat=*>.cpp
testfile = <\pat>_test.cpp
match (src/{srcfile}, test/{testfile})
dest <\pat>/({srcfile}, {testfile})
```
converts
```
src
    foo.cpp
    bar.cpp
test
    foo_test.cpp
    bar_test.cpp
```
to
```
src
test
foo
    foo.cpp
    foo_test.cpp
bar
    bar.cpp
    bar_test.cpp
```

#### Example 2:
```
siblings = (srcfile=<pat=*>.cpp, testfile=<\pat>_test.cpp)
match foo/{siblings}
dest (src/{srcfile}, test/{testfile})
```
should move
```
foo
    hi.cpp
    hi_test.cpp
    hey.cpp
    hey_test.cpp
```
to
```
src
    hi.cpp
    hey.cpp
test
    hi_test.cpp
    hey_test.cpp
```

##Notes

Currently, I am only considering syntaxes that match and capture files.  If I
have time, I will implement performing operations (moving, copying) on those
matches.

One issue I am facing is creating a syntax that is both readable and concise.
Currently, I have two ideas: using a linear sequence of characters or a tree
structure.  The first involves converting the input into a linear sequence of
characters, as is done with normal regular expressions and Stanford's NLP tool
Tregex.  However, this syntax can get overwhelming, as you can see in this
(albeit complicated) example:
```
@SBAR < /^WH.*-([0-9]+)$/#1%index << (__=empty < (/^-NONE-/ < /^\*T\*-([0-9]+)$/#1%index))
```
(On their website, "will match only such that the WH- node under the SBAR is
coindexed with the trace node that gets the name empty.").

In addition, XPATH (used for selecting nodes in an HTML document, also in a tree
format), uses a smaller, more relevant subset of commands.  In particular, `//`
represents "descendant-or-self", `..` is parent, "child" is implied, and all
other commands (sibling, ancestor, etc) must be specified with a word descriptor.

Another option would be to use a tree-structure.  This would allow the user to
type the directory system in a more intuitive way, and groupings could be
specified by newlines instead of annoying parenthesis.  However, I intend for
this to be a command-line tool, so enforcing newlines might be unwise.

Here are examples of the tree syntax, for the corresponding examples above
Pattern 1:
```
top
  -> bar*
```

Pattern 2:
```
top
  -> _ = var
    *.txt
```

Pattern 3:
```
_
  foo
    _ = var
  bendy
```

Pattern 4:
```
top
  foo = var1
  bar = var2
```


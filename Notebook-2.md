# Design notebook entry

## Last week's critique

Last week's critique helped direct my focus for this week.  In the previous
week, most of my efforts were spent developing the grammar and experimenting
with a couple of different syntaxes.  In addition, I spent lots of time looking
up different libraries to find the best way to lex and parse in Python 3.  All
this work was necessary, but I was getting bogged down in the details, perhaps
being too careful to figure things out in the abstract and putting less
attention to actually implementing the language.  In last week's critique,
Matthew affirmed that my IR is sufficient, at least for a start, and that I
should get going on the semantics.  That way, I will have a more concrete idea
of what is possible, and that will allow me to make changes in the language if I
feel necessary.

Also, in class, Matthew and Sophia both seemed to agree that one of the syntaxes
was much clearer than the other, so I was able to move forwarding implementing
the updating syntaxes and creating a more analogous IR.

## Description

After Matthew and Sophia verified my syntax, I rewrote of my intermediate
representation.  In hindsight, my previous IR was pretty confusing, since it
mimicked the syntax, which in some cases involved putting children and sibling
nodes on the same level.  I am much happier with the current syntax and IR,
since I think they are quite simple but expandable.  I then wrote a few tests
for my lexer and parser in the `test` folder.  The lexer tests insured that I
was obtaining the expected sequence of tokens, and the parser tests checked that
the IR was expected.  This involved learning the Python testing framework
nosetests.

I then began working on the semantics.  My only experience writing interpreters
has been in Haskell and Scala, and both languages allow you to use pattern
matching and case classes/datatypes to make interpreting relatively simple.
There is no such thing in Python, so I using the visitor pattern.  It is taking
time to get use to, but I have hopes that it won't be too much more complicated.
So far, I have only implemented the semantics to match a single regular
expression against a directory.  I'm still working on it tonight, and I hope to
match children soon.  I also want to match languages lists of tree-patterns
soon, as those one of the key parts that makes my language distinct from
`find`.

**UPDATE:** I just figured out how to implement lists, so now you can do a
pattern like `match('"parent"/("ch[a-z0-9]*"=c1, "[a-z0-9]*"=c2)')` (see
proto.py).  I also changed it to display the whole pathname.

## Questions

One question I have is how to distinguish tokens.  I have two different types of
tokens: regex patterns (REGEX) and variable names (VAR).  Currently, I have
regex patterns surrounded by quotes, but that seems verbose.  To match a long
path, you would need something like "parent"/"child"=var/"grandchild".  Using
the grammar, it should be able to distinguish between the two without the
quotes, because variables will only come after the equal sign.  I am unsure how
to take this into account.  I could incorporate state in my lexer, which PLY
does support, typically for more complicated situations.  I could tokenize
everything as a REGEX, but that will allow my variable names to have characters
like `[` or `*`.  I could also just say in my grammar that a directory is either
a VAR or a REGEX, but this would involve checking everything twice (I think I'm
currently leaning towards this direction).

For the matching phase, I am also unsure how to return the information.  I can
imagine a few possibilities.  Consider the example `"[A-z]*"=var1/"[A-z]*=var2"`.
Matching this against the directory
```
parent
    childa
    childb
        kid
```
this could return: (just listing the sets of matches for each variable)
```
var1: {parent, childb}
var2: {childa, childb, kid}
```
or (every different set of matches)
```
{(var1: parent, var2: childa),
 (var1: parent, var2: childb),
 (var1: childb, var2: kid)}
```
or (only repeat variables when they change)
```
var1: parent
    var2: childa
    var2: childb
var1: childb
    var2: kid
```

They all have various pros and cons.  The first is definitely the most concise,
but you lose all information about the relationships.  Still, if you only wanted
to, say, open all matches of var2, this would be sufficient.  The second carries
absolutely no risk of losing information, but might be unnecessarily repetitive
(`parent` is listed twice).  The third is a balance of the first two (more
concise, preserves relational data), but it might be harder to parse or work
with.  What do you think?

This week, I've probably spent about 6 hours on the assignment, but I will
continue working on it tonight.

# Project plan

## Language evaluation

I will know that my language has accomplished its primary goal when you can
search for a pattern in a directory, and it returns results in a reasonable
amount of time.  I will know that my design is effective if, from someone with
minimal experience, it seems intuitive.  Moreover, it should also involve as
little syntax overhead as possible.  I will know that my language is implemented
correctly if it can return useful results in a relatively short amount of time.
My biggest concern is if you are searching a large file system and include a
pattern that contains lots of variables.  This could lead to high polynomial run
times.  Hopefully, with a small enough tree and a reasonable search, this
program could yield useful results.  In addition, my implementation will be of
the highest quality if it is easy to choose a different syntax while maintaining
the same internal representation.  This could be useful if I decided to
completely switch syntaxes to, for example, make it more intuitive.

## Implementation plan

As of now, I think the host language will be Python 3.  Python is widely used,
it includes extensive libraries for navigating through files, and it is capable
of parsing strings.  Moreover, it is a language I am slightly familiar with, but
would like to become much more experienced with.  Unless I run into trouble with
Python 3, I expect finding the host language will not be time-consuming.

I expect implementing the semantics will be the most challenging part.  I will
have to develop an algorithm to efficiently search through a tree and determine
a match based on the relational nodes.  Having effective and efficient semantics
is crucial to the project, so I intend to spend at least two weeks on this.  In
two weeks time, I hope to have a working algorithm that can match variables in a
directory with sibling and children relations.  This will also involve storing
the pattern with an easy-to-work-with representation.

I hope to spend the next week working on the syntax and parser.  Therefore, in
three weeks time, I hope to have a minimum viable product that can parse a
string into a pattern and return matching directories.  I will definitely want
to create tests as I develop the language.  At this point, it might be useful to
explore how the language works on different operating systems, since they might
structure their files differently.

I would spend the next week expanding the syntax to allow users to make more
powerful searches, like descendant or ancestor, or searching in files
(depending on which I find most important).  If I am still on schedule at this
point, I will look into adding commands like `cp` or `mv`, much like how find as
the `--exec` option.

## Contingency plan

One potential obstacle is navigating through files on different operating
systems.  My goal is for this language to be as flexible as possible, but I have
had no prior experience with this, so I'm not sure whether a program on my
computer would necessarily work in a different setting.  Hopefully, I could test
on different operating systems (I can run Windows and Linux),  but if it becomes
too troublesome, I may only choose to support one.  Likewise, I am not sure
which files I will be able to parse to match patterns.

One other issue could be the syntax.  I had initially intended to use syntax
similar to Stanford's Tregex, which involves placing the characters in a linear
sequence with different symbols representing "sibling", "parent", etc.  However,
during peer reviews, the consensus seemed to be that this syntax was unreadable,
and could get out of hand very quickly.  I currently have no clear idea of what
the syntax should look like.  I hope to make any obstacles with the syntax as
small as possible by separating the internal representation from the syntax,
allowing me to change the parser easily.

# Design notebook entry

## Last week's critique

I gained lots of helpful insight from my critique group last week which directly
contributed to my work this weekend.  One issue I was struggling with was
determining the syntax.  I was debating between two syntaxes: one with a linear
sequence of characters, as is common in similar DSLs, and one that enforces
newlines so that the expressions look more like the trees they are representing.
My critique group further discussed the pros and cons of each approach, which
helped me make my decision.  I chose to go for the linear sequence of characters
because

1. It is more similar to existing DSLs, so easier to learn
2. The patterns haven't been getting too complicated
3. It can extend to a command-line tool more easily
4. It gives the option of using newlines

My critique group also convinced me to pay more attention to the syntax and
parsing, since actually expressing programs could effect my intermediate
representation.  My original plan was to start with the matching algorithm
(semantics), since that was what I was most interested in, and then move to the
intermediate representation.  However, I realized with the help of my critique
group that in order to create the semantics, I would need a consistent
representation of a tree as input, so I would have to first create some form of
intermediate representation.  This led me to start by making a [[grammar|Ideal-Grammar]],
and then develop an intermediate representation.

Also, my critique group helped persuade me that this language would in fact be
useful, and suggested some other use cases and domain users.

## Description

My most important design decision was probably about the syntax (see above).  I
still have many choices to make in this regard, but I am happy to have made a
decision, and hopefully I will be able to go back later.

I decided to make Python 3 my host language for a variety of reasons listed in
[[here|Design-and-Implementation]].  I have little experience with Python, so I
spent much longer than expected refreshing my memory on the syntax and style.
In addition, we spent only learned Parsing techniques in Haskell and Scala, so I
had to learn the best tools for Python.  After a while, I came across PLY
(Python Lexer and Yacc), which is exactly what I needed: it makes the process of
tokenizing and parsing much simpler, since it reads the grammar as a string.  In
addition, I found a [beginner's tutorial](https://ruslanspivak.com/lsbasi-part9/)
for creating a Pascal interpreter in Python.  I used many of the techniques in
this tutorial and in the PLY docs to create a Lexer and a Parser for a subset of
my grammar.  For next week, I need to complete the grammar and thoroughly test
it.

## Questions

My most pressing issue it about the design.  I was struggling with understanding
PLY and the systems aspect, but now I have a working sample of PLY and have
delayed the systems aspect until later.  Specifically, as I was writing my
internal representation that it certain cases, it felt unnatural, and this was
due to some questionable syntax choices.  For example, suppose you want to match
a directory "foo" that is the parent of "bar" and the sibling of "wuzzle".  My
current syntax is `foo(/bar & ~wuzzle)`, (the `/` represents "parent of", the
`~` represents "sibling of").  However, from the outside it looks like foo is
the parent of both, since bar and wuzzle are on the same level.  One alternative
would be to enforce `_/(foo/bar, wuzzle),`, where you list the sibling
directories on the same level.  This seems more natural, and removes syntax.
However, I opted away from this because with this syntax, there is no natural
way that I could think of to say "foo is the parent of bar OR the sibling of
wuzzle".  You would have to create two completely distinct patterns, which could
create unforeseen complications.  On the other hand, I'm not sure how much a
pattern like this would could up, so it might not be worth complicating the
syntax for this one edge case.  I'm curious to how others evaluate these
benefits and trade-offs.

All in all, I probably spend about 8 hours on this project.  I spent most of
class time playing around with `os.walk` to get a sense of how to navigate the
directories with python.  I then put lots of thought into creating an ideal
grammar and syntax (also on the wiki).  Finally, the majority of the time was
researching about parsing, lexing ,and ways to store internal representations in
Python 3.

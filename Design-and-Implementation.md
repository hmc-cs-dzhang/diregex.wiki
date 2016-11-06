# Language design and implementation overview

## Language design

To write programs with this language, a user simply writes the diregex syntax
in a file and runs the program (e.g. on the command line).  Currently, I don't
imagine the language being interactive, though if I have time, I could add
interactive features.  For example, the program could return a match, ask the
user what they want to do with the file/directory, and then continue looking
for matches.  In addition, I hope to allow the diregex syntax to be used on the
command line directly, which would mean the user wouldn't need to make a
separate file just for a simple tree pattern.  I was originally deciding
whether to enforce newlines in the syntax to make the trees look more readable,
but to allow a command line option, I decided to stick with the linear syntax.

The overarching computation that my program performs is scanning through a file
system to return matches specified by a user pattern.  I do not think this
computation cleanly falls under a specific computation model (data,
interpretation, decision table, production rule, state machine, dependence
graph, or constraint satisfaction).  In some ways, my program is similar to a
dependence graph, since it is involved in analyzing a partially ordered graph
(in this case, a directory tree).  One could also argue that the computational
model is constraint satisfaction, since the user provides certain constraints
of a tree pattern that the program must satisfy.  The least I can say is that
my program has the same computational model as normal regex.

My data structure contains no "data structures" in the traditional sense.
There is no way to "create" an object and then manipulate the data.  I intend
for the user to be able to specify something as a file or a directory, just to
allow the user to narrow the search.  If I extend the language to allow
operations, then I might check to see if, for example, a user is treating a
file as a directory.

This language has very little in the way of control structures.  At first, the
language will be just a single expression, with the only option being matching.
Later on, the language might become imperative, as it will follow the user's
commands one-by-one.

The program requires an input expression to match against.  Then, the program
outputs a list of all the directories that matched with variables.  If it
couldn't find any matches, it will output "no matches found".

There are many different types of errors that can occur.  First, a syntax error
can occur.  These will be easy to catch, and hopefully they will be
communicated to the user with a useful error message.  There could be other
errors as well: if a user tries to capture the different expressions with the
same variable names, then the program won't be able to differentiate between
them.  Once the algorithm starts running, there are more complicated errors
that could arise.  The program might not have access to certain directories,
or might not be able to open a file.  In both cases, the program can output
a message like "cannot open directory <dirname>", and then proceed (this is
what `find` does).  In addition, some directories have "symbolic links", though
I have never encountered them.  These symbolic links could cause the tree to
contain a cycle, which could lead to an infinite loop.  bash's `find` handles
this by allowing the user to add an option to ignore symbolic links, and warns
them that following such links could lead to infinite recursion.  It also has a
maxdepth option, that I might include.

Right now, I don't provide any tool support (e.g. error-checking, development
environments), and I don't plan to unless I finish everything else and still
have enough time.

There are no languages that I found directly in this domain.  However, XPATH and
Tregex both involve matching patterns against trees.  My language will be much
smaller than either of these, since the domain of directories seems more limited
than the domain of parsed natural language trees, which is what Tregex uses.  In
Tregex, there are many symbols indicating the immediate left sibling, a distance
right sibling, an ancestor, etc, many of which I will not need for the purposes
of a file system.  I adopted a similar syntax to XPATH and Tregex, but my hope
is that the syntax will never get too formidable since the expressions
themselves might not be as complicated as in these other languages.


## Example computations

Many examples of sample computations can be found in [[Ideal Syntax |Ideal-Syntax.md]]
Here is one additional example:
```_=mydir/(([A-z-]=fname).cpp ~ ($fname).hpp)```
Should return a directory mydir that contains a foo.cpp and foo.hpp (or any
other set of .cpp and .hpp files with the same names).  I am still working on
syntax for this, since the two `=` have different meanings, which is confusing.

## Language implementation

I have decided to use an external DSL.  The primary motivation was that when we
implemented regular expressions as an internal DSL in Scala, there was lots of
extra syntax that we had to include, including quotes and parentheses.  I much
prefer other external implementations of regex.  An external DSL will also be
easier to implement, since I will be able to parse the file into an abstract
syntax without having to worry about implicit conversions, which proved
challenging in Piconot.

I chose to implement my DSL in Python 3 for a few reasons.  First of all,
Python is known to have good libraries for navigating through directories,
including an `os.walk` method that traverse a file system.  Also, Python is
free and commonly used on all operating systems--at one point I was considering
bash, but that would have made this language much less extensible.  Also, Python
is so widely used that there exist tools for the other tasks involved, like
parsing and creating the intermediate representation.  Also, I chose Python
because I am marginally familiar with it from introduction CS courses, but I
hope to become more experienced through this project.

I have made some syntax decisions recently, especially the choice to use a
linear sequence of characters instead of trees on newlines.  My thought process
was described in [[Ideal Syntax|Ideal-Syntax.md]].

I plan on using a similar architecture to what we have done in passed
assignments.  I will have separate files for the parser, the intermediate
representation, and the semantics.  Each element of the intermediate
representation will be an abstract class, with base classes that mimic Scala's
case classes.  I also planning on having a test folder, which contains tests for
the parser and the semantics.  To test the semantics, I will have to create a
mock directory system to perform the tests on.

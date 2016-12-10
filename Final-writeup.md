### Final Writeup

Diregex allows to common directory operations such as finding and moving files
by expressing the before and after tree structures.  Currently, programmers can
use tools like `find` with the `exec` to locate files and perform operations.
However, these tools have limitations.  For example, you cannot perform matches
based on sibling and child directories.  In addition, the resulting commands to
obtain the desired directory structure are often unintuitive, and it would be
much more natural to simply describe the tree.  One could write a bash script,
but such scripts can become complicated, since they were not intended
specifically for this purpose.  In addition, you still face the same gap between
the programmer's intentions and the syntax they use.  My language serves bridge
this gap, allowing programmers to specify "match" trees or lists of patterns,
and convert them into resulting "destination" trees.  Also, my language is
intended to be easy to use, since many of the features are inherited from
globs.

The programs in my language consist of some sort of matching pattern and a
resulting destination tree.  It is closest to a data interpreter, since the user
specifies two trees, and the program determines how to convert from one to the
other.  Currently, users must run the program from a file, though I would like
to add a command line option in the future.  There are two main constructs, a
match (which is either a `match` or a `matchname`) and a destination (written
with the keyword `dest`).  A match is specified by a tree-regular expression
pattern, using the syntax that I created based off of globs.  Users can write
patterns that specify sibling directories, children, arbitrary descendants, and
they can extract matching phrases from within those globs (see example programs
below).  The program will interpret this regular expression tree, and will
search the specified path to yield matches.  The user also specifies a
"destination tree", which uses a subset of the syntax allowable for matching
trees.  This destination tree specifies the desired file structure, and can
include variables from the matching phase.  The syntax for destination trees is
similar to that of matching trees, but is only a subset (for examples, users
cannot use the 'arbitrary descendant' token, and must include names instead of
globs).  Then, for each match in the matching tree, the program will generate a
corresponding destination tree until there are no more matches.

If the user wants to create many directories, but doesn't necessarily want them
to stem from an existing directory structure, they can use the `matchpat`
option.  In this case, the user specifies parameters paired with lists of values
they want to match them with.  An example might include `names = [Joe, Tim]`.
They still include a destination tree, but this time, the program will iterate
through all of these matches, each time creating a new tree.

The last option is just to create a destination tree without any matches or name
matches.  This could be a useful option since it still allows creators to view
the tree structure instead of using a less direct tree structure.  An example of
the syntax is (the newlines and indentation is optional):
```
dest top/(
        foo/,
        bar/
            bar_child.txt,
        baz.txt)
```
instead of the command-line alternative
```
mkdir top
cd top
mkdir foo
mkdir bar
touch bar/bar_child.txt
touch baz.txt
```
Because the match trees tend to get somewhat complicated, users can create
variables.  Then, in the match trees, they can perform matches with the
variables and use the results of these matches as variables in the destination
trees.

Finally, the user has the option to execute shell commands by starting a line
with `!`.  For example, if the user wanted to open many files, delete them, or
do any other operation, but still wanted to take advantage of the more specific
matcher, they could perform a match, and it would then loop through and perform
the commands escaped by a bang.  Users can refer back to variables and patterns
previously declared in the matching tree.

In my main program `diregex`, I catch all errors that could arise from different
parts of the language.  I then print the error message and call `sys.exit()`.
Throughout the program, I throw many different types of errors.  Such errors
include unnamed variables, unnamed patterns, and parse errors (unfortunately,
it was difficult to provide useful error messages with parser combinators).

There are three main data types in my languages.  The simplest one is a pattern.
 Patterns are created by with the syntax `<name=...>`, where `name` is the name
 of the pattern, and the dots are replaced by a glob.  Anywhere else in the
 program, you can refer back to a previously matched pattern with `<\name>`.
These patterns can be used as parts of directory names.  For example,
`<\pat>_test.cpp` would create `foo_test.cpp` in a destination tree if `pat` had
already been matched with `foo`.

My language also includes trees, which can be stored in variables.  An example
tree is `sample/(foo, bar)`, where `foo` and `bar` are subdirectories in
`sample`. In addition, these trees can use globs, like `sample/(f*, [ab]a*)`,
which would match with the same tree as above.  Users can also store different
parts of the tree.  Thus, `top = sample/(src=f*, [ab]a*)` stores the entire tree
pattern in `top`, and just the `f*` pattern in `sample`.  In this case, the tree
`new/{top}` is equivalent to `new/top=sample/(src=f*, [ab]a*)` whereas `new/{src}`
is equivalent to `new/src=f*`.

The last data type is a dirItem.  These are very similar to trees in that you
should think of them as holding the "directory object", as opposed to just a
string that matches a pattern.  These dirItems are created after a match
statement.  Here is an example:
```
match top = fo*/bottom = bar
dest ({top}, {bottom})
```
Look at the destination tree.  After the match has occurred, `{top}` refers back
to the specific file that `top` matches with in the previous phase, and same
applies with `bottom`.  Thus, the construction `{top}.cpp` doesn't make sense,
and throw an error, since `{top}` refers to a specific file, and not a name.  On
the other hand, `<\pat>.cpp` would make sense, if `pat` were a previously
defined pattern.

Unfortunately, my language does not provide any tool support yet.  I was a dry-
run option, which would allow users to preview the results of all the changes
before committing to them.   This is especially important, since the results of
errors could be result in files being deleted.  I haven't had time for this
feature, but I will implement it if I get a chance before the presentation.

As far as I know, there aren't any other DSLs in the domain of moving and
matching directory trees.  There are languages that include tree-regular
expression, like Tregex, used for matching on parsed language trees, and XPath,
used for matching nodes in XML files.  However, none of these relate to
directories.  In addition, they include more expressions than I thought
necessary, like "left-sibling" or "ancestor".  For moving files in repetitive
ways, most people use bash scripts.  While bash scripts are often very
effective, they are often less concise.  In addition, the syntax is less direct.
 However, bash scripts certainly have more options, particularly for commands
 outside of this domain.

#### Example programs

I included many sample programs in my test suite `test/main-test.py`.  Here, I
will show some simple examples, along with some of the tests from that file.

###### Example 1: Destination Tree

```
dest cs111/(homework/hw1/README.txt, reviews/)
```
would create the associated directory structure.  I would recommend using
white-space to make the program more readable:
```
dest cs111/(
        homework/
            hw1/
                README.txt,
        reviews/)
```
Note that files that items that end with a slash are empty directories, and
others (e.g. README.txt) create empty files.

###### Example 2: Parameterized Destination Tree

Suppose you had lots of classes and homeworks in the above example.  You could
create the pattern

```
matchname class = [cs111, cs131], hwNum = [0,1,2]
dest <\class>/(
        homework/hw<\hwNum>/README.txt,
        reviews/)
```

This would create the corresponding directory structure:

```
cs111
    homework
        hw0
            README.txt
        hw1
            README.txt
        hw2
            README.txt
    reviews/
cs131
    homework
        hw0
            README.txt
        hw1
            README.txt
        hw2
            README.txt
    reviews/
```

###### Example 3: A simple match to destination

So far, we have essentially only been writing scripts to create directory trees.
 Now, I will show an example for creating matches.

Suppose we create the following directory structure with my syntax (note that
we could have made this more concise with a parameterized tree pattern):

```
dest (src/(
        foo.cpp,
        bar.cpp),
      test/(
        foo_test.cpp,
        bar_test.cpp))
```
Now, imagine we want to reorganize this to create a new `foo` folder, which
contains `foo.cpp` and `foo_test.cpp`.  We can use the following program:
```
match (src/srcfile=<pat=*>.cpp,
       test/testfile=<\pat>_test.cpp)
dest <\pat>/({srcfile}, {testfile})
```

The `match` statements matches two directories, `src` and `test` that are
siblings of each other.  The `src` directory must contain a cpp file.  The name
of this cpp file is stored in the pattern variable `pat`.  Then, the `test`
directory must contain a corresponding test file with the same name, and _test
added to the end.  From the above tree, there will be two matches, one where
`pat = foo` and one where `pat = bar`.  In addition, we have stored the cpp in
the variable `srcfile` and the test file in a `testfile` variable.

We then create the target tree.  A new parent directory is created, referring
back to the same `pat` variable, and this directory contains the `srcfile` and
`testfile`.  The result is:

```
foo
    foo.cpp
    foo_test.cpp
bar
    bar.cpp
    bar_test.cpp
```
One other thing: if a file is moved, and as a result the parent directory is
empty, the the parent directory is deleted.  In most cases, you would want the
parent directory deleted (I haven't thought of any realistic counterexamples),
but in the future, I hope to make this an option controllable by the user.

Looking back, the match tree was a bit convoluted.  We can fix this by using
variables:

```
srcfile = <pat=*>.cpp
testfile = <\pat>_test.cpp

match (src/{srcfile}, test/{testfile})
dest <\pat>/({srcfile}, {testfile})
```

This pattern is exactly equivalent to the above pattern.  In fact, we can
introduce even more variables:
```
srcfile = <pat=*>.cpp
srcfolder = src/{srcfile}

testfile = <\pat>_test.cpp
testfolder = test/{testfile}

match ({srcfolder}, {testfolder})
dest <\pat>/({srcfile}, {testfile})
```

This will match the same tree as above.  However, we now have the option of
referring to the variables `srcfolder` and `testfolder` in the destination tree,
since we have named them.


###### Example 4: Shell Commands

You can also use shell commands.  Each time the program comes up with match, it
will execute the shell command with the new set of variables.  I would not
recommend using this feature for restructuring directories, since it is hard to
control exactly when the shell commands run.

Here is an example run on the following directory:
```
dest (foo/(
        foo_src.cpp,
        foo_test.cpp,
        delete.me),
      bar/(
        bar_src.cpp,
        bar_test.cpp,
        delete.me))
```

the program:
```
match */(code=*_src.cpp, test=*_test.cpp, rem=delete.me)
!rm {rem}
dest new_folder/({code}, {test})
```
will move the code to the new_folder, but it will also delete the file marked
`delete.me`.

###### Example 5: More pattern-matching features

So far we have only shown children and sibling patterns.  You also have the
option to specify descendants and other file attributes in a pattern.  Consider
the program:

```
match top/**/testfile=file:test_*
dest test/{testfile}
```
This pattern moves anything of the form test_* to a new test folder, no matter
how far down it is from the top directory.  Thus, it converts
```
top/(
    test_foo.cpp,
    bar/(bar.cpp, test_bar.cpp),
    testfolder/(
        test_3.cpp,
        test_4.cpp))
```
to
```
top/bar/bar.cpp,
test/(test_bar.cpp, test_foo.cpp, test_3.cpp, test_4.cpp)
```
Note that in the above pattern, the attribute `file` means that it only matches
with files.  It did not match with the directory `testfolder`.  However, after
the files were moved, testfolder became an empty directory, and so it was
deleted.  The corresponding attribute to test if its a directory is `dir`.

###### Example 6: A real example

Here is a question from [StackOverflow](http://stackoverflow.com/questions/34297712/move-files-to-different-directories-based-on-file-name-tokens):

>To another directory based on tokens in the file name. I have a bunch of files
named as such:
`red_office_mike_2015_montreal_546968.ext`
>or
`$color_location_name_year_city_numbers.extension`
>I would like the script to move the files to the following location:
`dir/work/$color/$name`

Here is how to solve this problem in my language:

```
match f=<color=*>_*_<name=*>_*_*_*.ext
dest dir/work/<\color>/<\name>/{f}
```

Here, the variable `f` refers to the file that we are moving, and the patterns
`color` and `name` have captured various parts the file.

---

I implemented my DSL in Python 3.  This was a suitable host language for many
reasons.  First of all, Python 3 is a very common language.  It is safe to
assume that many users would have Python installed, so there would not be much
overhead involved in downloading this language.  I also chose Python because of
its extensive libraries.  Python has the `os`, `sys`, and `shutil` modules which
have proved very useful for navigating through directories and performing
operations.  Moreover, I chose Python because I expected it to have extensive
parsing libraries.  In the end, I learned that Scala or Haskell probably would
have better parsers, especially since I switched from parser generators from
parser combinators, but I still managed.  Although this was not an original
motivation for choosing my host language, Python generators were extremely
useful for situations with multiple matches.  With these generators, I could
yield a match, pause, and then continue yielding more matches.  This would have
been significantly more difficult in other languages.  My language is an
external DSL.  I feel like this is the right decision because it saves the user
from needing unnecessary tokens, like quotes to denote strings or globs.  An
external DSL also gave me more freedom to arrange the syntax to look like a
tree.

My code is structured as follows: I have a `src` and `test` file.  The `src`
file has folders for `parser`, `ir`, and `semantics`.  My parser folder contains
many different files for parsing the different kinds of statements.  I used an
implementation of Haskell's Parsec library in Python.  One challenge I faced was
that many the source and destination had very similar, but not identical syntax.
For example, you couldn't use the `**` pattern in a destination, since that
represents an arbitrary number of descendants.  I first thought about having
just one parser, and maintaining different states which knew to error under
certain situation.  This soon become very complicated, so I instead created a
whole new parser for the match and dest trees.  To be consistent, I just made
different parsers for each different type of statement, and the file `parser.py`
calls each of them.

These parser combinators built up the intermediate representation, which can be
seen in `ir/ir.py`.  In summary, statements can be an assignment, match,
matchname, dest, or shell command.  Each of these statements are subclasses of
the type Node.  Shell commands are the easiest, they just contain a string
with the command to be executed on the command line.  `matchnames` Have a list
of `params`, where each param contains a name, and the list of items it should
be matched with.  Then, assignments, matches, and dests all have similar
representations.  They consist of various types of TreePatterns.  These tree
patterns all have other tree patterns or DirGlobs as children (a dest statement
instead has a DirName, since you wouldn't want to store a glob in the
destination tree).  In addition, the tree patterns have an optional `var`
parameter, in case the pattern is stored in some variable.

Finally, the abstract syntax tree is passed of the semantics.  I have several
different interpreters, which each interpret different types of statements
(sometimes more than one interpreter per type of statement).  Each interpreter
uses the visitor pattern to go to the nodes of the abstract syntax tree.  For a
typical match, the following occurs in this order: First, the main
"semantics.py"file consumes the entire abstract syntax tree, and calls the
various other modules depending on the statements.  If there are assign
statements, "subst.py" will visit that tree, looking for variable declarations
and new patterns to add to a variable environment and a regex environment. As
soon as it hits a match statement, it scans the rest of the input looking to see
what variables are used (and hence, what matches it must search for). It does
this in "var_finder.py".  Then "matcher.py" takes these environments, along with
the list of used variables. It then searches the directory for results, and
returns a new variable environment mapping the variables to dirItems and a regex
environment containing matches for all the patterns. "matcher" often
calls "regex_env" to convert the globs into Python-friendly regular expressions,
and to add things and check the regex environment.  Then, the "tree_producer"
takes in the var environment and regex environment, along with the dest
statement to create a new destination tree.  Alternatively, if shell
commands are invoked instead (or in addition), the "exec_shell" file is used to
replace the patterns and variables in the shell command, and then execute it.
Finally, the user could have instead used a matchname instead of a match.  The
semantics for this are in "match_pat.py", which goes through all the parameters
in a MatchPattern statement, and yields a new regex_environment for each result.

---

I would say that my language is very DSL-y in that it is quite far from being a
host language.  The expressibility is relatively small, and it really can only
be used for creating and reorganizing directory structures.  On the other hand,
with my DSL you can execute shell commands.  However, this feature is not well
supported, since it the number of times the shell command runs depends on the
number of matches, and so it does not work especially well for complicated
tasks.  I am very happy with how some of the syntax turned out.  Especially for
the destination trees, I feel like the syntax is quite natural.  I found that
there was very little translation involved when I was describing the trees
symbolically (in documentation) verses using my syntax in a program.  The match
program is a little more cumbersome, but I think the option of using variables
has made these programs more readable.  The match names were a late edition, but
I think they help fit into the domain of parameterizing these tree patterns to
create lots of similar directories easily.  Lastly, I am pleased that I have
found use cases.  One of my main concerns earlier on was that all of my examples
were quite contrived.  Since then, I have become more confident in the use of my
language for two reasons.  First of all, the domain shifted from merely matching
trees to actually performing operations on them to reorganize directories.
Secondly, I found a resource with many uses cases: StackOverflow.  Under the
bash or linux tag, there are many people just in the last month who have asked
about performing repetitive operations on monstrous directories.  Many of these
can be solved in my language, and the solutions offered in bash seemed more
complicated.  Moreover, of the ones that had elegant solutions in bash, they
used a very different syntax.

Although I am pleased with some of the results, there are many things that I
would like to improve about the language.  Most importantly, I would like to
include some sort of "dry-run" feature.  Many of the operation have high stakes
of deleting files or moving very large folders, so a user would want to be
confident that they are doing the correct operation.  If I have time, I intend
to implement a dry-run feature that creates a temporary directory with the
results, and if the user approves, then they can run the program.  I would also
like the ability to rename files.  With my language, you can move files or
create new filenames, but it is nor possible to rename them unless you use the
shell commands.  And if you use the shell commands it's impossible to both move
a file and rename it unless you write two separate programs.  I could either
create a new type of statement `new filename = oldfile`, and then use the new
filename in the dest tree, or I could create another type of syntax
`{oldfile -> newfile}` in the destination tree.  Given more time, this would be
one of the first things I implement.

I am happy with the high level design of the code, with different parsers, ir,
and semantics.  However, there are definitely design changes I would have
preferred.  Much of the code in the assign_parser, match_parser, and dest_parser
are the same, so it would be nice to abstract that away.  All of my visitors in
the semantics folder follow the same idea of taking in an environment and
returning a node--it would be nice to create an abstract NodeVisitor that they
all inherit from, so that I could, for example, use the same error function.

To evaluate my design, I relied on my critique group, and other classmates. They
often had useful recommendations, such as the order of the identifier and
expression in assignment operators, that changed my design.  I talked to prof
Ben, asking what other features he would think were useful, and he proposed that
he often wants to create the same directory structure for a class, but
parameterized on different class names.  This led me create the matchname
statements.  I also searched questions on StackOverflow to determine if my
language was useful, and what other features would be needed.  From this source,
I decided to add the shell commands.  I also saw the importance of renaming
files, which I still hope to add in the future.

There were several spots where I ran into trouble with this DSL.  At first, I
tried to use parser generators, using a tool called PLY (Python Lex-Yacc).  This
required first tokenizing, then feeding the results into the parser.  However,
this meant that in order to distinguish between identifiers and glob
expressions, I had to surround globs with quotes.  It made my syntax look quite
messy, and so three weeks ago I switched to parser combinators.  Unfortunately
the parser-combinator library in Python is not well used, so it is hard to
search online for documentation or other people with similar errors.  Also, I
haven't been able to write meaningful syntax error messages.  Whenever it cannot
parse a statement, it just writes "expected end of file", and displays the line
number, which does not say where in the statement it failed.  I also ran into
some trouble with the matching and destination semantics.  As it is implemented,
it will make one match, then perform the operation, and then continue looking
for matches.  However, the operation could effect the state of the matches, and
potentially create new ones or delete old ones.  This remains an unanswered
questions, "what should the program do if performing an operation will change
the state of a future match?".  I haven't thought of a good solution that would
capture the intent of the user in all cases.



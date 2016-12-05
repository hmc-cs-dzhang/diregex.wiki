# Design notebook entry

## Last week's critique

I really appreciated Matthew's critiques from last week.  I was able to
implement a couple of his specific changes without much trouble.  Specifically,
he suggested that switch the order of assignment so its `varname = tree`.  As he
predicted, this pas relatively simple, and I think it was a positive change.  He
also agreed to add a message if no match was found, which added to the matcher
semantics.  In addition, the matcher no longer prints duplicates.

In addition, Matthew suggested that I focus more on the ability to execute
commands, which would be "one of the first steps to making your DSL a usable
tool".  This was very much the direction that I was heading, and it took over
the majority of the time I spent on the DSL.  In addition, Matthew emphasized
the importance of good error checking.  I still intend to look back at my
previous work and add useful error messages to those, but as I have been
developing the DSL, I have followed his advice and raised more Exceptions. I've
found that these errors are not only an essential part of making a usable DSL,
but they have helped me a lot with debugging.

Matthew suggested that I determine a way to run the DSL by putting it in some
package and running it in the terminal, instead of through Python3.  This is
definitely in the plans, but I focused on implementing other parts of the DSL
instead.

The last thing I asked Matthew about was what to do if the user doesn't specify
a variable.  I think will just write an message "no variable specified".
However, I feel like the domain of my DSL has switched from matching to
performing operations, and so this issue is no longer relavent or a priority.

## Description

I have put in lots of work this week to the matching part of the DSL.  I think
the domain of my project has shifted: before, I thought it would be a useful
tool if you wanted to find a file knowing very speific qualities, such as its
sibling directories or children.  Now, it feels much more useful for moving lots
of files given a specific tree structures.  In fact, the domain feels different
enough that I think I should change its name (any ideas?).

The major changes I have made this week were
2. Adding "destination trees," which use similar syntax as the matcher
3. Adding variable declarations
5. Integrating the regex environment with all aspects

#### Destination Trees
I added "destination trees" to the syntax.  Now, for every match, instead of
printing a dictionary with all the matches, it tries to replicate the
destination tree, which uses a similar, but more limited syntax than the match
syntax.  For example, you cannot include the patter `**/`, representing
descendant, since this wouldn't uniquely define a tree.  The idea of this was
that so the user wouldn't have to do something like

```
mkdir dir2
mv {file1} dir2
```

which is much more error prone and feels less natural.  In fact, as I was
writing tests and documentation, I found myself using the tree syntax as a
concise way to express what I was doing, so it seemed natural to make this part
of the program.  One issue I encountered was that also this syntax was similar,
it there are some key differences.  For example, the destination tree mustn't
have regular expressions, since it is specifying an exact folder name.  With
Prof Ben's suggestion, I created a completely seperate parser in the parser
folder (dest_parser.py), which uses the same tokens as the matcher_parser, but
has some subtle differences.  This solution is not ideal, since there is a lot
of repeated code, but it allows me to not worry about how changing one syntax
might affect the other.

#### Variable declarations
Some of the tree patterns were getting rather complicated.  Therefore, I added
the option to name variables and refer back to them later in the matching phase.
 This turned a pattern like

 ```
    match (src/srcfile=<pat=*>.cpp, test/testfile=<\pat>_test.cpp)
    dest <\pat>/({srcfile}, {testfile})
 ```

into

```
    srcfile = <pat=*>.cpp
    testfile = <\pat>_test.cpp
    match (src/{srcfile}, test/{testfile})
    dest <\pat>/({srcfile}, {testfile})
```
which I think is more readable.  All it does is create abstract syntax trees for
each variables, and then when match refers to {srcfile}, looks up the variable
in the environment and traverses that ast.  Therefore, {srcfile} in the match
tree refers to the ast.  However, {srcfile} in the dest refers to the actual
file that srcfile matched with during the matching phase.  These makes me wonder
how to refer to the abstract syntax in a destination tree.  For example, if
you're producing a really complicated destination tree, you might want to create
a small portion, and refer back to it from a larger pattern for readability
sake.  One option is, if the variable is in the match pattern, then use the
directory it matches with.  Otherwise, use the variable's abstract syntax tree.
The other option, which I'm using now, is that just to limit the user to
referencing matched directories in the destination tree.

For the same reason as the dest trees, I created a separate parser for
assignments.  However, it shares lots of overlaps with the match and dest
parsers.

#### Updated Regex Environment
I also updated the regex environment.  Now there is a single environment, and
whenever you write an Assign statement, it adds any named patterns to that
environment.  Thus, you can refer back to patterns from different assigns.
Then, each match takes in the regex environment and returns a new dictionary of
the pattern names and their matches.  The Dest tree takes in this dictionary and
can be used for naming folders and files.  An example of this is in the above
pattern.  I created another pattern_parser, so that I could use parser
combinators to scan a glob and add names to the regex environment.

There were other tasks that I did, including
* Changing the matching algorithm so that it only looks for vars in the Dest tree
* Reorganizing the files: Now I have a parser and semantics folder, so when I
want to add a new feature I can create another parser or add another tree
visitor more easily.
* Extended the IR to have Assign, Dest, and Match statements, and created
semantics.py which calls the semantics for each of the above statements.
* Added a `file:` and `dir:` attribute, so you can match something iff it is a
file, and in the dest tree you can create a new file.

To test the usability of my DSL, I searched stack overflow for questions related
to moving files and bash.  I stumbled upon many questions and use cases that I
hadn't considered.  Some of these had elegant bash solutions, but others were
more convoluted.  In addition, they all used the bash syntax, which involves
thinking of the directory structure differently than with my DSL.  All of these
examples can be seen in my test/main-test.py file.  It was satisfying being able
to code solutions to these issues relatively easily with my DSL, but it also
exposed many issues.  For example, some questions involved renaming files and
moving them.  This could be accomplished with two seperate programs, but as of
now there's no good way to do them both, since after you rename the file, it
will no longer match with the file in the environment.

## Questions

There are a couple if different directions that I could go, and since I only
have limited time, I'm wondering which you think would be most useful.

1. Adding the ability to rename files AND move them
2. Creating parameterized dest trees, and ways to pass in variables other than
through matches.  This is essentially writing a script to create lots of
similar directory trees, but that don't necessarily stem from a match
3. Better support for running shell commands

I was also wondering if you had any ideas about generating useful parser errors.
I'm using parser combinators using parsec.  Now all the errors say something
like "expected end of file at 2:0", because it couldn't match a tree pattern,
and just assumed that all the characters were garbage.  Are there any common
ways for creating meaningful errors with parser combinators?

Also, when I raise an error, you can see the trace of all the Python functions
that were called.  This doesn't make much sense for the DSL, since you for a
syntax or key error, you wouldn't need to know the DSL's implementation, but
only what the error was.  Do you know a good way to fix this?  Should I just
catch all of my errors, and print the error message?

I'm not sure how much time I spent on my project this time.  I spent at least 16
hours over Thanksgiving break, since I had a couple of long plane rides with
time to kill.  I also spent a great deal of time in the days leading up to the
break, and most of yesterday and today.

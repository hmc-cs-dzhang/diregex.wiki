## Preliminary Evaluation

To evaluate my language, showed the features to Jeb and asked him to preform a
task with the language.  I first him all the examples of my ideal syntax, which
can be found [[here|ideal-syntax]].  I then showed him the following directory
system:

```
dir1
    foo.cpp
    foo_test.cpp
dir2
    bar.cpp
    bar_test.cpp
dir3
    tomato.cpp
    tomato_test.cpp
```

and told him to manipulate it into this:

```
src
    foo.cpp
    bar.cpp
    tomato.cpp
test
    foo_test.cpp
    bar_test.cpp
    tomato_test.cpp
```

After creating the `src` and `test` directories, he used the following pattern:

```
*=dir/(<*>.cpp=srcfile, \1_test.cpp=testfile)
mv {srcfile} src
mv {testfile} test
rmdir {dir}
```

The first time, it did some of the manipulation before throwing an error.  Upon
rerunning, the rest of it worked.

In general, I am pleased with how easy it was to teach Jeb the syntax.  There
were some points of confusion (which I will get to later), but overall he said
the syntax did what he wanted it to do.  I am happy that I switched to globbing,
since it is much more commonly used than regular expressions.  In addition, I'm
pleased that as far as I know, there aren't any clashes with the expected
globbing syntax.  I am also pleased with the ability to use backreferencing
within different patterns of the tree, and the ability to refer back to files
and filenames in the commands later on. Also, I am pleased that I finally have
some results with the moving commands.

There were a couple of points of confusion with regards to the syntax of the
language.  One thing he mentioned, which Sophia also suggested earlier, was that
programmers are more accustomed to naming a variable on the left and then
assigning it on the right.  In my syntax, you write `src/filename=var`, but
perhaps `src/var=filename` would be preferred.  This issue has come up twice so
far, so I will definitely look into it.  There is also inconsistency between
matching files and patterns.  For patterns, you only use something like
`<*test>.cpp`, and would refer back to it with `\1`.  However, with pathnames,
you use `file=var` and refer back to it with `{1}`.  It would be nice to have a
way to name a pattern.  Jeb suggested syntax like `<name=*test>`, which I think
it a good idea and shouldn't be too hard to implement.  Then, you would refer
back to it with `\name`.

In my previous evaluation plan, I mainly listed metrics that I was aiming for,
rather than specific tools I would use to evaluate my language.  Looking back at
the plan, I seemed very concerned about the matching aspect and the performance
of the tool.  Currently, I think I have switched my focus to doing operations
with the matches.  On the small directories I have tested with, performance has
not been an issue, but I imagine it would become a problem on large directories
with lengthy patterns.  I also had some metrics about how I determine the
syntax was successful.  I said it "should involve as little syntax overhead as
possible".  This was easier than I anticipated, because globbing had a few more
features than I expected.  On top of globbing the only syntax you would have to
learn is lists `src/(file1, file2)`, file naming `src=name`, and creating
patterns `<file*>`.  Then, you would have to learn how to refer back to them,
with `\n` for patterns and `{file}` for files.  So far, I think I have been
consistent with the minimal syntax overhead goal, but I still have work to make
the syntax more intuitive.  I also mentioned that I wanted to be able to switch
syntaxes without altering the internal representation.  This situation actually
came up, when I decided I wanted to switch from regex to globbing, which
involved changing a significant portion of the syntax.  I was worried that I
would have to rewrite the parser and semantics, but I actually made the change
in about an hour, only needing to modify the tokenizer and my RegexEnv class.

I ran into some trouble trying to distinguish glob tokens between identifiers.
For example, in the pattern `*/src`, `src` should be a glob, but it's often
lexed as an ident.  I dealt with this by just having to patterns in my parser,
one expected an IDENT token, and the other expecting a GLOB token.  The most
fragile part of my implementation is parsing the globs into regular expressions,
and then parsing the regexes.  Python has a function `fnmatch.translate()`,
which takes converts a glob to its corresponding regex.  However, I had
extensions to globbing, including abilities to name patterns with `<*>` and
backreferencing (`\n`).  I therefore copied Python3's source code, made some
minor changes, and it passed my tests.  But then, I wanted the ability to
backreference between patterns.  To do this, I scan each expression.  If it
referred to pattern from an earlier pattern, I injected the result of that match
into the expression.  This seems somewhat tenuous, and I'm worried there are
edge cases I haven't considered where the injection won't work.

In addition to new features, there are many odds and ends I have to accomplish
before the end.  Most importantly, I must add more meaningful warnings and
errors, now that I think I've finally settled on a parser and semantic model.  I
also need to put everything together into some command-line tool, because
currently, I'm just calling them in a Python program.  There are also several
usage options that I can imagine, which would make this a much more useful
command-line tool.  For example, you should be able to choose what subdirectory
you preform the operations (as you can with find's `execdir`).  You should be
able to choose between regex and globbing.  Also, there are other small issues
like indicating if there were no matches found, or if the user forgot to name
any variables.  Also, I need to allow for escape characters.  In particular, it
is technically possible to name a file `=` or `<`, but my language wouldn't be
able to match that.  In addition, filenames can have spaces, so I should add the
ability to specify a glob with spaces surrounded by quotes.

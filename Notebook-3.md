# Design notebook entry

## Last week's critique

Last week's critique mainly focused on a couple of syntax decisions.  One thing
Sophia mentioned is that she thought the `<` syntax was more intuitive than the
`//` syntax, for indicating arbitrary descendant.  I agreed with this
assessment, nd, so I made it part of my syntax for a while.  However, I recently
chose to change the syntax rather significantly to mimic globbing.  Globbing
already has a notion of arbitrary descendants: `/**/`, so I chose to use this
instead.

Sophia also thought I should reorder the syntax so it is `VAR = GLOB`, instead
of the other way around.  This matched her intuition of naming variables in
other programming languages, since you almost always put the expression on the
right hand side.  I was a little hesitant to do this, because I liked the image
of writing out the entire path, and thought it would be slightly confusing if it
were broken in the middle by an unrelated variable.  However, Jeb also raised
Sophia's concern, so I will definitely spend next week experimenting with how
this looks.

## Description

My most significant design decision was to use globbing, instead of Python
regex.  This means that the pattern `[a-zA-Z0-9]*.txt` is more easily expressed
as `*.txt`, for example, but you lose some of the power of regular expressions.
However, I implemented this globbing by using an adapted version of Python's
`fnmatch.translate()` to convert the globs into regex, so I didn't end up having
to change too much code.  This use of globbing led me to change how I denote
arbitrary descendant, as mentioned above.

I also created a regex environment, which allows you to store multiple different
patterns into some environment that you can refer to in later expressions or in
execution commands.  Now, the treewalker must take in a regex environment in
addition to the node, and it outputs a new regex environment and a variable
environment.  The regex environment is implemented by manually injecting
previous matches into later patterns using Python's `re.sub` method.

Lastly, I added the ability to make execute commands on the matches.  I used the
regex and var environments, which you can refer to later in these commands.
Here is an example command, with the directory tree before and after:

```
.
├── src
│   ├── bar.cpp
│   ├── foo.cpp
│   └── tomato.cpp
└── test
    ├── bar_test.cpp
    ├── foo_test.cpp
    └── tomato_test.cpp

```
I put the following lines in the file diregex_exec.py:
```
diregex = r'(src/<*>.cpp=srcfile, test/\1_test.cpp=testfile)'
command = r'''mkdir \1_dir
mv {srcfile} {testfile} \1_dir'''
test(diregex, command)
```
(On the command line, I imagine this would be inputted as):
```
(src/<*>.cpp=srcfile, test/\1_test.cpp=testfile)
mkdir \1_dir
mv {srcfile} {testfile} \1_dir
```

The result printed the following in the terminal:
```
mkdir foo_dir
mv /home/daniel/Documents/courses/cs111/diregex/src/test/testdir3/src/foo.cpp /home/daniel/Documents/courses/cs111/diregex/src/test/testdir3/test/foo_test.cpp foo_dir
mkdir bar_dir
mv /home/daniel/Documents/courses/cs111/diregex/src/test/testdir3/src/bar.cpp /home/daniel/Documents/courses/cs111/diregex/src/test/testdir3/test/bar_test.cpp bar_dir
mkdir tomato_dir
mv /home/daniel/Documents/courses/cs111/diregex/src/test/testdir3/src/tomato.cpp /home/daniel/Documents/courses/cs111/diregex/src/test/testdir3/test/tomato_test.cpp tomato_dir
```

And resulted in the following directory tree:
```
.
├── bar_dir
│   ├── bar.cpp
│   └── bar_test.cpp
├── foo_dir
│   ├── foo.cpp
│   └── foo_test.cpp
├── src
├── test
└── tomato_dir
    ├── tomato.cpp
    └── tomato_test.cpp
```

## Questions

I think the most pressing issue is finally creating one working example where
you can type in the diregex and commands in the terminal, or perhaps have it
read as a script from a file.  I need to make the design decision about whether
the variable names should be listed before or after the filenames, and add the
ability to name patterns.  Another critical issue is creating useful errors and
warnings.  This could be difficult, because there are lots of conversions
between the glob or expression that the user writes and the string that is
eventually used as a regex.  I would interested in gathering input on any one of
these issues, or if there are some other ideas you have to make my syntax more
intuitive.

In addition, I have a growing list of tasks in todo.txt (in my repository).  Are
there any that stand out as much more crucial or less crucial than the others?

Another question was, if the user doesn't specify any variables or named
patterns in the diregex, for example in `src/(file1, file2)` rather than
`src/(file1=var, file2)`, what should I do?  There is no obvious match to list.  I
could list everything that matches with the top node `src`, or print a
warning/error that there were no variables, or print something like `True`, or
any combination of these.

This week, I spent perhaps between 13 and 15 hours on my project, though I
don't know for sure.

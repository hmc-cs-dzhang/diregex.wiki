Critique by: Matthew Bae

I think you are making good progress. I agree with Sophia and Jeb's idea of
switching the order the variable name comes when doing an assignment. I don't
think this will take too much time to do, so it would be something good to do
this week.

I think being able to execute commands on the matches one can make with diregex
is a significant step in your DSL. Part of your DSL is to allow users to find
and express patterns in the file directories, but another part of your DSL is to
able to act on those patterns. This step is one of the first steps, in my
opinion, to making your DSL a usable tool.

I know you have to execute a main function from some Python file, so I'm curious
if it is possible to perhaps package it into some command that can just be run
from the terminal. I don't think this is a priority, but it might be something
to good in case you want to share it with more people. I agree that you want
some sort of error checking. Often the process of learning a DSL goes through a
lot of errors. Being able to give helpful error statements would let users more
quickly learn your DSL.

I've looked through some of the stuff in your todo list. The first, second, and
fourth things in the priority's list seem to be relevant. Readability and
usability are key to your DSL, and I believe those three things would help
readability and usability. The third thing which focuses on optimizing the
implementation might be good to implement if your tool is really slow. I don't
see any particular order, so I'll leave it to you on what you want to do.
However, I think starting with the easy stuff doesn't hurt.

I don't know what to say about if the user doesn't specify a variable name.
Maybe it's because I'm not understanding what the problem is, but whatever the
fix to the problem is, it should reflect the most amount of information that can
be securely determined. That is, all the information your DSL can see that is
guaranteed to be accurate should be reflected in the actions of your DSL. In
`src/(file1, file2)`, it might just be matching everything with the top node.
You might also want to give a message saying there was no variable name. It
might also be interesting to just have the filenames as the variable names. I
don't know if this is feasible though.

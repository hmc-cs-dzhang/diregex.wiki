Critique by: Sophia

Hi Daniel! AMAZING work on the DSL -- I was so delighted to see your demo during class. I was especially impressed by the ability for the DSL to create a directory structure based on a file name. ^_^ 

I particularly like the design decision about variable declarations. 

```srcfile = <pat=*>.cpp```

```testfile = <\pat>_test.cpp```

```match (src/{srcfile}, test/{testfile})```

```dest <\pat>/({srcfile}, {testfile})```


is much more readable and better reflects code structure that I think people are used to. However, I'm not sure the ```{ }``` brackets are necessary. My first reaction is that you'd want to distinguish declared variables from other items in the directory structure, such as ```src``` and ```bin```. Is this correct? If so, please ignore this comment :) 

**New features**

You mentioned the following features you could implement:

* Adding the ability to rename files AND move them
* Creating parameterized dest trees, and ways to pass in variables other than through matches. This is essentially writing a script to create lots of similar directory trees, but that don't necessarily stem from a match
* Better support for running shell commands

I don't know much about the 2nd and 3rd features. As for the first feature, I don't know how difficult it would be to implement this feature. But given the syntax you already have, this is how I, as a user, would want to specify renaming a file:

```new new_name = src/file_name```

where ```new``` is some kind of key word that is used specifically in the context of creating new names for files. This would require you to include some kind of error message when the user uses the word ```new``` in some other context.

Given your other priorities, I don't think this feature is a priority. But it'd definitely be cool! 

Another feature you mentioned in class was including some UI prompts to guide the user, such as ```Would you like to {insert command} {insert file}```? I think this is an interesting concept, but I think using some sort of machine learning to understand what prompts should be shown, and in what order, would be difficult... 

Yet another feature you mentioned in class is a ```dry run```. You were concerned that file matching could get tricky when a files are moved before all the commands for the ```dry run``` are called. I think a solution could be creating a temporary directory that reflects all the changes made in the dry run. When a command is called, it's called on the temporary directory that's constantly being updated, and the user can "accept" or "reject" the dry run to actually execute all the commands. 

**Priorities**

You mentioned that your priorities include: 
* writing thorough documentation
* syntax errors
* include line numbers and columns (already in parser combinator library, but most programs will be really small)
* command line options 

I like how you've prioritized these tasks!

**Answering Questions** 

To be honest, I'm really unfamiliar with how command line and terminal all works... :'( I'm sure Matthew would know more! 
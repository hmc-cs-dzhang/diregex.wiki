Critique by: Sophia Sun

_Daniel's project:_

A command line tool that extends reg ex to match directories
* With reg ex, you can only match path name, but Daniel is creating a DSL that will allow users to specify a file, its parent/sibling/child directories/files

This DSL will be very useful for:
* Grutors, who want to find files/submissions that match the structure of an assignment/package
* People who have a lot of files and want a quick and efficient way to 1) look for files that match specific criteria and 2) perform actions on such files, such as all moving them to a different directory move the


_Current status on design:_ 

* Language with recommended (but not enforced) indenting could offer good flexibility
* Python has good libraries for implementing reg ex 
* Converting tree into reg ex might be unreadable
* We discussed having the syntax look something like this:

> Home* / Assignment* / x = WriteUps / Reflection 1    

would find all the folders called "WriteUps" that are in directories Home* and Assignment* and have child directories/files called Reflection 1. However, a problem with this is that it is difficult to specify sibling directories. 

Another idea (can't represent properly because dashes / minus signs mean bullet points in MarkDown) 

> - Home*

> -- Assignment*

> --- Code

> --- x = WriteUps

> ---- Reflection 1


_Similarities and differences between projects:_

Matthew and Sophia: 

* Both of our DSLs allow flexibility in how much the user specifies, and we have default values or randomly generated values for the values that the user does not specify
* We are both using LilyPond (Matthew is using LilyPond + Python + the Abjad library, Sophia is using LilyPond + Java + and a Java library that will automatically take a txt file and use it as input for LilyPond) 
* However, Matthew has writing an external DSL, and Sophia is writing an internal DSL.

Compiled vs interpreted:

* Sophia: compiled (parse input, create output txt file that is then inputted into another program, LilyPond)
* Daniel: interpreted
* Matthew: interpreted

Language Design vs Systems Design:

* Daniel: Heavy systems design component
* Matthew: Heavy systems design component
* However, we were brainstorming ideas to lesson the burden of the systems design component. Matthew is interested in allowing the user to specify different styles of music. It would be really difficult for Matthew's code to include an algorithm that outputs different patterns based on the "style" of music, especially because Matthew would then have to account for all the possible "styles" of music that the user can select (unless he uses GUIs and thus provides all the possible options that the user can select). 
* Maybe advanced users can specify more specific language designs, thus giving them the ability to be more specific about patterns that they'd like to see in their music. For example, instead of just indicating a desire to see music in the Classical style, maybe the user can specify Alberti bass in the bass clef. 
* Sophia: Based on feedback from previous critique partners, Sophia is including more for language design.
* She wants the user to be able to specify certain sections of the song that will be treated like states. This mimics the structure of music that users may want to specify; a lot of pop music includes a couple verses and also a chorus and bridge. 

_Daniel's plan for incrementally building DSL_ 

After 2 weeks: 
* Have a working algorithm that can match variables in a directory with sibling and children relations. 
* Store the pattern with an easy-to-work-with representation.

After 1 week: 
* Work on the syntax and parser. 
* Have a minimum viable product that can parse a string into a pattern and return matching directories. 
* Create tests while developing the language 
* Explore how the language works on different operating systems, since they might structure their files differently.

After 1 week:
* Expand the syntax to allow users to make more powerful searches, like descendant or ancestor, or searching in files (depending on which I find most important). 
* Add commands like cp or mv, much like how find as the --exec option.

Evaluating the language:

* Ask user base for feedback 
* Be able to search for directories in a reasonable amount of time (this is a concern because directories are in a tree-like structure, and searching through all of them could be very time expensive


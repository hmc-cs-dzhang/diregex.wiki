# Project description

## Motivation

This DSL will allow users to match and find directories based on a generic tree
structure.  Currently users can use tools like `find` with the `exec` option to
locate files, but their options are limited.  Someone looking for a directory
can only specify a pattern matching the name of folder or one matching the path.
 However, more information is available regarding the tree structure of a
 directory system.  With Diregex, users could use relational operators like
 sister, parent, child, ancestor, or descendent to locate a file.  This option
 could be useful if:

1. You remember the structure, but not the specific filenames
1. You have many files with similar structures, and would like to perform
operations on all of them
1. You would like to verify that a subdirectory matches a file structure for the
purposes of consistency when submitting assignments

This project is interesting because it involves a more generalized version of
regular expressions that can be applied to trees.  A DSL seems like an
appropriate solution, since it will allow the user to express tree structures
with minimal syntax overhead from a host language.  Moreover, regular
expressions are already a DSL, so to mirror the structure of regular
expressions, it makes sense to create another DSL.

## Language domain

This language addresses the domain of searching and manipulating directories.
This is useful because it will hopefully save time for repetitive tasks that
involving large directories.  In addition, any submission system accepting a
directory will benefit from this DSL since it could immediately warn the user if
their submission has the wrong format.  As far as I know, there are no languages
in this specific domain.  Many operating systems have commands like `find` and
`grep` that can match the name of a file/text with a given pattern.  In
addition, there exist tools like Tregex and CSS selectors that match a pattern
against parsed trees and CSS trees, respecitvely.  However, none of them can be
used for directories.

## Language design

At its most basic form, my language will consist of an expression representing a
root node, combined with relational operators indicating dominance or siblings,
which lead to other patterns as nodes.  In addition, nodes can be annotated with
variable names.  Then, when a program runs, it will try to match a directory
with the expression, and if successful, will return all possible matchings for
variable names.  If I have time, I will extend the language to allow users to
perform operations with matched directories, such as mv, cp, or rm.

I think this language will be interpreted, so it will be impossible to get
compile-time errors.  However, there is definitely potential for syntax errors.
When these happen, the langauge could notify the user that there was a syntax
error and terminate.  Other errors could occur during the search for files.  For
example, the search might reach a directory that it does not have permission to
acess.  In that case, it makes sense to notify the user that it couldn't access
the directory or open the file, but continue the search.

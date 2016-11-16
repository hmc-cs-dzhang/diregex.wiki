Critique by: Sophia

During class, Daniel gave a demo of his prototype, and it was awesome to see what he was able to get working!

I wanted to respond to the following statement from his notebook: 

_To match a long path, you would need something like "parent"/"child"=var/"grandchild"._

I do like this! However, I think that it may be better if he put the variable name before the regex pattern. That way, at each level of the directory, the user doesn't have to look through all of the information ("child"=var) before knowing that that level would contain the variable. 

In summary, I'm proposing this: "parent"/var="child"/"grandchild". However, I'm not sure about what sorts of difficulty this would pose for the parser, although I cannot anticipate any.


I also wanted to respond to the "Ideal Syntax page" found here: https://github.com/hmc-cs-dzhang/diregex/wiki/Ideal-Syntax

Pattern 1: 

Assume that you have a collection of files, with the current directory as top, and there are directories named bar* and objects within those directories named bar*. If you want to return all objects that are a descendant of top, how would you list both the directory bar* and the bar* objects within that directory?

Also, it seems that you're trying to decide whether you should use the syntax top//bar* or the syntax top/<bar* . I'm not too familiar with accessing files through the terminal, but it seems that top//bar* could imply that bar* is a grandchild of top, instead of any sort of descendant (the analogy is that top/bar* means bar* is a child of top, and so top//bar* means that bar* is a grandchild of top). For this reason, I think it might make more sense to use top/<bar* .


Pattern 2: 

See my comments for Pattern 2 about using // versus /<. Also, I mentioned this above, but is there any particular reason you use top//_=var/*.txt OR top/<_=var/*.txt INSTEAD OF any of the following? 
+ top//var=_/*.txt
+ top/<var=_/*.txt
+ top//var/*.txt
+ top/<var/*.txt


Pattern 3:











 


# File and directory names

Packages' names shell start with lowercase letters (e.g., +imProc). A few (old) exception exits (e.g., +VO).
Class names shell start with an upper-case letter (e.g., @AstroImage).
Function and meteods names shell start with lowercase letter (e.g., flat).
Variables and Properties names
Variable names shell start with an upper-case letter.
The property name in a class shell starts with an upper-case letter.
# Input arguments
In cases in which input arguments with some default is required and/or key,val input arguments are needed, we shall use the matlab "arguments" block.
Keyword values will be marked using "Args"
For example:
```matlab
function Result = Funname(Obj, Args)
arguments
     Obj
     Args.Min = 1;
     Args.Max = 5;
end
```

# UnitTest
Each package/class should have a unitTest function. In the case of a class, this is a static function. The purpose of the unitTest function is to enable testing of the functions in the class/package.

# Classes

A class should always reside in a directory that starts with a "@" (e.g., @ImageComponent).
The methods of a class shall reside in the same file as the class definition. An exception is the unitTest static function that shell resides in a separate file.


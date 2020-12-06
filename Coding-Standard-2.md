# Coding standard
## Limited use of global
We should limited use of the global variable as it can be called from any class so have chance of having more bug in code if not use properly. 

## Standard headers for different module:
For better understanding and maintenance of the code, the header of different module need to follow some standard format and information. We are going to follow the format mentioning below:

1. 	Name of the module. 
1. 	Date of the module creation.
1. 	Author of the module.
1. 	Modification history. 
1. 	Synopsis of the module about what the module does.
1. 	Different functions supported in the module with their input parameters.
1. 	Global variable accessed or modified by the module.

## Naming Convention

## Indentation 
Proper indentation is very important to increase the readability of the code. To make the code readable, we should use the whitespace properly. The spacing convention we are going to follow are given below:

1. 	There must be a space after giving a comma between two function arguments.
1. 	Each nested block would be properly intended and spaced.
1. 	Proper indentation would be there at the beginning and at the end of each block in the program.
1. 	All braces should be start from a new line and the code would be following the end of braces also start from a new line.

## Error return values and exception handling conventions
All functions that encountering an error condition should redirected to the abstract class exception handling.

## Avoid using coding style that is too difficult to understand
We would try to have a similar styles of coding so where someone ended their part it would not be hard to start for another. 

## Avoid using an identifier for multiple purpose
Each variable would not be used for multiplied purpose also would be given a meaningful name indicating the reason behind it. 

## Code should be well documented
The code would be written with properly commented for understanding easily.

## Length of the function should not be very large
Lengthy function is very difficult to understand. That’s why function should be small enough to carry the small work.

## Try not to using go to statements
GOTO statements makes the program unstructured that’s why it reduce the understand-ability of the program and debugging gets harder.

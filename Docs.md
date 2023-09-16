# Code
## Printing
There are 2 ways to print data in JBLUC.
Use `PRINT` to print text to the console.
Use `PRINTVAR` to print a var to the console.

### Print Command
The `PRINT` command is used to print some text to the console. EG:
```
PRINT Hello World!
```
Use the `PRINT` command by `PRINT [text]` replace `[text]` with the message you want to print to the console.
### Print Var Command
The `PRINTVAR` command is used to print the value of a var text to the console. EG:
```
PRINTVAR myvar
```
Use the `PRINTVAR` command by `PRINTVAR [varname]` replace `[varname]` with the name of the var you want to print the value of.

## Set Command
**All vars are global in JBLUC!**
The `SET [varname] = [value]` is used to set or change the value of a var.
If the var you are trying to change is not set it will make a new one wit the name and value of the options
```
SET myvar = Hello World!
```
Use the `SET` command by `SET [varname] = [value]` replace `[varname]` with the name of the var you want to make and replace `[value]` with the value you want to set the var to.

## Input Command
The `INPUT [varname]` is used to get input from a user in the console and store the result in a new var called `[varname]`
```
INPUT myvar
```
Use the `INPUT` command by `INPUT [varname]` replace `[varname]` with the name of the var you want to save the output to.

## Math Command
The math command is used to do math and save it to a var.
The math command can add, subtract, multiply, divide, power of and generate random numbers.
```
MATH myvar + 1 2
```
This code will add 1 and 2 and store the result into a new var called myvar.
```
MATH myvar - 1 2
```
This code will subtract 1 and 2 and store the result into a new var called myvar.
```
MATH myvar * 1 2
```
This code will multiply 1 and 2 and store the result into a new var called myvar.
```
MATH myvar / 1 2
```
This code will divide 1 and 2 and store the result into a new var called myvar.
```
MATH myvar ** 1 2
```
This code will get the result of 1 to the power of 2 and store the result into a new var called myvar.
```
MATH myvar RAND 1 100
```
This code will get a random number from 1 to 100 and store it into a new var called myvar.
```
MATH myvar RAND @ @
```
This code will get a random number with no set range and store it into a new a var called myvar.

## Delay Command
The command is used to delay the execution of your code of a time frame of seconds.
```
DELAY 5
```
This code will delay the execution of your code for 5 seconds.

You can use a var as a input just put a `$` at the start.

## Comments
Add `#` to the start of any line to make it a comment

## If
Here is a example of the if command
```
IF output $myvar == !Hello World! :If true:If false:
```
Here is a empty example
```
IF [outputvarname] [arg1] [op] [arg2] :[outputiftrue]:[outputiffalse]:
```
The if command is very similar to a ternary operator in other languages.

Replace `[outputvarname]` with the name of the output var.

Replace `[arg1]` with the start arg1 if the arg is a string put a `!` at the start and end of it and if the arg is a var put a `$` at the start of it

Replace `[arg2]` with the start arg1 if the arg is a string put a `!` at the start and end of it and if the arg is a var put a `$` at the start of it

Replace `[op]` with the operator you want to use. You can use `< > == != <= >=`

Replace `[outputiftrue]` with the output you want to be put in to `[outputvarname]` if the result is true. Keep the `:` it is very important!

Replace `[outputiffalse]` with the output you want to be put in to `[outputvarname]` if the result is false. Keep the `:` it is very important!


## Run If
Here is a example of the run if command
```
RUNIF $myvar == !Hello World! |# command if true|# command if false|
```
Here is a empty example
```
RUNIF [arg1] [op] [arg2] |[outcmdputiftrue]|[outcmdputiffalse]|
```
The run if command is very similar to a if statement in other languages.

Replace `[arg1]` with the start arg1 if the arg is a string put a `!` at the start and end of it and if the arg is a var put a `$` at the start of it

Replace `[arg2]` with the start arg1 if the arg is a string put a `!` at the start and end of it and if the arg is a var put a `$` at the start of it

Replace `[op]` with the operator you want to use. You can use `< > == != <= >=`

Replace `[outcmdputiftrue]` with the output command you want to be run if the result is true. Keep the `|` it is very important!

Replace `[outcmdputiffalse]` with the output command you want to be run if the result is true. Keep the `|` it is very important!


## Exit
This command will quit you app
```
EXIT
```

## Import
This command will import and run code from a different file.

**file1.bluc**
```
IMPORT file2.bluc
PRINTVAR myvar
```
**file2.bluc**
```
SET myvar = Hello World!
```
Here is a template for the import command
```
IMPORT [path]
```
Replace [path] with the path of the file you want to import include the file extension.

If you have a file called `myfile.bluc` in a folder called `myfolder` you can import the file like this
```
IMPORT myfolder/myfile.bluc
```
## Pass
This command does not do anything!
```
PASS
```

## Loops
Here is a app that uses loops

This is a truth machine
```
PRINT 1 or 0
INPUT in

RUNIF $in == !0! |SET times = 1|PASS|
RUNIF $in == !1! |SET times = @|PASS|

LOOP _ times

PRINTVAR in

ENDLOOP
```
### Loop Start
To start a loop in JBLUC use `LOOP`
```
LOOP [index varname] [times]
```

Replace `[index varname]` with the name of the var to store the index into

Replace `[times]` with the number of times to run this loop you can put the name of a var in it. Put a `@` for a loop that never stops

### Break Loop
Will stop any and all loops running
```
BREAKLOOP
```

### Loop end
To end a loop use
```
ENDLOOP
```

## String Concat

Use to concat to strings.
```
CONCAT [outputvar] |[str1]|[str2]|
```

Replace `[outputvar]` with the name of the output var to store the result in to.

Replace `[str1]` with the text to concat `[str2]` you can use `\n` in this for a new line and put a `$` if you are putting a var in it.

Replace `[str2]` with the text to concat `[str1]` you can use `\n` in this for a new line and put a `$` if you are putting a var in it.

## Files
Used to read and write files.

### Read files
Used to read files.
```
READFILE [fileoutputvar] [path]
```

Replace `[fileoutputvar]` with the name of a var to store the output into.

Replace `[path]` with the path to the file.

### Write files
Used to write files.
```
WRITEFILE [newfiledatavar] [path]
```

Replace `[newfiledatavar]` with the name of a var that will be overwritten in the file.

Replace `[path]` with the path to the file.

## Time Get
Used to get the current system time in seconds
```
TIME GET [outputvarname]
```

Replace `[outputvarname]` with the name of the var to store the current system time into.

## Functions
You can use functions to run the same code multiple times.
### Function def
Use to make a new functions
```
FNDEF [functionname]
```
Replace `[functionname]` with the name of the function you want to make.

### Function end
Use to end a function
```
FNEND
```

### Function Call
Use to call a function
```
FNCALL [functionname]
```
Replace `[functionname]` with the name of the function to run.

## Interp
A way to tell bluc what interpreter to use
```
INTERP jbluc
```

# Shell Command Options
## Interpret
Use it to run your code EG:
```
./JBLUC -i main.bluc
```
## Debug
Use to run your code
```
./JBLUC -d main.bluc
```
## Help
To get help
```
./JBLUC --help
```
## Version
To get the current version of JBLUC
```
./JBLUC --version
```

## Compile
To compile your code
```
./JBLUC -c main.JBLUC build.cjbluc
```

## Run compiled code
To run your compiled code
```
./JBLUC -rc build.cjbluc
```

## Debug compiled code
To debug your compiled code
```
./JBLUC -drc build.cjbluc
```

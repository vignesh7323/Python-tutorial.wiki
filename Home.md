Welcome to the Python-tutorial wiki!

Arthur : Vignesh 

Python is an most powerful programming language and it is open source
In industries most codes are written in python2
The best versions of python is pyhon-2.7
Because it was compatible with all python2 codes and with much of pyhon3 syntax

You can download python source code in : https://www.python.org/
You can practice python in Jupyner notbook : http://jupyter.org/

Downloading Python in Linux ( Cent-OS ):

By default Python2 was available on linux to check use cmd : $python --version

To run python we need some dependency so install that by using cmd : yum group install development tools 
Download the pyhon source code
Go to the downloaded path and extract the tar file the run the file (./config), make install 

Note : Python files should save as .py extension but no need to worry that in linux, linux can run all executable files, for our reference we can save with .py or any identifiable name.

Let's see basics of Pyton:
---------------------------

1.Variables
2.Strings
3.String formatting 
4.Built-in-function
5.Introduction to OOP
6.Methods 

Variables
----------

Variable is used as an storage location
We can store any name or value in variable

Variable has some rules as below:
---------------------------------
Variables are case-sensitive # name=xxx, Name=xxx ( here name is one variable and Name is another variable)
Variables should start with letter but it can have names # Name=vignesh7323 ( variable is Name and value is vignesh7323)
Underscores are allowed in variable # _name=xxx ( valid variable )
+,- are not allowed in variable # +name or -name ( not valid )

Some valid variable names are below:
-------------------------------------
first3letters='ABC'
First_three_letters='ABC'
firstThreeLetters='ABC'

Name='Vicky' # Vicky was stored in the variable Name
print(Name) #o/p -> Vicky
print('Name') #o/p -> Name ( it will print the string mentioned inside '' ) 

String:
-------

In Python string should be surrounded by quotes # 'String' or "String"
Fruit="Apple"
Fruit='Apple'
Why and where we use '' and "" 
Eg : 'she said."This is great"'
     "That is great"

Indexing:
---------

String=VICKY
0=V 1=I C=2 K=3 K=4 Y=5
V index is 0
I index is 1 .......

print(string[0]) # o/p -> V

Function:
--------

It is an Section of code that can be reused in program
A function is an name that can be called or can be executed by that name
Example print() function can print string
len() function can count the number of letters in the string
Eg : name=vicky
     print(len(name)) o/p -> 5 # count the string and gives the output



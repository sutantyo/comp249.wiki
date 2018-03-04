**Checkpoint: body mass index and friends_message python functions**

## Task 1

PyCharm and Python: how to create a new project, open python console, open terminal (optional). We will be going through this in class for the first half hour or so. Our main objective is to get hello world working, i.e. write a **module** containing:
```
print("hello world")
```
(Yep, python is boring compared to Java ...). A module is just a file containing Python statements and definitions. You can right click and run the above python program, but I suggest you also try importing. 

**Note on import**: when you import a module python is going to check for that file in any folders inside `sys.path` (you can type `sys.path` to see what this is). If you put your files in a different folder, for now you can use
```
import foldername.filename
```
and then to call the function, you use
```
foldername.filename.functionname()
```
which of course is tedious, so you can instead use
```
import foldername.filename as somename
```


Please don't forget to watch the videos on Python, and also to practice your coding on www.codingbat.com/python (or any other site you find useful). The official tutorial for Python 3 can be found here: https://docs.python.org/3/tutorial/, but it is very long and quite advanced. If you want to give it a go, I would say focus on Chapter 4 and 5.

**Built-in functions**

Python has a list of built-in functions that you can use. Some of the more useful ones are:
```
print(), len(), max(), min(), pow(), sorted(), range(), int(), str(), type()
```
and of course the constructor for the built-in types:
```
dict(), tuple(), list()
```
See the list here https://docs.python.org/3/library/functions.html for more information.




## Task 2


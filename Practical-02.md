https://github.com/sutantyo/comp249_2018_S1/wiki/

**Checkpoint: body mass index and friends_message python functions**

## Task 1

PyCharm and Python: how to create a new project, open python console, open terminal (optional). We will be going through this in class for the first half hour or so. Our main objective is to get hello world working, i.e. write a **module** containing:
```
print("hello world")
```
(Yep, python is boring compared to Java ...). A module is just a file containing Python statements and definitions. You can right click and run the above python program, but I suggest you also try importing. 

### list, dict, and tuple

Make sure you understand the difference between these three. `list` is basically an array (if you are used to Java), whereas `dict` is a map (which is probably new to you if you have only done 125). `dict` is going to be very important because we are going to use it a lot in web development. If you have heard of JSON, you probably know why.

The main reason to use `tuple` is that it is immutable. You should see why this is useful in the near future (hopefully). Note that string is also immutable. 

The coolest feature about python is that you can do slices easily using the ':' operator. 

References here: https://docs.python.org/3/tutorial/datastructures.html

### import

When you import a module python is going to check for that file in any folders inside `sys.path` (you can type `sys.path` to see what this is). If you put your files in a different folder, for now you can use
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

Notice that if you make changes to the code and call import again, it will not reload your code. You need to rerun the console (ctrl+F5 or click on the rerun button). Alternatively, you can use the `imp` package:
```
import imp
imp.reload(somename)
```

Finally, the final lines in `underage.py`
```
if __name__ == "__main__":
    print("Output of countUnderage([7,12,34]):")
    print(countUnderage([7,12,34]))
```
are there to ensure that those `print()` lines are only executed when someone calls the script from the terminal. I will explain this in class if anyone is interested.

Please don't forget to watch the videos on Python, and also to practice your coding on www.codingbat.com/python (or any other site you find useful). 

The official tutorial for Python 3 can be found here: https://docs.python.org/3/tutorial/, but it is very long and quite advanced. If you want to give it a go, maybe you can focus on Chapter 4 and 5 (and not that much further). Prioritise the videos from Steve and Diego.

### Built-in functions

Python has a list of built-in functions that you can use. Some of the more useful ones are:
```
print(), len(), max(), min(), pow(), sorted(), range(), type()
```
and of course the constructor for the built-in types:
```
dict(), tuple(), list(), int(), str()
```
See the list here https://docs.python.org/3/library/functions.html for more information.

### doctest

The `doctest` challenge is actually not very hard. You simply need to adapt what Steve has given to you in `underage.py`. Please see his video on testing. You can find more information here: https://docs.python.org/3/library/doctest.html


## Task 2

For this exercise, you need to read up on:

 - http://pwp.stevecassidy.net/bottle/python-webapps.html 
 - http://pwp.stevecassidy.net/bottle/templating.html

or the video at https://www.youtube.com/watch?v=HjfT58pdsMo

Make sure you install the bottle package: go to Preferences -> Project: <projectname> -> Project Interpreter, then add bottle (click on the + button).

https://github.com/sutantyo/comp249/wiki/

**Checkpoint: complete navigation bar layout using CSS**

## Task 1

PyCharm and Python: 

* how to create a new project 
* open python console, 

We will be going through this in class for the first half hour or so. Our main objective is to get hello world working:
```
print("hello world")
```
A python source code is called a module. 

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

## CSS and SASS (optional)

Steve's notes on CSS here: http://pwp.stevecassidy.net/web/intro-css.html

If you are keen, you can read up on what SASS is. It's basically a preprocessor for CSS and it's not too hard to install (well, if you're using a mac anyway). It makes CSS actually fun to code. I will explain in class if anyone's interested.

Here are some links for self-reading:

- https://sass-lang.com/guide
- https://scotch.io/tutorials/getting-started-with-sass

If I go through it in class, these are the commands that I will use (so probably won't make sense if you're not in class):

- install ruby:
```
> \curl -sSL https://get.rvm.io | bash -s stable
> . /Users/<your username>/.rvm/scripts/rvm
> rvm install ruby-2.4.1
```

- install SASS:
```
> gem install sass
```

- go to your css directory, and listens:
```
> sass --watch input.scss output.scss
```

Sample SCSS file:

```
$font-stack: Helvetica, sans-serif;

$peachpuff  : #ffda89;
$lavender   : #e6e6fa;
$white      : #fffff;


body{
  font: 100%, $font-stack;
  background-color: $white;
}

h1{
  font: $font-stack;
  color: $lavender;
}


nav {
  ul {
    margin: 0;
    padding: 0;
    list-style: none;
  }

  li { display: inline-block; }

  a {
    display: block;
    padding: 6px 12px;
    text-decoration: none;
  }
}
```

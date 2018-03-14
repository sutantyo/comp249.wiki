**checkpoint: complete the html page containing the nav bar (with some css)**

For this checkpoint, I recommend that you have a webserver running and serve the static html (e.g. your assignment 1) from it.

## Discussion

In groups of two or three, share your thoughts on what the right thing to do is with web content. Is it OK to use someone else's images in your web design? What if it's just for a COMP249 assignment? What about copying the design of another website - using their HTML structure and CSS stylesheet as a starting point for your design? How would you feel if someone else copied your design? 

Some free resources on the web:

- Lorem Ipsum generator: https://www.lipsum.com/
- https://pixabay.com (creative commons license)
- http://foter.com/ (attribution required)
- https://www.lifeofpix.com/

Don't use these for your assignment ... but you can probably copy the techniques used:

- https://html5up.net/
- https://templated.co/

For CSS:

- https://css-tricks.com/
- (if you think you know CSS ...**NOT FOR 249**): https://code.tutsplus.com/tutorials/the-30-css-selectors-you-must-memorize--net-16048

## Python

A few students were still struggling with Python, and if you do, I seriously hope that you spend some time practising. I noticed that the problem is not with Python syntax itself, but it is with general programming (Comp125 stuffs), so please practice writing codes at your own time. Once again I recommend http://codingbat.com/python. If you can finish all the questions there, you should be good for Comp249. 

Please note that we will be moving on to Javascript just before the break, so soon you will have to deal with two different languages. If you are behind with Python, it will only get harder. 

Steve put up a set of exercises (practice.py) for you to play with today. **Even if you are already comfortable with Python, complete it anyway.** It should take less than 5 minutes.

## List comprehension (optional)

If you are already comfortable with Python, but not an expert yet, you might want to check out list comprehension. The idea is to create a list based on some conditions. 

For example, in mathematics, I can write {x : x is an even integer, 1 < x < 11} to mean the set of integers between 1 and 11.  

You can write this in Python as so:
```
[x for x in range(2,11) if 1 < x < 11]
```
The syntax is generally:
```
[<expression> for <iterator> if <filter>]
```
Expression is whatever expression you want, e.g. if you want `x**2`. Iterator is an iterator through the set (for x in container) and filter is the condition you want to impose on x. You can have multiple variables as 
well, for example:
```
ss = [(1,2,3),(1,2,3)]
[a * b for a in ss[0] for b in ss[1] if a is not b]
```

Play around with this, and see if you can use list comprehension instead of for loop in some of the previous
questions. Here is a tutorial if you need one: http://www.pythonforbeginners.com/basics/list-comprehensions-in-python.

## Bottle

Make sure you know how routing works: https://bottlepy.org/docs/dev/routing.html. If you haven't done this last week, then you should try it today. 

For serving static files like css, you need to do something a little different: https://bottlepy.org/docs/dev/tutorial.html#tutorial-static-files

My route looks like this (will discuss in class):

```
@get('/css/<filename:re:.*\.css>')
def stylesheets(filename):
    return static_file(filename,root='assets/css/')
```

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
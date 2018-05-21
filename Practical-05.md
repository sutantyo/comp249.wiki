**checkpoint: pass all the test in test_model.py**

## MVC

This week you are going to create a full Bottle application with MVC (Model, View, Controller) pattern. 

MVC pattern is the most common pattern used in creating web applications (it was a common pattern in user 
interfaces). Roughly speaking, you divide your code into three parts:

1. The model (the data, sql)
2. The view (templates, html, how to display the data)
3. The controller (the code that controls the interaction between model and data)

The problem with defining MVC is that, different frameworks have a slightly different take on things. You are going to 
see different definitions, e.g. in a 249 video, I saw the [picture in wikipedia](https://developer.mozilla.org/en-US/Apps/Fundamentals/Modern_web_app_architecture/MVC_architecture):

![MVC Wikipedia](https://upload.wikimedia.org/wikipedia/commons/thumb/a/a0/MVC-Process.svg/200px-MVC-Process.svg.png)

From [Mozilla website](https://developer.mozilla.org/en-US/Apps/Fundamentals/Modern_web_app_architecture/MVC_architecture), I saw:

![MVC Mozilla](https://mdn.mozillademos.org/files/10097/basic-mvc.png)

From [rails](https://betterexplained.com/articles/intermediate-rails-understanding-models-views-and-controllers/), I saw what I am used to:

![MVC Rails](https://betterexplained.com/wp-content/uploads/rails/mvc-rails.png)

By the way, that last one is often referred to as Model-View-Presenter (MVP) pattern.

I personally think there is no one-definition of MVC, and there's no point being pedantic about it anyway. The important thing here is that you should partition your application into separate modules and that each module should have their own responsibility. In Bottle, this is:

1. View: the html templates (your .tpl files)
2. Model: the python file that talks to the database (model.py)
3. Controller: your route handler (main.py)

Your main task today is to create a controller that will get data from model.py and then pass it to the templates that it serves. 

### The View

You should start by making the view. I will leave this up to you, but the important elements are:

1. A text box for name
2. A list of checkboxes for the unit names
3. A list of items in the database (you might not be able to do this yet)

Video link: https://www.youtube.com/watch?v=Y-BGPjch7c4&feature=youtu.be - but I think you mostly know what to do, so you can just skim it.

### The Model

You need to fill up model.py. Refer to [[my notes last week | Practical 4#python-and-sqlite]] for more information on databases. It would even be better if you finish up database.py from last week for extra practice. 

Video link: https://www.youtube.com/watch?v=PCgP_i8Bvgs&feature=youtu.be - but again, I think it's faster to just jump straight to the exercise last week and this week. The notes I wrote should be enough. Once you know what's going on, you can reinforce your knowledge further by watching the video.


### The Controller

The View and the Model are two things that you have done in previous weeks, so they should be straightforward.
The Controller however is something completely new, and while you do not need to show me your controller, **you should really write one today!**

The main new thing here is that you need to connect to the model (i.e. the database), so in model.py you need to add a method to connect to the database (and return the connection):
```
def connect():
    db = sqlite3.connect(DATABASE_NAME)
    return db
```
By the way, I had some problems running the database due to my folder structure. When you run model.py, it should create the database comp249.db. Alternatively, you can do this from console, for example, I put all my files in the week5 directory, so here is what I did:
```
>>> import os
>>> import sqlite
>>> os.chdir("week5")
>>> db = sqlite3.connect("comp249.db")
```
I then created the tables:
```
>>> import week5.model as model
>>> model.create_tables(db)
```
You can also insert some values in the database from console for the next part. Of course if you want to recreate the database every time, then you can just call `create_tables` from `main.py`. 

Anyway, hopefully this now works from main.py:
```
import model

@app.route('/')
def main():
    db = model.connect()
    data = model.list_enrolments(db)
```

**Alternatively,** I thought of this method during the class: 
Create a route that handles database the table drop / creation:
```
@app.route('/create')
def create():
    db = model.connect()
    model.create_tables(db)
```
so now every time you head to `/create`, you clear the table and can start over.

Finally once the database is set up, we need to insert elements in the database, using the `add_enrolment` function. You should give a POST handler on `/units`, which then redirects to `/` (use `bottle.redirect`). 

In your html, make sure all the checkboxes have the same name, e.g. I called mine 'unit', and then use the following code:
```
for unit in bottle.request.forms.getall('unit'):
    model.add_enrolment(db,name,unit)
```

Experiment around with forms.getall to see what it actually does.
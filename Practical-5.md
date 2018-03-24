**checkpoint: pass all the test in test_model.py**

## MVC

This week you are going to create a full Bottle application with MVC (Model, View, Controller) pattern. 

MVC pattern is the most common pattern used in creating web applications (it was a common pattern in user 
interfaces). Roughly speaking, you divide your code into three parts:

1. The model (the data, sql)
2. The view (templates, html, how to display the data)
3. The controller (the code that controls the interaction between model and data)

The problem with defining MVC is that, different frameworks have a slightly different. You are going to 
see different definitions, e.g. in a 249 video, I saw the [picture in wikipedia](https://developer.mozilla.org/en-US/Apps/Fundamentals/Modern_web_app_architecture/MVC_architecture):

![MVC Wikipedia](https://upload.wikimedia.org/wikipedia/commons/thumb/a/a0/MVC-Process.svg/200px-MVC-Process.svg.png)

From [Mozilla website](https://developer.mozilla.org/en-US/Apps/Fundamentals/Modern_web_app_architecture/MVC_architecture), I saw:

![MVC Mozilla](https://mdn.mozillademos.org/files/10097/basic-mvc.png)

From [rails](https://betterexplained.com/articles/intermediate-rails-understanding-models-views-and-controllers/), I see what I am used to:

![MVC Rails](https://betterexplained.com/wp-content/uploads/rails/mvc-rails.png)

By the way, that last one is often referred to as Model-View-Presenter (MVP) pattern instead.

However, the important thing here is that you partition your application into separate modules with their own responsibilities, and in Bottle this is:

1. View: the html templates (your .tpl files)
2. Model: the python file that talks to the database (model.py)
3. Controller: your route handler (main.py)

Your Controller should talk to both the View and the Model. 
## Javascript 

* remember the anonymous function pattern that you should be using:
    ```
    (function() {
        // your code here
    })()
    ```
* make sure you load scripts at the end of the html (why?)
* the [test.js](https://gist.github.com/sutantyo/077f8cce427272c9affd33b97a528ae0) function I showed in class
* be careful of javascript quirks:
    * not sure if Steve mentioned this: you can modify objects
    * don't forget to use var, otherwise you will make that variable a global var 
    * remember that javascript is asynchronous 
    * use `===` and `!==`

## JQuery

* List of jquery functions: https://oscarotero.com/jquery/
* One reason to not use JQuery is [because it is slow](https://medium.com/@trombino.marco/you-might-not-need-jquery-a-2018-performance-case-study-aa6531d0b0c3) compared to using plain Javascript
* List of plain Javascript code to replace JQuery: http://youmightnotneedjquery.com/

## Checkpoint

* You can use codepen (https://codepen.io/) if you like
* A (hopefully) working [index.js](https://gist.github.com/sutantyo/7cd7777378e29c51d0f3d8e2bdcc20bd) from the lecture notes
* If you want my [main.py](https://gist.github.com/sutantyo/4e596d296cea3ab324f08d1d5e17f261) ...
* I think the 2nd part (change background colour) is easier, so you may want to do that one first. To change the background colour, you can use the [`css()`](http://api.jquery.com/css/) function
    ```
    $('body').css('background-color',value)
    ```
* For the first part, you basically need to create an `li` item that has a click listener (i.e. what happens
when user clicks on it). The JQuery function for this is [`click()`](https://api.jquery.com/click/), although
you can also use [`on()`](http://api.jquery.com/on/)
* You can create a JQuery html object like so:
    ```
    var toAdd = $('<li>' + thing + '</li>');
    ```
    which you can then append to the list, after adding a click listener
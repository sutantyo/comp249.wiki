## Javascript
<script>alert(1)</script>
<h1>Hello</h1>

* repeating from last week, in case I didn't get to talk about it
    ```
    (function() {
        // your code here
    })()
    ```
* if the above code ensures that the variables in your javascript file do not pollute the namespace, then what do we actually do if we want to make the variables visible?
* what is the difference between `$(window)` vs `window`? 
* which one runs first, `index.js` or `model.js`?
* what is `window.app`?  
* what is `window.app.model`?
* how does `$(window).on('dataChanged', function(){...})` work?
* understand `getData()` function, particularly `self = this`
* understand how swapi works:
    * `https://swapi.co/api/films/`
    * `https://swapi.co/api/films/4`
    * `https://swapi.co/api/people/1/`
    * `https://swapi.co/api/vehicles/14/`
* understand how `$.get` works (you can alternatively use `$.ajax`)
* understand how you send the `dataChanged` event


## Checkpoint

The checkpoint is probably going to be the hardest thing you will need to do in 249 so far. 
There are two major features you need to implement, which breaks down to three tasks.

The first feature to add information about the release date and director. It is SIGNIFICANTLY easier than the second feature, so you should try to do this as fast as you can (just continue the code in index.js)

The second feature requires you to add a function in `model.js`, and then modifying `index.js` to add a button that calls the function you added. Follow the instructions in the workshop notes. 

## Advanced Javascript

* I don't think you need to know that much about prototyping in Javascript (i.e. how Javascript implements object-oriented programming), but since there are traces of this in the workshop, and maybe the assignment, it might be worth going over it 
* Here is a bit of reading if you want to know more about prototyping in Javascript: [Protoypes in Javascript](https://hackernoon.com/prototypes-in-javascript-5bba2990e04b), or for something even more detailed: [Javascript. The Core](http://dmitrysoshnikov.com/ecmascript/javascript-the-core-2nd-edition/#prototype)
* The concepts I should mention during class:
    * A javascript object is just a collection properties, and a single prototype object
    * What a constructor looks like 
    * What is an object prototype 
    * What is __proto__ 

The code I am going to show (if you want to try yourself):
```javascript
function Student(first,last){
    this.firstName = first
    this.lastName = last
    this.printName = function(){
        console.log(this.firstName + ' ' + this.lastName)
    }
}

Student.prototype.showName = function(){
   console.log(this.firstName + ' ' + this.lastName)
}

Student.prototype.university = "Macquarie University"
```



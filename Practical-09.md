## Javascript

* repeating from last week, in case I didn't get to talk about it
    ```
    (function() {
        // your code here
    })()
    ```
* if the above code ensures that the variables in your javascript file do not pollute the namespace, then what do we actually do if we want to make the variables visible?
* **trivia**: `$(window)` vs `window` 

## Checkpoint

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



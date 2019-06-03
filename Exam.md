## History of the web
## HTTP, URLs 
- Q2, 2018
- Make sure you remember GET and POST requests
    ```
    GET /~steve/form.html?name=Steve+Cassidy&interests=nothing HTTP/1.1
    Host: localhost
    Connection: keep-alive
    Referer: http://ilearn.mq.edu.au
    Cookie: UserTrack=63B08C38

    POST /~steve/form.html HTTP/1.1
    Host: localhost
    Cookie: UserTrack=63B08C38

    name=Steve+Cassidy&interests=nothing
    ```
- Make sure you remember the reply:
    ```
    HTTP/1.x 200 OK
    Content-length: 1334
    Content-type: text/html
    Set-Cookie: session=123
    ```
- Here is redirect:
    ```
    HTTP/1.x 301 Moved Permanently
    Location: http://www.ics.mq.edu.au/~cassidy/
    Content-Length: 242
    Content-Type: text/html
    ```
- Some codes you need to know: 403 (Forbidden), 404 (Not Found), 405 (Method not Allowed), 301 Moved Permanently, 200 (OK), 500 (Internal Server Error)
## HTML and CSS and the Document Object Model
- Understand how to write a DOM tree (Q5, 2018). Don't forget 'text'!
- CSS selectors:
  - #id-selector, .class-selector, element-selector (h1, a, li, etc)
  - `li a.pick` (all li elements that has an a sub-element with class .pick)

## Forms - in HTML, requests in HTTP and handling them in Python
## Architectures - Model View Controller

- How would you structure your application in an MVC pattern (e.g. with Assignment 3):
    - index.html as the template using handlebar (put all html here and use handlebar)
    - model.js as the model (everything to do with data)
    - script.js as the controller that controls the interaction
- How about for Assignment 2 (just using python) - Q4, 2018:
    - index.html as the view
    - model.py as the model
    - main.py as the controller

## Javascript
- Remember the anonymous function wrapper that we used and why:
  ```  
  (function() {
      // privateData scope is within this anon function
      var privateData;
      // everyone can access window.publicdata
      window.publicdata = privateData;
  })()
  ```
- How to write listeners
  ``` 
  $(".element").click( function(event){
     event.preventDefault();
     $.post( 
       { url: 'http://example.org',
         success: function(){ ... },
       }
     );
  })
  ```
- Windows events (`on` listener)
- How to do object-oriented Javascript
  ```
  function Model(){
     this.data = [];
  }

  Model.prototype.getData = function(){ ... }
  // export it
  window.Model = Model;
  ```

## JSON and XML data formats, web APIs
## Ajax and front-end Javascript style web applications
## Deploying a web application
## Mobile design and responsive page layouts

## Security and privacy + Cookies
- XSS (HTML sanitising)
- Password management 
- Cookies and tracking


## Other topics:

### Web scraping
- how do you stop people from scraping your website?
- screen scraping: scraping structured data from the HTML designed to be displayed on screen.
- robots.txt




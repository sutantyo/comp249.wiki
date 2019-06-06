Disclaimer: these are notes compiled during Week 13 Comp249 classes, and I have no idea whether or not these topics will be in the exam. 

## History of the web
- Web 2.0 (Q3, 2018)
- Understanding basics of web and web design (Part B - Q2, 2016)

## HTTP, URLs
- URL (Q5, 2016) 
- What happens when a HTTP request is made (Q1, 2018)
- How bottle handles HTTP requests (Part B - Q7, 2016)
- Difference between GET and POST (Part B - Q1, 2016)
- Make sure you remember GET and POST requests (Q2, 2018)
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
- Understand how to write a DOM tree (Q5, 2018) (Q8, 2017). Don't forget 'text'!
- CSS selectors:
  - #id-selector, .class-selector, element-selector (h1, a, li, etc)
  - `li a.pick` - all a elements with class .pick inside an li element
- Where to put CSS code (Part B - Q3, 2016)

## Forms - in HTML, requests in HTTP and handling them in Python
- See Assignment 2
- ```
    <form action='/cart' method='POST>
        ....
    </form>
  ```
- For GET requests: `request.query`, and for POST requests: `requests.forms`

## Architectures - Model View Controller

- How would you structure your application in an MVC pattern (e.g. with Assignment 3):
    - index.html as the template using handlebar (the template is still in the html)
         - Think about the designer who has to provide CSS for your html; if the html was dynamically generated inside script.js, then the designer would need to look at your javascript as well. Using handlebars, the template for the dynamically generated component is still shown in the html file
    - model.js as the model (everything to do with data)
    - script.js as the controller that controls the interaction
- How about for Assignment 2 (just using python) (Q4, 2018), (Part B - Q4, 2016)
    - index.html as the view
    - model.py as the model
    - main.py as the controller

## Javascript
- 
- Q6, 2018: remember the anonymous function wrapper that we used and why:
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
- how would you structure your data (Q12, 2018) (Q7, 2017)
- ```
    { name: 'thomas', data: {id: 1, callsign: 'ace'} }
  ```
- ```
    <name> thomas </name>
    <data>
        <id> 1 </id>
        <callsign> ace </callsign>
    </data>
  ```
## Ajax and front-end Javascript style web applications
- advantages of front-end architecture (Q7, 2018):
    - better user experience (less waiting than having to reload web page)
    - simpler back-end (generic JSON data store)
    - easier to use multiple back-end service (separation of concern)
    - the norm these days
- ajax behaviour (Part C - Q5, 2016)
- see Javascript topic

## Mobile design and responsive page layouts
- See notes on [Mobile Web Development](http://pwp.stevecassidy.net/advanced/mobileweb.html)
    - separate mobile website, graceful degradation/progressive enhancement
    - responsive design (Q11, 2018, use CSS media queries - browser detection)
    - mobile device capability (lower screen resolution, touch-based interaction)

## Deploying a web application
- See notes on [Deploying Web Applications](http://pwp.stevecassidy.net/advanced/deployment.html)
- Apache, Nginx (not sure you need to know about Async Web Server, FastCGI, WSGI)
- Content Delivery Networks
- Database choice (SQL vs NoSQL)
    - Difference: imagine storing data about students and the subjects they're doing using SQL (use three tables: students, subjects, and enrollments to store the student-subject relations) vs using
NoSQL (JSON, each student has an array of subjects) 
- User management (see password management below)
- Deployment options:
    - use your own computer
    - use a shared hosting service (i.e. hire a server, AWS EC2) - have control of the server
    - use PaaS (Platform as a Service) like Google AppEngine, Amazon Elastic Beanstalk - can only upload app
- Not sure about [Deploying Python App](http://pwp.stevecassidy.net/advanced/virtualserver.html), but might be worth reading about port forwarding

## Security and privacy + Cookies
- Multi-step transactions (Part B - Q6, 2016)
- Cookie management (Q1, 2017)
- Session management (Q2, 2017)
- XSS (HTML sanitising)
    - to protect against XSS (Q9, 2018): use Markdown, white-listing, black-listing (filtering)
    - attacks with XSS (Q3, 2017): capture cookies, password capture, make purchases, requests to other sites
- Password management (Q10, 2018), third-party authentication (Google, Facebook logins)
- Cookies and tracking (Q8, 2018)
- CSRF (not sure if relevant) (Part C - Q6, 2016)

## Other topics:

### Web scraping
- http parser (Part C - Q1, 2016)
- how do you stop people from scraping your website?
- screen scraping: scraping structured data from the HTML designed to be displayed on screen.
- robots.txt

### Usability
- see notes on usability (Part C - Q4, 2016), some links on W10 Workshop
- Q5-6, 2017 (not that relevant because it's based on 2017 assignment)




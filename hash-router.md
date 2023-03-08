


### How did i implement it in my code?
The  code defines  a function called onRouteChanged that handles changes to the URL hash (the part of the URL after the # symbol). It also imports a function called insertTemplate from a module located at "./views/template.js".

When onRouteChanged is called, it first logs the string "window.location.hash" to the console. This is just a debugging statement and doesn't affect the functionality of the function.

Next, it gets the current URL hash using window.location.hash, and selects the element with the ID "router-view" using document.getElementById. If this element doesn't exist, the function throws a ReferenceError.

Then, the function uses a switch statement to determine what to do based on the value of the URL hash. If the hash is "#Home", the function redirects to the "index.html" page. If the hash is "#About", the function calls the insertTemplate function with the argument "about", waits for it to return a promise with the HTML content of the template, and sets the innerHTML property of the "router-view" element to the template's HTML. If the hash is anything else, the function sets the innerHTML property of the "router-view" element to a 404 error message.

Finally, the function exports itself using export default, which makes it available for other modules to import and use.

<img width="347" alt="image" src="https://user-images.githubusercontent.com/90154152/223736032-9b7392ad-b621-4c82-9f53-a90bab7d7333.png">



### Notes i made on hash routing:pen:

###  What is a Hash router 

The hash part of a url points to a spe3cific resource in the webpage. It is a router that does   not rely pn the History Api , but rather on the hash URL of your website. 

Routie 
To be able to use has router you need to download a js library called Routie. It is designed for scenarios when push state is not an option 

### Three ways of  calling routie

* Basic way: 

      routie('users', function() {
    
        });

 
1. Defining multiple routes:

    routie({
        'users': function() {

        },
       'about': function() {
        }
       });

1. Triggering manually: 

        routie('users/bob');  //window.location.hash will be #

Implementing hash router 

Example :html 

      <html>
         <body>
            <a href="#home">Home</a>
            <a href="#about">About</a>
            <script src="script.js"></script>
          </body>
       </html>

 Js: 

        function onRouteChanged() {
             console.log("Hash changed!");
        }

         window.addEventListener("hashchange", onRouteChanged);




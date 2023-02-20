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

### Implementing the routing 

 window.location.hash property get the value of the current route 

        function onRouteChanged() {
         console.log(window.location.hash);
        }



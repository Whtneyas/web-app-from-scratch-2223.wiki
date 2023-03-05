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


### How did implement it in my code?

 In the beginning I didn't have any navigation link to be able to implement this has routing so I created a homepage link and an about page which directs you to the home and about page. 

<img width="502" alt="image" src="https://user-images.githubusercontent.com/90154152/222977651-d7e705b2-ec69-4c9a-8fab-ca9442e309d1.png">



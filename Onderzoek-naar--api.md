

### API - Web Design Quotes 

Since the tribe api wasn't working like expected. I decided to look for an api of my interest. I found an a bible api . I didn't want use the whole bible api because that was a lot of data so i decided to choose a book in the Bible and that is the book of romans. 

This is the api : https://bible-api.com/romans%201,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16

### The code 
The fetchBiblequotes uses the fetch api tot retrieve a list of BIble verses from the api. If the request is successful, the function saves the fetched quotes to an array called bibleQuotes, selects the first verse from the array, displays it using the displayBibleQuote function, and updates the index to the next verse in the array.If the request is not successful, an error is thrown and the displayErrorMessage function is called.If the request is not successful, an error is thrown and the displayErrorMessage function is called.

The code also selects a button element from the HTML document and adds a click event listener to it. When the button is clicked, the code checks if there are any quotes already in the bibleQuotes array. If there are, the next verse in the array is displayed and the index is updated. If there are no quotes in the array, the fetchBibleQuotes function is called to fetch new quotes from the API.



<img width="381" alt="image" src="https://user-images.githubusercontent.com/90154152/223978165-e3589fd9-e301-48f8-8364-8657a3ce34d5.png">
















### NOTES I MADE FOR MYSELF 
 - Promise-> Async

 Fetch methode maakt gebruikt van promises.

***


**Wat is een js promise?**

   Een beloofd gemaakt voor de toekomst 

***

**States van promise**

* pending
* fullfilled 
* rejected 


***

**.THEN .CATCH**

.then .catch  worden uitgevoerd alleen als de promise fulfilled of rejected is.


***

**XML HTTP  REQUEST**

Object dat in je browser beschikbaar is . 


***


**XXML request aanmaken**

`const request = new XXMLHttpRequest() `- hier zit een object


***


**Bepaalde methodes uitvoeren**

* open - data aanroepen
* onload - 
* onerror - error 
* send - data versturen


***


**Callback functie**

Wordt uitgevoerd als het geladen is . Bijvoorbeeld als je een click handle hebt wordt het uitgevoerd alleen als het geklikt is.


***


**callback hell**

Als je steeds meer request eraan koppelen. New request kun altijd in de .then methode doen


***

### CHAINING API - NERD SESSIE 
promise.all 
new promise maken 

map en for each 
map:maakt een nieuwe array aan 

 


###  Bronnen gebruikt
* [Working with JSON](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/JSON)


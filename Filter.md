Filter 

I wanted to  add a filter feature  to my application but unfortunately it couldn't work. I wanted to filter the verses and chapters so that the user can filter through the book of romans without always having to click on the next button. 


This is the code; 

What id did here is, i first defines the function filterBibleQuotes() that filters the array of the bible wuotes on the selected chapter and  verse. With the document.getElementID() method , I  retrieved the references to the the HTML select elements using their value properties.

The filterBibleQuotes() function retrieves the currently selected chapter and verse values from the chapterFilter and verseFilter elements using their value properties.

Next, the function filters the bibleQuotes array of objects based on whether each quote's chapter and verse properties match the selected chapter and verse, respectively. The filtered quotes are then stored in a new filteredQuotes array.

Finally, the function sets the currentIndex variable to 0 and calls the displayBibleQuote() function with the first quote in the filteredQuotes array to display it.

The last two lines of code add event listeners to the chapterFilter and verseFilter elements that call the filterBibleQuotes() function whenever the user changes the selected value. This allows the quotes to be filtered and displayed in real-time as the user makes their selection.

This code is then to be imported to the api file . But unfortutenatey it didn't work and i don't know the reason for that. 

<img width="374" alt="image" src="https://user-images.githubusercontent.com/90154152/223759791-f31c5797-9ca2-4dc9-b8e1-63d0a099b913.png">

<img width="592" alt="image" src="https://user-images.githubusercontent.com/90154152/223760170-942c8aed-aafa-4d0d-bf31-e21ff9646592.png">


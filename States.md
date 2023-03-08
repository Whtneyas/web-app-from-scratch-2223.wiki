
## Loading state

 The loading states begins when the user opens the app. The user then sees a button which that says loading. 

 The startLoading() function sets the disabled attribute of the nextBtn button to true, which disables the button and prevents it from being 
 clicked. It also changes the button text to "Loading....", which gives the user a visual indication that some action is in progress.

 The stopLoading() function does the opposite of startLoading(). It removes the disabled attribute from the nextBtn button, which enables it 
 again. It also changes the button text back to "next", which informs the user that the loading has finished and the button is usable again.


 
<img width="443" alt="image" src="https://user-images.githubusercontent.com/90154152/223747419-1701edcf-ddb4-4bca-acab-0eb3ec7300dc.png">


The startloading()  and  stoploading() function are then been imported into the api file. 



## Error state 🔴 

I was thinking of a way to add an error state to my app since my filter function didn't work. My motive was to implement the error in the filter so when the user filter for a chapter or verse that is not available then it gives a error message telling the user that the chapter or verse isn't available 

I thought of another idea of adding an error state to my application. So, the idea is when the something goes onw the api or when there is a problem with the loading of the data. The user then gets an error message that says the quotes "failed to load quotes please try again later"


<img width="776" alt="image" src="https://user-images.githubusercontent.com/90154152/223749836-9d2f4474-1454-403a-8677-10b80bab0b6a.png">



## The code 🔢 

I created a p element susing the createElement method and appended it to and with the classList method i added a class to it to be able to style the element in my style.css file. I could have styled it in js file but i think styling it in the style.js file makes it more organised. I set the text of the p element using the the text property and inserted the error message element after the button element using the parentNode.parentNode.insertBefore method. 


<img width="512" alt="image" src="https://user-images.githubusercontent.com/90154152/223750064-6170821d-35be-49ad-8152-f6611e30b554.png">

 
 
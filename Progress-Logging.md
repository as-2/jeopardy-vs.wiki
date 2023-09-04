## September 4
I have downloaded the extension called "Serial Monitor", which allows me to view the serial from VS Code, but I'm not sure if my code is able to read this output, so I need to do more research on what exactly the capabilities of this extension are.

Added trial-arduino-comm, which is able to receive data when a button is pressed via the Serial Port, but the data is transmitted as unreadable arrays and weird bits and stuff, so I now am going to try using the parser again.

## September 1
I finally downloaded Node.js because it seemed necessary in order to communicate with the Serial port (for the Arduino). However, it seems like with one Javascript file, I can only either communicate with the local server OR Node.js, so I'm not too sure what I'm going to do about that yet.

## August 29
**MOVED!!** somewhere between the last post and this one, I moved this to jeopardy-vs, since I also moved this whole program from Pycharm to VS Code, as there is just zero Python going on here, and VS Code is much nicer with the language that I am using. This wiki is nice and has some content on it tho. Will have to copy stuff over. 

Anywho I'm trying to actually have it present 5 random clues, so I asked ChatGPT since I'm quite horrible at Javascript, but it would just run and keep running and make Chrome freeze (fetchRandomCategories1). So instead I started making changes to it (fetchRandomCategories2). And also tried to use price values by just assigning them in ascending order. Anywho, now I'm trying to run the original method function thing and it won't even work. At first I had to add `mode: 'no-cors'`, but now it just says that my call is invalid or something in the fetch call itself. So I'm going to go back and make sure I didn't change anything about the original fetchCategories cuz I want _something_ to work!

## August 19
I simply add the desired url end to see what I want.
For example, to see 80 categories, I just do "https://jservice.io/api/categories?count=80" or something like "https://jservice.io/api/categories?offset=24000&count=10" if I wanted an offset

For categories, I can safely use up to an offset of 24000 with a count of 100 to get categories! So offset can be a random value between 0 and 24000 and then it can randomly select 6 categories that each have a clue count of at least 5 from there.

So I'd say like get a random value between 0 and 24,000 to get the offset, then pick like 100 clues (or could just be like 50) and then start an array with the category ids. Randomly select a categories from this subset, check if their clue count >= 5 and check that it's not already in the category array; if it passes these two conditions, then add them into the array and keep adding until you get the 5 necessary for jeopardy (or double jeopardy). Maybe if it equals 5, then just accept this whole category immediately in its order, since I believe they are generally organized from least to greatest value.

For actually selecting the clues, perhaps have a dictionary for each category with a key value of the desired monetary values (200, 400, 600, 800, 1000). Wait no. For some of the older questions, they had different values (for example, the lowest was $100 instead of $200). So I suppose each one can be an alternative like if they were 100 or 200, then that can be the lowest one? If that makes sense.

As for Daily Double questions, we can worry about that later haha! For now, it can just be like null questions or something...or...idk just hope and pray you don't get one with a null value haha. Or if it says "null" then we can see which value is missing and then use that value...or...idk tbh LMAO.

CHANGES I'M MAKING TO THE REFERENCE VIDEO
* adding double jeopardy and final jeopardy
* adding score display for all three players
* instead a text box for answer input, there will just be 7 buttons for the host to use (2 for each contestant if one of them got it correct/incorrect, as well as 1 button if no one responds
* ACTUALLY DISPLAY the category while also displaying the question lmao
# Helper Functions Blocks 

## Existing and Present element  
Waits until the timeout to check if exist an element and return True or False depending on whether it exists or not.  
The element identifier can be  [DOM](https://tagui.readthedocs.io/en/latest/main_concepts.html#dom)(string), [XPath](https://tagui.readthedocs.io/en/latest/main_concepts.html#xpath)(string), [Image](https://tagui.readthedocs.io/en/latest/main_concepts.html#image)(string) identifiers.    
Immediately return if the element exists or not at the moment. return True or False accordingly.  
The element identifier can be  [DOM](https://tagui.readthedocs.io/en/latest/main_concepts.html#dom)(string), [XPath](https://tagui.readthedocs.io/en/latest/main_concepts.html#xpath)(string), [Image](https://tagui.readthedocs.io/en/latest/main_concepts.html#image)(string) identifiers.   
![image](https://user-images.githubusercontent.com/88389254/153379244-3b0a63bd-51d0-4927-8066-120c1beaa8ee.png)

## Count element   
Returns the number of elements matching the identifier specified as an integer       
![image](https://user-images.githubusercontent.com/88389254/153377623-75c73b48-0be6-4f72-a6af-d8e6abf8b190.png)

## Write in the clipboard   
Text onto the clipboard, if no text is input the clipboard text is returned. can be used with the [Keyboard Key] block to perform a copy and paste, which is faster than typing a text using the Keyboard Key block.      
![clipboard](https://user-images.githubusercontent.com/88389254/153376384-dedb535f-93f4-41a2-8147-c8545542ddd7.png)  

## Get Text 
Extracts text between 2 provided anchors from the given text, left and right and returns it into a variable.     
![image](https://user-images.githubusercontent.com/88389254/152962977-7a09daf2-b413-4348-86f3-e98da1e19f6c.png)

## Delete character  
cleans data by removing provided character(s) from given text.     
![image](https://user-images.githubusercontent.com/88389254/152962216-d61ce848-fe1e-4fe6-bd2b-2cb15ca386c5.png)

## Mouse Coordinates  
Coordinate mouse: Returns the x, y coordinates of the current mouse position.   
X Coordinate mouse: returns the x coordinate of the current mouse position as a number  
Y Coordinate mouse: returns the y coordinate of the current mouse position as a number      
![image](https://user-images.githubusercontent.com/88389254/153376899-d997e3f9-3698-47d5-99c1-9d6fad2898c1.png)

## Page title and text
Page title: Returns the title of the current web page as a string       
Text content: Returns all text content of the current web page as a string    
![image](https://user-images.githubusercontent.com/88389254/152959974-5f8c720a-7883-4b2b-92bd-1a3241feec85.png)

## Timer 
Return time elapsed in sec between calls as a float number.   
![image](https://user-images.githubusercontent.com/88389254/152960844-5b53fd46-aec8-4d94-8eea-02988135428e.png)

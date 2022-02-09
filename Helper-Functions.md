# Helper Functions Blocks 

## Existing and Present element  
Waits until the timeout to check if exist an element and return True or False depending on whether it exists or not.  
The element identifier can be  [DOM](https://tagui.readthedocs.io/en/latest/main_concepts.html#dom)(string), [XPath](https://tagui.readthedocs.io/en/latest/main_concepts.html#xpath)(string), [Image](https://tagui.readthedocs.io/en/latest/main_concepts.html#image)(string) identifiers.  
> r.exist('(//*[@class="order-item"])[1]//*[@class="item-pic"]')   
Immediately return if the element exists or not at the moment. return True or False accordingly.  
The element identifier can be  [DOM](https://tagui.readthedocs.io/en/latest/main_concepts.html#dom)(string), [XPath](https://tagui.readthedocs.io/en/latest/main_concepts.html#xpath)(string), [Image](https://tagui.readthedocs.io/en/latest/main_concepts.html#image)(string) identifiers.
_Example_  
> r.present('Out of stock')  

![image](https://user-images.githubusercontent.com/88389254/152960672-f0a848b8-759e-49f5-a608-e03b3cb299a9.png)

## Count element   
Returns the number of elements matching the identifier specified as integer   
_Example_   
> rows = r.count('table-rows')  

![image](https://user-images.githubusercontent.com/88389254/152960437-ab849f97-6c97-416f-a43f-9a764e0bee48.png)

## Write in the clipboard   
Text onto the clipboard, if no text is input the clipboard text is returned. can be used with the [Keyboard Key] block to perform a copy and paste, which is faster than typing a text using the Keyboard Key block.   
_Example_   
> Put the text use keyboard to copy.   
> r.clipboard('hello world')  
> r.keyboard(‘[ctrl]v’)  

![image](https://user-images.githubusercontent.com/88389254/152961778-6f046680-4dc1-4db7-891b-3a0075f480c9.png)

## Get Text 
Extracts text between 2 provided anchors from given text, left and right and returns it into variable.   
_Example_   
> pdf_text = 'Name: John State: Texas City: Plano Contact: ...'  
> name = r.get_text(pdf_text, 'Name:', 'State:')  
> state = r.get_text(pdf_text, 'State:', 'City:')  
> city = r.get_text(pdf_text, 'City:', 'Contact:')  

![image](https://user-images.githubusercontent.com/88389254/152962977-7a09daf2-b413-4348-86f3-e98da1e19f6c.png)

## Delete character  
cleans data by removing provided character(s) from given text.  
_Example_   
> pdf_text = 'Name: John State: Texas City: Plano Contact: ...'   
> text = r.del_chars(pdf_text,'\\n\\t:')  

![image](https://user-images.githubusercontent.com/88389254/152962216-d61ce848-fe1e-4fe6-bd2b-2cb15ca386c5.png)

## Mouse Coordinates  
Returns the x, y coordinates of the current mouse position.   
Returns the x coordinate of the current mouse position as a number  
Returns the y coordinate of the current mouse position as a number 
_Example_   
> Move the mouse to the current x coordinate of the mouse plus 300 on the horizontal axis   
> r.hover(r.mouse_x() + 300, r.mouse_y())    
![image](https://user-images.githubusercontent.com/88389254/152960158-30e12713-1f8b-4312-8f1e-9b002f15f86e.png)

## Page title and text
Returns the title of the current web page as a string   
Returns all text content of the current web page as a string
![image](https://user-images.githubusercontent.com/88389254/152959974-5f8c720a-7883-4b2b-92bd-1a3241feec85.png)
## Timer 
Return time elapsed in sec between calls as a float number.
![image](https://user-images.githubusercontent.com/88389254/152960844-5b53fd46-aec8-4d94-8eea-02988135428e.png)

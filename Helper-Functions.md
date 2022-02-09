# Helper Functions Blocks 

### r.exist(_element_identifier_), present(_element_identifier_)  
The following block contains different function calls for rpa, which are:  
* **exist**(_element_identifier_): Waits until the timeout for an element to exist and returns  
* **present**(_element_identifier_): immediately return if the element exists or not at the moment   
_element_identifier_ can be  [DOM](https://tagui.readthedocs.io/en/latest/main_concepts.html#dom)(string), [XPath](https://tagui.readthedocs.io/en/latest/main_concepts.html#xpath)(string), [Image](https://tagui.readthedocs.io/en/latest/main_concepts.html#image)(string) identifiers.  

_Example_  
> r.present('Out of stock')  
> r.exist('(//*[@class="order-item"])[1]//*[@class="item-pic"]')  

![image](https://user-images.githubusercontent.com/88389254/152960672-f0a848b8-759e-49f5-a608-e03b3cb299a9.png)

### r.count(_element_identifier_)  
The following block gets the number of elements matching the identifier specified as integer   
_Example_   
> rows = r.count('table-rows')  

![image](https://user-images.githubusercontent.com/88389254/152960437-ab849f97-6c97-416f-a43f-9a764e0bee48.png)

### r.clipboard(_text_to_put_)  
The following block puts text onto the clipboard, if _text_to_put_ omited returns the clipboard text  
_Example_   
> Put the text use keyboard to copy.   
> r.clipboard('hello world')  
> r.keyboard(‘[ctrl]v’)  

![image](https://user-images.githubusercontent.com/88389254/152961778-6f046680-4dc1-4db7-891b-3a0075f480c9.png)

### r.get_text(_source_text, left, right, count = 1_)  
The following block extracts text between 2 provided anchors from given text, left and right   
_Example_   
> pdf_text = 'Name: John State: Texas City: Plano Contact: ...'  
> name = r.get_text(pdf_text, 'Name:', 'State:')  
> state = r.get_text(pdf_text, 'State:', 'City:')  
> city = r.get_text(pdf_text, 'City:', 'Contact:')  

![image](https://user-images.githubusercontent.com/88389254/152962977-7a09daf2-b413-4348-86f3-e98da1e19f6c.png)

### r.del_chars(_source_text, characters_)  
The following block cleans data by removing provided character(s) from given text.  
_Example_   
> pdf_text = 'Name: John State: Texas City: Plano Contact: ...'   
> text = r.del_chars(pdf_text,'\\n\\t:')  

![image](https://user-images.githubusercontent.com/88389254/152962216-d61ce848-fe1e-4fe6-bd2b-2cb15ca386c5.png)

### r.mouse_xy(), r.mouse_x(), r.mouse_y()  
The following block contains different function call for rpa, which are:  
* **mouse_xy**(): gets the x, y coordinates of the current mouse position.   
* **mouse_x**(): gets the x coordinate of the current mouse position as a number  
* **mouse_y**(): gets the y coordinate of the current mouse position as a number 
  
_Example_   
> Move the mouse to the current x coordinate of the mouse plus 300 on the horizontal axis   
> r.hover(r.mouse_x() + 300, r.mouse_y())   

![image](https://user-images.githubusercontent.com/88389254/152960158-30e12713-1f8b-4312-8f1e-9b002f15f86e.png)

### r.title(), r.text()  
The following block contains different function call for rpa, which are:  
* **title**(): gets the title of the current web page as a string  
* **text()**: gets all text content of the current web page as a string 

![image](https://user-images.githubusercontent.com/88389254/152959974-5f8c720a-7883-4b2b-92bd-1a3241feec85.png)

### r.timer()
The following blocks return time elapsed in sec between calls as a float.

![image](https://user-images.githubusercontent.com/88389254/152960844-5b53fd46-aec8-4d94-8eea-02988135428e.png)

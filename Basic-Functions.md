# Basic Functions Blocks 
These are the blocks that are needed for the most simple automation processes, such as web access and visual automation. 
 
## Open URL   
The following block goes to the web URL input in the text field, if no parameter is input it returns the URL of the current page. 
 
r.url(‘https://www.statista.com/statistics/249396/top-youtube-videos-views/’)  

![image](https://user-images.githubusercontent.com/88389254/152947827-0a94cbde-f58b-4f02-aedd-85e9ffbc097a.png)   
	
## r.click(_element_identifier_) 
Performs Left clicks on the identifier, which can be an image on the screen, coordinate of point location on the screen etc.  
## r.rclick(_element_identifier_)
Perfoms Right clicks on the identifier, which can be an image on the screen, coordinate of point location on the screen etc. 
## r.dclick(_element_identifier_)
Performs Double left-clicks on the identifier, which can be an image on the screen, coordinate of point location on the screen etc.
## r.hover(_element_identifier_) 
Moves mouse cursor to the identifier, which can be an image on the screen, coordinate of point location on the screen etc. 

Identifier_ can be [DOM](https://tagui.readthedocs.io/en/latest/main_concepts.html#dom)(string), [XPath](https://tagui.readthedocs.io/en/latest/main_concepts.html#xpath)(string), [Point](https://tagui.readthedocs.io/en/latest/main_concepts.html#point)(integer), [Image](https://tagui.readthedocs.io/en/latest/main_concepts.html#image)(string)  


> r.click (‘#mainconcepts’)    
> r.dclick (‘//nav/div/div[2]/ul/li[4]/ul/li[1]/a’)    
> r.rclick(500,200)    
> r.hover (‘button.png’) 

![click_snip](https://user-images.githubusercontent.com/88389254/152949455-873e077c-8bea-4184-bdcf-70faf25cc4e1.png)      

## Web Input  
Types a text into a web input location. the text can be associated with keyboard keys to perform a certain before or after you enter the text. For example, you can use [clear] to clear the field and [enter] to hit the Enter key.    
_Example_ 
> r.type(‘//input[@name="search"’]’,  ‘[clear]John Wick[enter]’)   
![type_snip](https://user-images.githubusercontent.com/88389254/152951073-379fc2c0-b60b-44dc-b555-3618c18aa66e.png)   

## r.select(_element_identifier, option_value_) 
The following block selects a dropdown option in a web input.  
The _element_identifier_ can be [DOM](https://tagui.readthedocs.io/en/latest/main_concepts.html#dom)(string), [XPath](https://tagui.readthedocs.io/en/latest/main_concepts.html#xpath)(string), [Point](https://tagui.readthedocs.io/en/latest/main_concepts.html#point)(integer)   
The _option_value_ can be text or point.  
_Example_  
> r.select('#agent5’, ‘leo’)  

![image](https://user-images.githubusercontent.com/88389254/152953722-0c26f03f-3f2e-4e40-9a61-02a97a96610f.png)

## Read  
Read the text or value and return it content. when the element input is a Region or Image identifier, TagUI uses OCR (Optical Character Recognition) to read the characters from the screen.   
_element_identifier_ can be [DOM](https://tagui.readthedocs.io/en/latest/main_concepts.html#dom)(string), [XPath](https://tagui.readthedocs.io/en/latest/main_concepts.html#xpath)(string), [Image](https://tagui.readthedocs.io/en/latest/main_concepts.html#image)(string), [Region](https://tagui.readthedocs.io/en/latest/main_concepts.html#region)(x1,y1)(x2,y2)     
_Example_  
> r.read(frame.png)  
> r.read(500, 200, 600, 400)  

![image](https://user-images.githubusercontent.com/88389254/152953038-60d27e9c-1db0-49e0-b67a-f724716489b6.png)

## Screenshot  
Saves a screenshot of the whole page, an element or a region into a new file.    
the element identifier_ can be [DOM](https://tagui.readthedocs.io/en/latest/main_concepts.html#dom)(string), [XPath](https://tagui.readthedocs.io/en/latest/main_concepts.html#xpath)(string), [Image](https://tagui.readthedocs.io/en/latest/main_concepts.html#image)(string), [Region](https://tagui.readthedocs.io/en/latest/main_concepts.html#region)(x1,y1)(x2,y2)  
## Create new file and Write  
Saves text to a new file.
## Write into file
Saves a new line of text to an existing file. 
## Read a file  
Loads the content of a file and return it in the assigned variable.  
_Example_   
> r.load('text.txt')  

![image](https://user-images.githubusercontent.com/88389254/152951977-c86aec03-2875-4c5b-bc09-e5840205151d.png)


## Ask the user     
Prompts the user for input and saves the input in the assigned variable. 
_Example_   
> r.ask('what is your name')  

![image](https://user-images.githubusercontent.com/88389254/152952535-7f7549f2-2a6b-4a26-aadb-0535349bd8d6.png)

# Basic Functions Blocks 
These are the blocks that are needed for the most simple automation processes, such as web access and visual automation. 
 
## Open URL   
The following block goes to the web URL input in the text field, if no parameter is input it returns the URL of the current page.  
![url,savetext](https://user-images.githubusercontent.com/88389254/153359862-536d76be-fb38-4220-abce-2185d75f8899.png)  

## left-click, right-click, double click & move to 
Performs Left clicks on the identifier, which can be an image on the screen, coordinate of point location on the screen etc.    
Performs Right clicks on the identifier, which can be an image on the screen, coordinate of point location on the screen etc.   
Performs Double left-clicks on the identifier, which can be an image on the screen, coordinate of point location on the screen etc.  
Moves mouse cursor to the identifier, which can be an image on the screen, coordinate of point location on the screen etc.  
![image](https://user-images.githubusercontent.com/88389254/153360584-fafc908b-29ae-4630-b5a1-36c12371fd4e.png)     
Any option can be chosen from the dropdown shown.   
The identifier(input) can be [DOM](https://tagui.readthedocs.io/en/latest/main_concepts.html#dom)(string), [XPath](https://tagui.readthedocs.io/en/latest/main_concepts.html#xpath)(string), [Point](https://tagui.readthedocs.io/en/latest/main_concepts.html#point)(integer), [Image](https://tagui.readthedocs.io/en/latest/main_concepts.html#image)(string)  
       
## Web Input  
Types a text into a web input location. the text can be associated with keyboard keys to perform a certain before or after you enter the text. For example, you can use [clear] to clear the field and [enter] to hit the Enter key.    
![web input](https://user-images.githubusercontent.com/88389254/153362171-abe9f051-d61a-463e-8bf8-ff0047463161.png)   
The web input block has 2 different variants one as the example above and the second one as shown below    
![image](https://user-images.githubusercontent.com/88389254/153370719-eb66c598-0074-4d9d-a3a7-b069f6d1015d.png) 
  
## Selection Option 
Selects a dropdown option in a web input. The option can be a text or a value.   
The element identifier can be [DOM](https://tagui.readthedocs.io/en/latest/main_concepts.html#dom)(string), [XPath](https://tagui.readthedocs.io/en/latest/main_concepts.html#xpath)(string) or point however this Dom and Xpath are advised as they are not relative to any screen size    
![select](https://user-images.githubusercontent.com/88389254/153367021-778cf47b-43f8-4246-af43-7111848e2cf8.png)  
The selection option has 3 variants of blocks as shown below   
![image](https://user-images.githubusercontent.com/88389254/153369923-c6cbe55f-c84f-4c89-94d2-fb07394b0cee.png)
 
## Read  
Read the text or value and return its content. when the element input is a Region or Image identifier, TagUI uses OCR (Optical Character Recognition) to read the characters from the screen.   
The element identifier can be [DOM](https://tagui.readthedocs.io/en/latest/main_concepts.html#dom)(string), [XPath](https://tagui.readthedocs.io/en/latest/main_concepts.html#xpath)(string), [Image](https://tagui.readthedocs.io/en/latest/main_concepts.html#image)(string), [Region](https://tagui.readthedocs.io/en/latest/main_concepts.html#region)(x1,y1)(x2,y2)      
![image](https://user-images.githubusercontent.com/88389254/153371975-8eef6b54-3b50-44a5-827b-84ba8a8f57b8.png)

## Screenshot  
Saves a screenshot of the whole page, an element or a region into a new file.    
the element identifier can be [DOM](https://tagui.readthedocs.io/en/latest/main_concepts.html#dom)(string), [XPath](https://tagui.readthedocs.io/en/latest/main_concepts.html#xpath)(string), [Image](https://tagui.readthedocs.io/en/latest/main_concepts.html#image)(string), [Region](https://tagui.readthedocs.io/en/latest/main_concepts.html#region)(x1,y1)(x2,y2)   
![screenshot](https://user-images.githubusercontent.com/88389254/153368409-60a767ae-2add-4f52-82db-fb5a3451052e.png)   

## Create new file and Write  
Saves text to a new file.   
![createfile](https://user-images.githubusercontent.com/88389254/153367740-c8eded25-09c7-46b1-9a67-4c111945449a.png)      
## Write into file
Saves a new line of text to an existing file.   
![image](https://user-images.githubusercontent.com/88389254/153368906-510c87df-1d79-4f7a-bf34-9038d41b8267.png)  
The 3 previous blocks describe are located in same block under the dropdown option   
![image](https://user-images.githubusercontent.com/88389254/153369066-de8e801d-9c88-4a26-b6f9-1f82cd27e5b2.png)  

## Read a file  
Loads the content of a file and return it in the assigned variable.   
![image](https://user-images.githubusercontent.com/88389254/153372509-c9d3d27d-1e80-4603-951d-369ef7761050.png)  

## Ask the user     
Prompts the user for input and saves the input in the assigned variable.   
![image](https://user-images.githubusercontent.com/88389254/153372917-7ae297e2-5e37-4661-b0a0-06f2ef429ef1.png) 


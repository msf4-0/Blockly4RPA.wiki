# Basic Functions Blocks 

### r.url(_url_)  
The following block goes to the web URL if no parameter is given gets the URL of the current web page. Take the URL as a string.  
_Example_  
> r.url(‘https://www.statista.com/statistics/249396/top-youtube-videos-views/’)  

![image](https://user-images.githubusercontent.com/88389254/152947827-0a94cbde-f58b-4f02-aedd-85e9ffbc097a.png)   
	
### r.click(_element_identifier_), r.rclick(_element_identifier_), r.dclick(_element_identifier_), r.hover(_element_identifier_)  
The following block contains different function calls which are:  
* **click**(_element_identifier_) : Left clicks on the identifier.  
* **rclick**(_element_identifier_) : Right clicks on the identifier.  
* **dclick**(_element_identifier_) : Double left-clicks on the identifier.  
* **hover**(_element_identifier_): Moves mouse cursor to the identifier.  
_element_identifier_ can be [DOM](https://tagui.readthedocs.io/en/latest/main_concepts.html#dom)(string), [XPath](https://tagui.readthedocs.io/en/latest/main_concepts.html#xpath)(string), [Point](https://tagui.readthedocs.io/en/latest/main_concepts.html#point)(integer), [Image](https://tagui.readthedocs.io/en/latest/main_concepts.html#image)(string)  

_Example_     
> r.click (‘#mainconcepts’)    
> r.dclick (‘//nav/div/div[2]/ul/li[4]/ul/li[1]/a’)    
> r.rclick(500,200)    
> r.hover (‘button.png’) 

![click_snip](https://user-images.githubusercontent.com/88389254/152949455-873e077c-8bea-4184-bdcf-70faf25cc4e1.png)      

### r.type(_element_identifier, text_to_type_)  
The following block types into a web input. You can use [clear] to clear the field and [enter] to hit the Enter key.  
_element_identifier_ can be [DOM](https://tagui.readthedocs.io/en/latest/main_concepts.html#dom)(string), [XPath](https://tagui.readthedocs.io/en/latest/main_concepts.html#xpath)(string), [Point](https://tagui.readthedocs.io/en/latest/main_concepts.html#point)(integer), [Image](https://tagui.readthedocs.io/en/latest/main_concepts.html#image)(string)   
_Example_ 
> r.type(‘//input[@name="search"’]’,  ‘[clear]John Wick[enter]’)   

![type_snip](https://user-images.githubusercontent.com/88389254/152951073-379fc2c0-b60b-44dc-b555-3618c18aa66e.png)   


### r.select(_element_identifier, option_value_) 
The following block selects a dropdown option in a web input.  
The _element_identifier_ can be [DOM](https://tagui.readthedocs.io/en/latest/main_concepts.html#dom)(string), [XPath](https://tagui.readthedocs.io/en/latest/main_concepts.html#xpath)(string), [Point](https://tagui.readthedocs.io/en/latest/main_concepts.html#point)(integer)   
The _option_value_ can be text or point.  
_Example_  
> r.select('#agent5’, ‘leo’)  

![image](https://user-images.githubusercontent.com/88389254/152953722-0c26f03f-3f2e-4e40-9a61-02a97a96610f.png)

### r.read(_element_identifier_) 
This following block gets some text or value and return it content.   
_element_identifier_ can be [DOM](https://tagui.readthedocs.io/en/latest/main_concepts.html#dom)(string), [XPath](https://tagui.readthedocs.io/en/latest/main_concepts.html#xpath)(string), [Image](https://tagui.readthedocs.io/en/latest/main_concepts.html#image)(string), [Region](https://tagui.readthedocs.io/en/latest/main_concepts.html#region)(x1,y1)(x2,y2)     
_Example_  
> r.read(frame.png)  
> r.read(500, 200, 600, 400)  

![image](https://user-images.githubusercontent.com/88389254/152953038-60d27e9c-1db0-49e0-b67a-f724716489b6.png)

### r.snap(_element_identifier, filename_to_save_), r.dump(_text_to_dump, filename_to_save_), r.write(_text_to_write, filename_to_save_)   
The following block contains different function calls which are:  
* **snap**(_element_identifier, filename_to_save_): Saves a screenshot of the whole page, an element or a region.  
_element_identifier_ can be [DOM](https://tagui.readthedocs.io/en/latest/main_concepts.html#dom)(string), [XPath](https://tagui.readthedocs.io/en/latest/main_concepts.html#xpath)(string), [Image](https://tagui.readthedocs.io/en/latest/main_concepts.html#image)(string), [Region](https://tagui.readthedocs.io/en/latest/main_concepts.html#region)(x1,y1)(x2,y2)  
* **dump**(_text_to_dump, filename_to_save_): Saves text to a new file.  
_text_to_dump_ is a text   
* **write**(_text_to_write, filename_to_save_): Saves a new line of text to an existing file.  
_text_to_write_ is a text   
_filename_to_save_ is the file name to save to.  
   
_Example_    
> r.snap(‘page’,’webpage.png’)  
> r.dump('hello world','report.txt')  

![image](https://user-images.githubusercontent.com/88389254/152951706-9445dd11-08cc-492d-885b-e735112c65f5.png)


### r.load(_filename_to_load_)  
The following block loads file content and returns it.  
_Example_   
> r.load('text.txt')  

![image](https://user-images.githubusercontent.com/88389254/152951977-c86aec03-2875-4c5b-bc09-e5840205151d.png)


### r.ask(_text_to_prompt_)    
The following block loads file content to a variable.  
_Example_   
> r.ask('what is your name')  

![image](https://user-images.githubusercontent.com/88389254/152952535-7f7549f2-2a6b-4a26-aadb-0535349bd8d6.png)

# Core Functions Blocks 

## CORE FUNCTIONS
### r.init(),r.close(),r.pack(),r.update()  
The following block contains different rpa calling functions, such as:  
* **init()**: with no parameter, start TagUI  
* **close()**: close TagUI, Chrome browser, SikuliX  
* **pack()**: for deploying package without internet  
* **update()**: for updating package without internet  

![image](https://user-images.githubusercontent.com/88389254/152946546-c7a6af48-ed62-4bf6-85b0-9f7f23c83b37.png)

### **r.init(_visual_automation = False, chrome_browser = True_)**  
This following block start tagui in python with different specifications (parameter) is equivalent to init(...)     

![image](https://user-images.githubusercontent.com/88389254/152946685-6a204e4a-6fe5-4bbb-86c4-95bc3578e8f2.png)   

### **r.init(_visual_automation/chrome_browser/turbo = False_)**   
This following block start tagui in python with different specifications (parameter) is equivalent to init(...)   
_Example_    
> turbo runs the program at 10x faster than the normal speed   

![image](https://user-images.githubusercontent.com/88389254/152946810-41af3508-be7f-4280-967b-968eecae3279.png)


## BASIC FUNCTIONS 

## PRO FUNCTIONS  

### r.telegram(_telegram_id, text_to_send_)  
The following block sends a Telegram notification, for example, to update on automation completion or exception.  
First, message [@taguibot](https://t.me/taguibot) to authorise it to send messages to your Telegram.  
The id can be an integer or a string.   
_Example_   
> r.telegram(1234567890,  “Hello Alena,\n\nYour HR onboarding bot has completed successfully.”)  

![image](https://user-images.githubusercontent.com/88389254/152959238-151c57bb-a491-4f84-8d03-282886c79ba2.png)

### r.keyboard(_keys_and_modifiers _)  
This following block enters keystrokes directly  
_Example_   
> r.keyboard("[alt][space]")  

![image](https://user-images.githubusercontent.com/88389254/152957562-243062df-8449-4aaa-a2df-5e17bbee89b6.png)

### r.mouse(_'down' or 'up'_)  
The following block explicitly sends a mouse event at the current mouse position.  
_Example_   
> r.mouse('down')  

![image](https://user-images.githubusercontent.com/88389254/152957723-2445e93c-bb6c-4c48-9f61-d5f85ffe66f2.png)

### r.wait(_delay_in_seconds_)  
This following block explicitly waits for some time.  
The default time is 5 second   
_Example_
> r.wait(2.5)  

![wait_snip](https://user-images.githubusercontent.com/88389254/152958438-000f0fba-894c-437e-89a9-e06e943fa1d7.png)

### r.table(_table number or XPath, filename_to_save_), r.upload(_element_identifier, filename_to_upload_)  
The following block contains different rpa function calls which are   
* **table**(_table number or XPath, filename_to_save_): Saves table data to a CSV file, based on the table number on the webpage or its XPath identifier.  
* **upload**(_element_identifier, filename_to_upload_): Uploads file to a website.  
_element_identifier_ can only be a CSS  
 
_Example_   
> r.table(“//table[@name='report']”, ‘report.csv’)  

![image](https://user-images.githubusercontent.com/88389254/152959439-76dcd5a7-276d-44f6-8423-87b54f0856d0.png)

### r.download(_download_url, filename_to_save_), r.unzip(_file_to_unzip, unzip_location_), r.frame(_main_frame id or name, sub_frame_)  
The following block contains different rpa function calls which are:   
* **download**(_download_url, filename_to_save_): download from URL to file  
* **unzip**(_file_to_unzip, unzip_location_): unzip the zip file to the specified location  
* **frame**(_main_frame id or name, sub_frame_): set web frame  
_filename_to_save, filename_to_save, sub_frame_ are optional.  
if destionation file omits, download and unzip into current folder.
**frame() to reset** 
 
_Example_  
> r.download('http://rpachallenge.com/assets/downloadFiles/challenge.xlsx')  

![download_snip](https://user-images.githubusercontent.com/88389254/152956249-cffeb62e-c38e-471e-927f-2e42e30af495.png)

### r.popup(_string_in_url_)  
The following block set the context to the web popup tab.    
_string_in_url_ left empty reset to the main page.  
_Example_  
> r.popup('supplychainmanagement')  

![popup](https://user-images.githubusercontent.com/88389254/152958914-cb9f6b8c-4b9a-4b58-827a-20763ee9730f.png)

### r.run(_command_to_run_), r.dom(_statement_to_run_)   
The following block contains different rpa functions calls which are:   
* **run**(_command_to_run_): Runs a command in Command Prompt or Terminal and return the output  
* **dom**(_statement_to_run_): Runs code in the browser dom and saves returned value    
_statement_to_run_ is javascript code 
 
_Example_  
> r.dom('window.open("https://developer.automationanywhere.com/challenges/AutomationAnywhereLabs-POTrackingLogin.html")')  
The box allows you to choose which command you want to perform   

![image](https://user-images.githubusercontent.com/88389254/152954047-d7efe0f3-2c2c-4d14-9674-d96b5ca84b74.png)

### r.vision(_command_to_run_)  
This following block runs Sikuli code.   
_command_to_run_ is a Python code for SikuliX  
_Example_  
> r.vision('Screen(1).click("d:/tagui/img1.png")')  

![image](https://user-images.githubusercontent.com/88389254/152957244-7689ee33-fef5-43d8-9cf9-84aa2ce660c9.png)

### r.timeout(_timeout_in_seconds_)  
The following block Changes the auto-wait timeout when waiting for web elements to appear. The default time is 10 seconds.   
_timeout_in_seconds_ blank returns the current timeout   
_Example_  
> Leave the timeout to default.   

![timeout_snip](https://user-images.githubusercontent.com/88389254/152957031-c78c81df-1a82-4ace-9551-e9fca817f375.png)

## HELPER FUNCTIONS 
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


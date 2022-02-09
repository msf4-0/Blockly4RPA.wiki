# Pro Functions Blocks 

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
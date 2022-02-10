# Pro Functions Blocks 

## Telegram 
Sends a Telegram notification, for example, to update on automation completion or exception.  
First, message [@taguibot](https://t.me/taguibot) to authorise it to send messages to your Telegram.  
The id can be an integer or a string.   
![image](https://user-images.githubusercontent.com/88389254/152959238-151c57bb-a491-4f84-8d03-282886c79ba2.png)

## Keyboard Key 
Enters keystrokes directly   
![image](https://user-images.githubusercontent.com/88389254/152957562-243062df-8449-4aaa-a2df-5e17bbee89b6.png)

## Mouse move
Explicitly sends a mouse event at the current mouse position.   
![image](https://user-images.githubusercontent.com/88389254/152957723-2445e93c-bb6c-4c48-9f61-d5f85ffe66f2.png)

## Wait  
This following block explicitly waits for some time.  
The default time is 5 second    
![wait_snip](https://user-images.githubusercontent.com/88389254/152958438-000f0fba-894c-437e-89a9-e06e943fa1d7.png)

## Create csv & upload website     
Saves table data to a CSV file, based on the table number on the webpage or its XPath identifier.  
Uploads file to a website, the element identifier(first input) can only be a CSS.    
_Example_   
> r.table(“//table[@name='report']”, ‘report.csv’)  

![image](https://user-images.githubusercontent.com/88389254/152959439-76dcd5a7-276d-44f6-8423-87b54f0856d0.png)

## Download & unzip & r.frame(_main_frame id or name, sub_frame_)    
download from URL to file  
unzip the zip file to the specified location  
set web frame  
the filename to save and sub frame(second input) are optional.  
if destionation file omits, download and unzip into current folder. 
 
_Example_  
> r.download('http://rpachallenge.com/assets/downloadFiles/challenge.xlsx')  

![download_snip](https://user-images.githubusercontent.com/88389254/152956249-cffeb62e-c38e-471e-927f-2e42e30af495.png)

## Popup 
The following block set the context to the web popup tab.    
Empty input reset to the main page.     
![popup](https://user-images.githubusercontent.com/88389254/152958914-cb9f6b8c-4b9a-4b58-827a-20763ee9730f.png)

## Run in cmd prompt & run dom      
Runs a command in Command Prompt or Terminal and return the output  
Runs code in the browser dom and saves returned value    
_statement_to_run_ is javascript code 
 
_Example_  
> r.dom('window.open("https://developer.automationanywhere.com/challenges/AutomationAnywhereLabs-POTrackingLogin.html")')  
The box allows you to choose which command you want to perform   

![image](https://user-images.githubusercontent.com/88389254/152954047-d7efe0f3-2c2c-4d14-9674-d96b5ca84b74.png)

## Run Python 
Runs Sikuli code.   
the input is a Python code for SikuliX  
> r.vision('Screen(1).click("d:/tagui/img1.png")')  

![image](https://user-images.githubusercontent.com/88389254/152957244-7689ee33-fef5-43d8-9cf9-84aa2ce660c9.png)

## Timeout 
Changes the auto-wait timeout when waiting for web elements to appear. The default time is 10 seconds.   
A blank input returns the current timeout      
![timeout_snip](https://user-images.githubusercontent.com/88389254/152957031-c78c81df-1a82-4ace-9551-e9fca817f375.png)
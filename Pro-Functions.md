# Pro Functions Blocks 

## Telegram 
Sends a Telegram notification, for example, to update on automation completion or exception.  
First, message [@taguibot](https://t.me/taguibot) to authorise it to send messages to your Telegram.  
The id can be an integer or a string.   
![image](https://user-images.githubusercontent.com/88389254/153483552-1f044151-28ae-407c-a4fa-89f9d5b8ba85.png)

## Keyboard Key 
Enters keystrokes directly   
![image](https://user-images.githubusercontent.com/88389254/153480820-c422525a-576a-4cac-8838-05b828363a88.png)

## Mouse move
Explicitly sends a mouse event at the current mouse position.   
![image](https://user-images.githubusercontent.com/88389254/152957723-2445e93c-bb6c-4c48-9f61-d5f85ffe66f2.png)

## Wait  
This following block explicitly waits for some time.  
The default time is 5 second    
![wait_snip](https://user-images.githubusercontent.com/88389254/152958438-000f0fba-894c-437e-89a9-e06e943fa1d7.png)

## Create CSV & upload website     
1. Saves table data to a CSV file, based on the table number on the webpage or its XPath identifier.  
2. Uploads file to a website, the element identifier(first input) can only be a CSS.      
![image](https://user-images.githubusercontent.com/88389254/153481563-60b631c1-5491-4771-b3ea-b6a6bc23f90d.png)   

## Download & unzip & set web frame    
1. download from URL to file  
2. unzip the zip file to the specified location  
3. set web frame   
the filename to save and subframe(second input) are optional.  
if destination file omits, download and unzip into the current folder. 
r.download('http://rpachallenge.com/assets/downloadFiles/challenge.xlsx')  

![download_snip](https://user-images.githubusercontent.com/88389254/152956249-cffeb62e-c38e-471e-927f-2e42e30af495.png)

## Popup 
The following block set the context to the web popup tab.    
Empty input reset to the main page.     
![popup](https://user-images.githubusercontent.com/88389254/152958914-cb9f6b8c-4b9a-4b58-827a-20763ee9730f.png)

## Run in cmd prompt & run dom      
OS command: Runs a command in Command Prompt or Terminal and return the output  
code in Dom: Runs a JS code in the browser dom and saves returned value    
The box allows you to choose which command you want to perform    
![image](https://user-images.githubusercontent.com/88389254/153483154-6c10b383-d782-4f49-81a7-ff833eeb9ba8.png)

## Run Python 
Runs Sikuli code.   
the input is a Python code for SikuliX     
![image](https://user-images.githubusercontent.com/88389254/153483768-145b9a40-8678-474f-a604-5f04e59d505d.png)

## Timeout 
Changes the auto-wait timeout when waiting for web elements to appear. The default time is 10 seconds.   
A blank input returns the current timeout      
![timeout_snip](https://user-images.githubusercontent.com/88389254/152957031-c78c81df-1a82-4ace-9551-e9fca817f375.png)
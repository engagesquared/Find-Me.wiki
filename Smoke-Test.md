## Step One:	Install App
1.	Go to the ellipsis in the left hand bar of the Teams action bar. In the Find an App search bar, type **Find Me**. 
 ![image.png](./.attachments/image-343c1abe-23c7-444a-803c-16afb5ba9f7e.png)
2.	Click **Add**
3.	The BOT should immediately send a **Welcome message** and a **Set Shifts** message. 
 ![image.png](./.attachments/image-3240762a-e2f9-4054-80e0-c6028d98c5b0.png)

## Step Two:	Suggested Commands
1.	Click into the chat field of Find Me. 
2.	You should see a **What can I do?** pop-up appear. 
 ![image.png](./.attachments/image-d7b85b9c-2faf-44a8-a36f-79a5986e013a.png)
3.	Click **What can I do?**
4.	You should see the following options:
a.	Take a Tour
b.	Search Employee
c.	Update Status
d.	Change Hours
e.	My Emergency Info 
f.	Change My Manager 

## Step Three:	Shift Sync
1.	Click **Change Hours** from the tour or type in **Change Hours**. 
2.	Click either Standard Hours or Shift Pattern. 
3.	The working days should be reflective of your Outlook calendar days. 
4.	Click Submit. 
5.	The working hours should be reflective of your Outlook calendar days. 

_Note: This will only be reflective of Outlook calendar on the first time using as the app will remember the previously entered working days and hours._ 

6.	Click Submit. 
7.	Go back to the Change Hours command. 
8.	The app should remember your previously entered working days and hours. 

## Step Four:	Tour
1.	Click **Take a Tour** from the welcome message or type in **Take a tour**. 
 ![image.png](./.attachments/image-dec1f79b-b1ca-47cc-aeb8-ade18817da9b.png)
2.	You will be able to click through left and right to find the different actions allowed in the app. You will see images and a button to each action. 
 ![image.png](./.attachments/image-dcbced5e-1922-4476-875a-9b29e6e7d1b7.png)

## Step Five:	My emergency info
1.	Click **My emergency info** from the What can I do? actions or type in **My emergency info**.
2.	Click Edit. 
3.	Add emergency information into the form. 
4.	Click save.
5.	Click **My emergency info** from the What can I do? actions or type in **My emergency info**.
6.	The app should remember the information you entered. 
7.	Click **Search Employee** from the What can I do? actions or type in **Search Employee**.
8.	Search the name of the account you just changed the emergency info for. 
 ![image.png](./.attachments/image-1c907061-b238-4527-9255-6e9f143a1908.png)
9.	Click on your name within the results. 
10.	Click Show emergency contacts.
 
11.	The previously added emergency contacts should appear here.

•	Switch to an account that is NOT the manager of the account you just entered the emergency details to. This account should **NOT** be able to to see the emergency contact information entered. 

•	Switch to an account that IS the manager of the account you just entered the emergency details to. This account **SHOULD** be able to to see the emergency contact information entered. 


## Step Six:	Change my manager
1.	Click Change my manager from the What can I do? actions or type in Change my manager.
2.	Search for the user that is set as your manager within AD and select them. 
3.	You should receive an error message as this user is already set as your manager. 
 ![image.png](./.attachments/image-908ce53a-585e-45ad-b584-5de86d30dd5f.png)
4.	Search for another user account you have access to and set them as the manager.
5.	Log in with the manager account. You should now be able to:
•	See the user’s emergency details 
•	See the user’s status location if set as sensitive information. 
6.	Log in with an account that is not set as a manager. You should not be able to:
•	See the user’s emergency details 
•	See the user’s status location if set as sensitive information. 

## Step Seven:	Update Status
1.	Click Update Status from the What can I do? actions or type in Update Status.
2.	Add a custom typed Status and Location. Click update. 
3.	Click Update Status from the What can I do? actions or type in Update Status.
4.	The previously added Status and Location should be suggested as options in the drop-down. 
5.	Click Update Status from the What can I do? actions or type in Update Status.
6.	Click Log. You should see a list of previously updated status’s and the time that they were updated. 
 
## Step Eight:	Automated Messages
1.	Create a status to expire at a time and validate that a message is received 10 minutes before status expiry. 
2.	Create a status to expire at a time and validate that the manager receives a message 15 minutes after status expiry.
3.	Set working days as the following day and validate that a message is received at the beginning of the day. 

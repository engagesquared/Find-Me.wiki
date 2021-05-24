# Steps to uninstall

## Step One:	Uninstall FindMe Application
_Required user role: Any user_

1.	Go to the FindMe tab in the left action bar of Teams. 
1.	Click Uninstall  
![image.png](./.attachments/image-6b4e0b16-7ded-4d7e-a4bb-3ae174289af4.png)

## Step Two	Uninstall apps from Teams App Catalog
_Required user role: Teams Administrator_
1.	Open Teams Admin Center 
1.	Go to "Teams apps" => "Manage apps" in left navigation panel. Find "Find Me" app using search.
![Screenshot](./.attachments/Screenshot%202021-05-18%20124134-c2ad13e0-3491-4b93-8a9c-f1ca4f736789.png) 
1.	Open app by clicking on the app name and delete it using Delete button as on the screenshot below:
![Screenshot](./.attachments/Screenshot%202021-05-18%20124331-be52022c-590d-40a6-898d-73736f9d483b.png)

## Step Three:	Remove Azure resources
_Required user role: Resource group owner + AAD App owner_
1.	Open Azure Management Portal 
1.	Open Resource groups.
1.	Find resource group which was used during deployment and remove all resources created there by deployment script or delete the resource group:
![Screenshot](./.attachments/Screenshot%202021-05-18%20124613-5c955beb-bde1-4226-9253-adebc60526d3.png)
1.	Go to Azure Active Directory -> App registrations -> Owned applications. Find "FindMe App" and "FindMeBOT App" in the list, and remove them.

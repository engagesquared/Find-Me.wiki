

# Prerequisites
To begin, you will need: 
* An Azure subscription where you can create the following kinds of resources:  
    * App Service - hosts FindMe Bot logic
    * App Service Plan - hosts Function Apps and App services
    * Web App Bot (Bot Channels Registration) - instance of FindMe Bot registration
    * SQL server, SQL Database - stores application data
    * Function App - contains FindMe Bot notifications logic
    * Storage account - stores internal Function App data 
    * Application Insights - stores bot’s telemetry and log events
* A MS Teams license
* An O365 tenant admin account for creating AAD apps and granting admin consent for delegated app permissions.
* A Teams admin account for installing the bot to your tenant.
* Computer with installed modules:
  * [Azure Az PowerShell](https://docs.microsoft.com/en-us/powershell/azure/install-az-ps) module

- - -

# Terminology

# Deployment Steps

## 1. Register Azure AD applications

Register two Azure AD application in your tenant's directory: one for the bot (`FindMeBOT AAD App`), and another for accessing Graph API (`FindMe AAD App`).

1. Log in to the Azure Portal for your subscription, and go to the [App registrations](https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/RegisteredApps) blade.

1. Click **New registration** to create an Azure AD application.
    - **Name**: Name of your FindMeBOT AAD App - if you are following the template for a default deployment, we recommend "FindMeBOT App".
    - **Supported account types**: Select "Accounts in any organizational directory (Any Azure AD directory - Multitenant)".
    - **Redirect URI**: leave blank.

1. Click **Register** to complete the registration.

1. When the app is registered, you'll be taken to the app's "Overview" page. Copy the **Application (client) ID** and **Directory (tenant) ID**, we will need it later.

1. On the side rail in the **Manage** section, navigate to the **"Certificates & secrets"** section. In the Client secrets section, click on "+ New client secret". Add a description for the secret, and choose when the secret will expire. Click "Add".

1. Once the client secret is created, copy its **Value**; we will need it later.

1. Go back to "App registrations", then repeat steps 2-6 to create another Azure AD application - FindMe AAD App with next params:
    - **Name**: Name of your Teams Tab app - if you are following the template for a default deployment, we recommend "FindMe App".
    - **Supported account types**: Select "Accounts in this organizational directory only".
    - **Redirect URI**: leave it blank.
1. Add 'Web Platform' and the following Redirect URL: https://token.botframework.com/.auth/web/redirect 
1. On the side rail in the **Manage** section, click on **API Permissions** to bring up authentication settings.

    1. Click "+ Add a permission" button.
    1. Under Select "Microsoft Graph", then select **Application permissions** and check the following permissions,
        * Calendars.Read
        * User.Read.All

    1. Under Select "Microsoft Graph", then select **Delegated permissions** and check the following permissions,
        * Presence.Read.All
        * User.Read

   
    1. Click on **Add Permissions** to commit your changes.
    1. You have to be logged in as the Global Administrator to click on the "Grant admin consent for %tenant-name%" button to grant admin consent, else you can inform your Admin to do the same through the portal.

   Alternatively you may follow the steps below:
   - Prepare link - https://login.microsoftonline.com/common/adminconsent?client_id=%appId%. Replace the `%appId%` with the `Application (client) ID` of FindMe AAD App (from above).
   - Global Administrator can grant consent using the link above.


At this point you should have the following 5 values:
    1. Application (client) ID for FindMeBOT AAD App.
    2. Client secret value for FindMeBOT AAD App
    3. Directory (tenant) ID.
    4. Application (client) Id for FindMe AAD App.
    5. Client secret for the FindMe AAD App.

    We recommend that you save the values, we will need them later.


## 2. Deploy to your Azure subscription
1. Log in to the Azure Portal for your subscription, and go to the [New Resource Group](https://portal.azure.com/#create/Microsoft.ResourceGroup) page.
1. Create a new resource group for FindMe resources.
1. Copy [Deployment](https://github.com/engagesquared/Find-Me/tree/master/Deployment) folder on the computer where Azure AZ PowerShell module is installed.
1. Open PowerShell console and change current directory to "Deployment" folder:
`cd "<path to the deployment folder>"`
1. Open azure-parameters.json file and update all parameters values.

|Param Name| Description |
|--|--|
| baseResourceName | Base name part for solution related resources. "FindMe" by default |
| location | Azure location for all resources. By default - parent resource group location. Remove "location" param from "parameters" object to use default value. |
| botAppId | FindMeBOT AAD App ID |
| botAppSecret | FindMeBOT AAD App secret |
| appId | FindMe AAD App ID |
| appSecret | FindMe AAD App secret|
| tenantId | Id of the tenant |
| dbAdministratorLogin | SQL Server admin login name. Your login name must not contain a SQL Identifier or a typical system name (like admin, administrator, sa, root, dbmanager, loginmanager, etc.) or a built-in database user or role (like dbo, guest, public, etc.). Your login name must not include non-alphanumeric characters. Your login name must not start with numbers or symbols. |
| dbAdministratorPassword | SQL Server admin password. Your password must be 8-128 characters in length, must contain characters from three of the following categories – English uppercase letters, English lowercase letters, numbers (0-9), and non-alphanumeric characters (!, $, #, %, etc.). Your password cannot contain all or part of the login name. Part of a login name is defined as three or more consecutive alphanumeric characters. |

1. Run AzureDeployment.ps1 script:
`.\AzureDeployment.ps1 -resourceGroupName "<FindMe resource group name>" -subscriptionId "<FindMe resource group subscription Id>"`
1. Follow script instructions. Remember, that you need account which can create all Azure resources from Pre-requisites section.
1. Wait until deployment is done.

## 3. Create the Teams Bot app package

1. Open the `Manifest\manifest.json` file in a text editor.

1. Change the placeholder fields in the manifest to values appropriate for your organization.
    * `developer.name` ([What's this?](https://docs.microsoft.com/en-us/microsoftteams/platform/resources/schema/manifest-schema#developer))
    * `developer.webFindMeeUrl`
    * `developer.privacyUrl`
    * `developer.termsOfUseUrl`

1. Change the `<<botId>>` placeholder in the botId setting to be the Application (client) ID of FindMeBOT AAD App value - from section 1. Please note that there are two places in the manifest where you will need to update Bot ID.

1. Remove "Change my manager" command from "commands" section of the bot, if you want to disable it. Also update Bot app settings to disable it [here](./Configuration)

1. Create a ZIP package with the `manifest.json`,`color.png`, and `outline.png`. The two image files are the icons for your app in Teams.
    * Name this package `FindMeBot.zip`.
    * Make sure that the 3 files are the _top level_ of the ZIP package, with no nested folders.  

## 4. Install the Teams Bot app in Microsoft Teams app catalog for your organization

1. [Upload and publish](https://docs.microsoft.com/en-us/microsoftteams/tenant-apps-catalog-teams) FindMeBot.zip to your tenant's app catalog so that it is available for everyone in your tenant to install.

## 5. Install Bot app 
1. Go to the "More added apps" on the left side of Teams
1.  Find "Find Me" app in the list. Click on it
![Screenshot](./.attachments/Screenshot%202021-04-16%20181556-b2f48c32-8ea4-43e8-bc2f-e9161f3d9f2d.png)
1. In the app details page, select "Add"
1. Find Me is now added to Teams. You can access the app in Teams from the left pane.

> Teams Admin can install the app for a group of users using [Teams app setup policises](https://docs.microsoft.com/en-US/microsoftteams/teams-app-setup-policies)

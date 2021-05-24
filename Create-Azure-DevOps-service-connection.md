#How to create Service connection to specific Azure instance
It can be used in release pipelines for CD (continuous delivery or continuous deployment).

# In target Azure instance

You can skip steps 1-3 if you want to use existing AAD App with Supported account types: My organization only. Also you can skip steps 4-6 if you have Secret value for the app.


1. Log in to the Azure Portal for your subscription, and go to the [App registrations](https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/RegisteredApps) blade.

1. Click **New registration** to create an Azure AD application.
    - **Name**: Name of your AAD App - if you are following the template for a default deployment, we recommend "Azure DevOps CD App".
    - **Supported account types**: Select "Accounts in any organizational directory (Any Azure AD directory - Multitenant)".
    - **Redirect URI**: leave blank.

1. Click **Register** to complete the registration.

1. When the app is registered, you'll be taken to the app's "Overview" page. Copy the **Application (client) ID** and **Directory (tenant) ID**, we will need it later.

1. On the side rail in the **Manage** section, navigate to the **"Certificates & secrets"** section. In the Client secrets section, click on "+ New client secret". Add a description for the secret, and choose when the secret will expire. Click "Add".

1. Once the client secret is created, copy its **Value**; we will need it later.

1. Go to the [Subscriptions](https://portal.azure.com/#blade/Microsoft_Azure_Billing/SubscriptionsBlade) blade. Find there a subscription that contains target resources for the CD. Copy the name and ID of the subscription, we will need it later.

1. Go to the "Access Control" section in side rail panel.

1. Select "Role assignments" tab, Click on "+ Add" button, and add next role assignment:
    - Role: Reader
    - Assign access to: "User, group, or service principal"
    - Select: Azure DevOps CD App created in step 2.
1. Click save.

1. Go to the target resources, or resource groups, and repeat steps 8-10 for them, but only using "Owner" role.

At this point you should have the following 5 values:
1. Application (client) ID.
2. Client secret value
3. Directory (tenant) ID.
4. Subscription name
5. Subscription ID

# In Azure DevOps

1. Go to the project settings, open "Service connections" left navigation menu item.

1. Click "New service connection" button at the top.

1. Select Service or connection type: "Azure Resource Manager". Click "Next".

1. Select Authentication method: "Service principal (manual)". Click "Next".

1. On the next screen fill the form with values:
    - Environment: Azure Cloud
    - Scope Level: Subscription
    - Subscription Id: value from previous section of this instruction.
    - Subscription Name: value from previous section of this instruction.
    - Service Principal Id: Application (client) ID value from previous section of this instruction.
    - Credential: Service principal key
    - Service principal key: Client secret value from previous section of this instruction.
    - Tenant ID:  Directory (tenant) ID value from previous section of this instruction.
    - Service connection name: Give a name to this connection, for example "Azure Service Connection"
    - Security: Grant access permission to all pipelines

1. Click "Verify and Save".

Now you can use this service connection in tasks inside release pipelines.


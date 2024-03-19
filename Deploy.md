To deploy this package, all you have to do is click the button below. It will automatically deploy the following resources for you,
* Azure Key Vault
* Azure App Service Plan
* Azure SQL server and database
* Azure App Service

You only need to provide a few parameters to complete the deployment. Before continueing to deploy you need to create an Azure AD App Registration that will be used to authenticate to the site and provide the tokens needed to use IntuneCD.

## Create Azure AD App Registration
* Head over to [App Registrations](https://portal.azure.com/#view/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/~/RegisteredApps) in Azure AD and click New registration, provide a name, choose multi tenant and click register

<img width="828" alt="Screenshot 2023-09-16 at 21 56 00" src="https://github.com/almenscorner/intunecd-monitor/assets/78877636/21a2b7fc-5c97-4f83-b2a3-ab99391ffaf6">

* Add all API permissions as stated in the [IntuneCD Documentation](https://github.com/almenscorner/IntuneCD/wiki/Getting-started#azure-ad-app-registration-permissions) and grant admin consent.

* Click on App Roles and create a new role, the Value must be set to "intunecd_admin"

<img width="586" alt="Screenshot 2023-09-18 at 15 31 22" src="https://github.com/almenscorner/intunecd-monitor/assets/78877636/4ef1f1a3-16b3-4aca-a55b-dc8d93d13227">

* Continue to create a secret for the application and save the secret value, then go to the **Enterprise** app and note down the Client ID and Object ID.
> :warning: **IMPORTANT NOTE:** Get the Object ID from the Enterprise App, not the App Registration.

## Deploy to Azure

Click the button below and fill out the fields that are not pre-populated, the name of the App Service will be the same as configured under **IntuneCD Instance Name**

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Falmenscorner%2Fintunecd-monitor%2Fmain%2Fdeploy_template.json)

**NOTE:** admin or administrator are not valid usernames for the SQL db user.

**NOTE:** Selecting the B1 IntuneCD Farm Sku might cause issues like not being able to run more than one backup/update at a time.

<img width="622" alt="Screenshot 2023-09-16 at 22 08 00" src="https://github.com/almenscorner/intunecd-monitor/assets/78877636/cd1e8b8b-216d-46b2-b5be-11ba2c441c20">

Once succussfully deployed, go back to the App Registration and add a new **Web** redirection URI, add the following URIs: 
- **https://{your_app_service_name}.azurewebsites.net/auth/signin-oidc**
- **https://{your_app_service_name}.azurewebsites.net/tenants**

Navigate to [Azure AD Enterprise Applications](https://portal.azure.com/#view/Microsoft_AAD_IAM/StartboardApplicationsMenuBlade/~/AppAppsPreview/menuId~/null) and click on the IntuneCD Monitor app, add or edit an account you wish to be an admin in IntuneCD Monitor and assign the role created in prevoius steps.

That's it. After a successful deployment you will be able to navigate to **https://{your_app_service_name}.azurewebsites.net** and see the below window. If you see a `502 Bad Gateway`, be patient, the deployment is most likely not finished.

<img width="1450" alt="Screenshot 2023-09-16 at 23 03 38" src="https://github.com/almenscorner/intunecd-monitor/assets/78877636/6b084275-0b6a-4ac6-b209-3fa7bcafba33">

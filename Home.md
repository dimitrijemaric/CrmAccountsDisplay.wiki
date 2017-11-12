Welcome to the CrmAccountsDisplay wiki!

It's necessary to add crm connection string to appropriate element inside web.config, also crm home page url inside appSettings element, if you want app to target your Dynamics 365 org. Default values are set to d365 trial https://devtasks.crm.dynamics.com

Grid row is marked red if all contacts associated with account (all child contacts + primary contact) miss contact information (address1_composite, emailaddress1, mobilephone and address1_telephone1 fields are empty on all contacts).


Grid row is marked orange if account has no associated contacts.

Contact's grid shows primary contact annotated with "*" character.

Crm web service is instantiated at initial web page load so it may take up to 10 seconds (depending on your internet connection) to display account home page. 
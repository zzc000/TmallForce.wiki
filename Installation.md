## TmallForce Installation

**If your Salesforce implementation contains Triggers, Validation Rules, Workflows & Custom Fields, most likely the synchroization will fail. Please contact us for customized solution for your organization or reference our configuration & customization guide to make our solution suit your organization**


1. Install Salesforce package using installation URL: https://login.salesforce.com/packaging/installPackage.apexp?p0=04t90000000NLIz

1. Copy Redirect URL from package configuration page

1. create app on taobao open platform using Redirect URL copied from previous step on package configuration page: http://my.open.taobao.com/app/app_list.htm

1. Copy App Key & App Secret and fill in Client Id, Client Secret on package configuration page (Note: same app have different app key & app secret on Tmall/Taobao sandbox and production environments)

1. Click on Authorize App on package configuration page where it will display Tmall/Taobao authentication/authorization page

1. enter your Tmall/Taobao username/password and click on authorize, you will be redirected to package configuration page where Access Token & Refresh Token now contain masked value.

1. click on start button besides "History Orders", "Real Time Orders", "Orders Detail" to start sync data between Tmall/Taobao and Salesforce

***
### **Email: support@svcbridge.com**
Before starting, you must have a Azure DevOps instance, ready for the extension to be installed onto.

Navigate to and install [the extension](https://marketplace.visualstudio.com/items?itemName=capgemini-msft-uk.capgemini-xrm-release-extension) through the Visual Studio Marketplace for your Azure DevOps instance.

**Known Issues**

The task 'Deploy CRM Solution' only works reliably on Hosted Agent 2017 and above. We believe it is to do with the version of Powershell 5.0 on the hosted Agent. Where Hosted VS2017 and VS2019 have version 5.1 Installed.
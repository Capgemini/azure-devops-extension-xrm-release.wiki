After installing, navigate to a new or existing Azure DevOps release pipeline, from there the following tasks should be available to be added and configured.

## Dynamics 365: PackageDeployer Deployment
Package deployer deployment using embeded PowerShell scripts.

### Variables

![packagedeployerdeployment.png](./.attachments/packagedeployerdeployment.png)

Name | Description
--- | ---
PackageDeployer Working Directory | The PackageDeployer Working Directory, should contain 'PackageDeployer.exe' and the 'PkgFolder' folder.
Custom PackageDeployer .dll Filename | The filename of the .dll compiled from the PackageDeployer project.
Connection String | ConnectionString to Dynamics 365 instance. [Microsoft Connection String Guide](https://docs.microsoft.com/en-us/dynamics365/customer-engagement/developer/xrm-tooling/use-connection-strings-xrm-tooling-connect#create-a-connection-string)
Deployment Timeout | Deployment Timeout. Format: h:mm:ss
Log output directory | The directory that the logs produced will be outputted to.
Data Import Config Path | The path to the config file for the Capgemini.Xrm.DataMigration data import files. Leave empty if not being used.
Synchronous Operation TimeOut | The timeout for a single synchronous operation in minutes.

## Dynamics 365: PackageDeployer Deployment Validator
Validates succesful deployment by checking that solution version numbers are correct in the Dynamics 365 instance.

### Variables

![packagedeployerdeploymentvalidator.png](./.attachments/packagedeployerdeploymentvalidator.png)

Name | Description
--- | ---
PackageDeployer Working Directory | The PackageDeployer Working Directory, should contain 'PackageDeployer.exe' and the 'PkgFolder' folder.
Connection String | ConnectionString to Dynamics 365 instance. [Microsoft Connection String Guide](https://docs.microsoft.com/en-us/dynamics365/customer-engagement/developer/xrm-tooling/use-connection-strings-xrm-tooling-connect#create-a-connection-string)

## Dynamics 365: Data Exporter
Dynamics 365 Data Exporter using Capgemini.Xrm.DataMigration Engine.

### Variables

![dataexporter.png](./.attachments/dataexporter.png)

Name | Description
--- | ---
Export Record Batch Size | The number of records that can be in each export file.
Export Query Page Size | The page size that will be used in the query to retrieve the records.
Export Query Top Count | The maximum amount of records that will be retrieved for an entity.
Schema Filepath | The filepath to the schema.
JSON Output Folderpath | The folderpath where the exported files will be outputted.
Connection String | ConnectionString to Dynamics 365 instance. [Microsoft Connection String Guide](https://docs.microsoft.com/en-us/dynamics365/customer-engagement/developer/xrm-tooling/use-connection-strings-xrm-tooling-connect#create-a-connection-string)
Only Active Records | A flag to determine whether only Active records should be exported.
Export Config Filepath | Optional: Filepath to Export Config file.
Treat Warnings as Errors | A flag to determine whether warnings should be treated as errors.

## Dynamics 365: Data Importer
Dynamics 365 Data Importer using Capgemini.Xrm.DataMigration Engine.

### Variables

![dataimporter.png](./.attachments/dataimporter.png)

Name | Description
--- | ---
JSON Folderpath | The folderpath to the exported JSON files to be imported.
Connection String | ConnectionString to Dynamics 365 instance. [Microsoft Connection String Guide](https://docs.microsoft.com/en-us/dynamics365/customer-engagement/developer/xrm-tooling/use-connection-strings-xrm-tooling-connect#create-a-connection-string)
Max Threads | Maximum threads to be used during import.
ExecuteMultiple Batch Size | The maximum number of records for each ExecuteMultiple request. Dynamics 365 default maximum is 1000.
Ignore System Fields | Flag that determines whether system fields should be ignored.
Ignore Status Fields | Flag that determines whether status fields should be ignored.
Use CSV | Flag that determines if the import is to use CSV files instead of JSON.
Schema File Path (for CSV Import only) | If 'Use CSV' is ticked, the filpath to the schema.
Import Config Filepath | Optional: Filepath to Import Config file.
CSV Files to Import | You can assign either 'CSV Files to Import' or 'Import File Filter' or neither, but not both.
Import File Filter | You can assign either 'CSV Files to Import' or 'Import File Filter' or neither, but not both.
Treat Warnings as Errors | A flag to determine whether warnings should be treated as errors.

## Dynamics 365: Delete Solution
Delete Dynamics 365 Solution.

### Variables

![deletesolution.png](./.attachments/deletesolution.png)

Name | Description
--- | ---
Solution Name | The name of the Dynamics 365 Solution to be deleted.
Connection String | ConnectionString to Dynamics 365 instance. [Microsoft Connection String Guide](https://docs.microsoft.com/en-us/dynamics365/customer-engagement/developer/xrm-tooling/use-connection-strings-xrm-tooling-connect#create-a-connection-string)

## Dynamics 365: Deploy Solution
Deploy Dynamics 365 Solution managed or unmanaged using async import operation.

### Variables

![deploysolution.png](./.attachments/deploysolution.png)

Name | Description
--- | ---
Solution Name | The name of the Dynamics 365 Solution to deploy.
Solution Filepath | The filepath to the Dynamics 365 Solution to be imported.
Connection String | ConnectionString to Dynamics 365 instance. [Microsoft Connection String Guide](https://docs.microsoft.com/en-us/dynamics365/customer-engagement/developer/xrm-tooling/use-connection-strings-xrm-tooling-connect#create-a-connection-string)
Overwrite Unmanaged Customisations | Flag that determines whether the 'Overwrite Unmanaged Customisations' will be set during import.
Release Artifact Build Number | The build number for the artefact that contains the solution.
Force Update | Flag that determines whether the Update should be forced. If ticked, the deployment will be forced through even if the version number has not changed.
Use Stage for Upgrade | Flag that determines whether 'Stage for Upgrade' will be used to import.
Publish Changes | Flag that determins whether the changes will be published after the import is completed.
Activate Workflows | Flag that determines whether all workflows in the solution should be activated after the import is completed.

## Dynamics 365: Audit Report Generator
Generates detailed reports on components within a Dynamics 365 instance.

### Variables

![auditreportgenerator.png](./.attachments/auditreportgenerator.png)

Name | Description
--- | ---
Connection String | ConnectionString to Dynamics 365 instance. [Microsoft Connection String Guide](https://docs.microsoft.com/en-us/dynamics365/customer-engagement/developer/xrm-tooling/use-connection-strings-xrm-tooling-connect#create-a-connection-string)
OutputDir | Output directory where the reports will be created.
Report Name | The name of the generated report.
Recipient Email List | The list of recipient email addresses that the generated reports will be sent to.
SendGrid Key | The key for the SendGrid email account that will be used to send the reports.
Generate JSON Report | Specify if a JSON version of the report should be created.
Generate XML Report | Specify if an XML version of the report should be created.
Generate Excel Report | Specify if a Microsoft Excel version of the report should be created.
Publishers Filter | Specifies the semi-colon separated list of publishers whose Dynamics 365 solutions should be included in the audit. E.g. Microsoft;Capgemini

## Dynamics 365: PackageDeployer Import Word Templates
Imports Word Templates to Dynamics 365 using PackageDeployer config file.

### Variables

![packagedeployerimportwordtemplates.png](./.attachments/packagedeployerimportwordtemplates.png)

Name | Description
--- | ---
Connection String | ConnectionString to Dynamics 365 instance. [Microsoft Connection String Guide](https://docs.microsoft.com/en-us/dynamics365/customer-engagement/developer/xrm-tooling/use-connection-strings-xrm-tooling-connect#create-a-connection-string)
PackageDeployer Pkg Folderpath | The folderpath to the PackageDeployer Pkg folder.

## Dynamics 365: Publish All Customizations
Publish All Customizations in the Dynamics 365 instance.

### Variables

![publishallcustomizations.png](./.attachments/publishallcustomizations.png)

Name | Description
--- | ---
Connection String | ConnectionString to Dynamics 365 instance. [Microsoft Connection String Guide](https://docs.microsoft.com/en-us/dynamics365/customer-engagement/developer/xrm-tooling/use-connection-strings-xrm-tooling-connect#create-a-connection-string)

## Dynamics 365: PackageDeployer Activate/Deactivate Processes
Activates or Deactivates Dynamics 365 processes based on the PackageDeployer config file.

### Variables

![packagedeployeractivatedeactivateprocesses.png](./.attachments/packagedeployeractivatedeactivateprocesses.png)

Name | Description
--- | ---
Connection String | ConnectionString to Dynamics 365 instance. [Microsoft Connection String Guide](https://docs.microsoft.com/en-us/dynamics365/customer-engagement/developer/xrm-tooling/use-connection-strings-xrm-tooling-connect#create-a-connection-string)
PackageDeployer Pkg Folderpath | The folderpath to the PackageDeployer Pkg folder.

## Dynamics 365: PackageDeployer Enable/Disable SLA
Enables or disables SLAs based on the PackageDeployer config.

### Variables

![packagedeployerenabledisablesla.png](./.attachments/packagedeployerenabledisablesla.png)

Name | Description
--- | ---
Connection String | ConnectionString to Dynamics 365 instance. [Microsoft Connection String Guide](https://docs.microsoft.com/en-us/dynamics365/customer-engagement/developer/xrm-tooling/use-connection-strings-xrm-tooling-connect#create-a-connection-string)
PackageDeployer Pkg Folderpath | The folderpath to the PackageDeployer Pkg folder.
Enable SLAs | If ticked, SLAs will be enabled, if not, SLAs will be disabled.
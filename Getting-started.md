# Download the plugin

Visit the [Azure DevOps Marketplace](https://marketplace.visualstudio.com/items?itemName=securitycompass.sdelements) listing and select to install or download the extension.

For on-premise TFS installs download the .vsix file to a temporary location.

# Create an SD Elements service endpoint

After the extension is installed, navigate to the Azure DevOps project settings and create a new service endpoint to your SD Elements instance.

![Create service connection](https://raw.githubusercontent.com/wiki/sdelements/sdelements-azuredevops-plugin/images/sdelements-azure-devops-new-service-connection.png)

Enter the SD Elements instance URL as well as your APIv2 token. The APIv2 token can be found in SD Elements by visiting menu option "Your Name > API". Refer to the [online documentation](https://docs.sdelements.com/) for more details.

![Enter service connection details](https://raw.githubusercontent.com/wiki/sdelements/sdelements-azuredevops-plugin/images/sdelements-azure-devops-service-connection.png)

# Add  SD Elements Risk Policy Check to Pipeline

In your pipeline add a new task and select "SD Elements Risk Policy Check" from the "Build" list.

![Add SD Elements task](https://raw.githubusercontent.com/wiki/sdelements/sdelements-azuredevops-plugin/images/sdelements-azure-devops-add-task.png)

Select the task in the pipeline and enter the required fields,

![Configure SD Elements task](https://raw.githubusercontent.com/wiki/sdelements/sdelements-azuredevops-plugin/images/sdelements-azure-devops-configure-task.png)

* **Server Endpoint**: Select the service endpoint defined earlier from the dropdown. Alternatively, a new endpoint can be created ad hoc, as well.
* **Project ID**: Enter the ID of the SD Elements project. The Project ID is identified on the "Overview" page.

For example, the Project ID is 2455 in the screenshot below:

![SD Elements project overview](https://raw.githubusercontent.com/wiki/sdelements/sdelements-azuredevops-plugin/images/sdelements-project-overview-project-id.png)

Save your pipeline changes.

#  SD Elements Risk Policy Check build behavior

The SD Elements Risk Policy Check task succeeds or fails according to its Risk policy compliance status.

## Build Pass

The task succeeds when the SD Elements project meets its Risk policy requirements.

![SD Elements project overview](https://raw.githubusercontent.com/wiki/sdelements/sdelements-azuredevops-plugin/images/sdelements-azure-devops-build-pass.png)

## Build Failure

The task fails when the SD Elements project does not meets its Risk policy requirements.

![SD Elements project overview](https://raw.githubusercontent.com/wiki/sdelements/sdelements-azuredevops-plugin/images/sdelements-azure-devops-build-failure.png)

* A link to the SD Elements project is included in the error message: open the URL to learn how to bring the project into compliance.

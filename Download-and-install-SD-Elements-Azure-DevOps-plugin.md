# Download the plugin

Visit the [Azure DevOps Marketplace](https://marketplace.visualstudio.com/items?itemName=securitycompass.sdelements) listing and select to install or download the extension.

For on-premise TFS installs download the .vsix file to a temporary location.

# Create an SD Elements service endpoint

After the extension is installed, create a new service endpoint to your SD Elements instance.

![Create service connection](https://raw.githubusercontent.com/wiki/sdelements/sdelements-azuredevops-plugin/images/sdelements-azure-devops-new-service-connection.png)

Enter the SD Elements instance URL as well as your APIv2 token. The APIv2 token can be found in SD Elements by visiting menu option "Your Name > API". Refer to the [online documentation](https://docs.sdelements.com/) for more details.

![Enter service connection details](https://raw.githubusercontent.com/wiki/sdelements/sdelements-azuredevops-plugin/images/sdelements-azure-devops-service-connection.png)

# Add SD Elements plugin to Pipeline

In your pipeline add a new task and select "SD Elements" from the "Build" list.

![Add SD Elements task](https://raw.githubusercontent.com/wiki/sdelements/sdelements-azuredevops-plugin/images/sdelements-azure-devops-add-task.png)

Select the task in the pipeline and enter the required fields,

![Configure SD Elements task](https://raw.githubusercontent.com/wiki/sdelements/sdelements-azuredevops-plugin/images/sdelements-azure-devops-configure-task.png)

* **Server Endpoint**: Select the service endpoint defined earlier from the dropdown. Alternatively, a new endpoint can be created ad hoc, as well.
* **Project ID**: Enter the ID of the SD Elements project. The Project ID is identified on the "Overview" page.

For example, the Project ID is 2455 in the screenshot below:

![SD Elements project overview](https://raw.githubusercontent.com/wiki/sdelements/sdelements-azuredevops-plugin/images/sdelements-project-overview-project-id.png)

Save your pipeline changes.
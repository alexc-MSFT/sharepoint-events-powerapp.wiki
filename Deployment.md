# Deploying the solution

_Note - These deployment steps are high level and assume a proficient level of knowledge of the Power Platform and how to run PnP PowerShell. It also assumes you have PnP PowerShell installed on your machine. If you don't, simply run the following command from a PowerShell prompt._

`Install-Module PnP.PowerShell`

_If you have an existing list in your SharePoint site named 'Events', please delete this list or the template application will fail. The name of the list used in this solution is also called 'Events'._

1. Create a SharePoint site OR use an existing site to store the lists (you may already have an existing site e.g. your Intranet that you wish to use).
2. Connect to your site using PnP PowerShell - 

`Connect-PnPOnline -Url "Pathtoyoursharepointsite" -Interactive`

3. Run the following PnP PowerShell cmdlet to apply the provisioning template - 

`Invoke-PnPSiteTemplate -Path "Pathtothetemplatefile" -ClearNavigation` 

Replace 'pathtothetemplatefile' with the local path to the template XML file e.g. "C:\users\johndoe\desktop\sitetemplate.xml"

4. Verify the SharePoint site contains the 3 lists - 'Events', 'Event Images' and 'Event Attendees' 

5. Import the Power App

6. Edit the Power App and update the data sources - you will need to remove the 3 lists from the data sources pane and re-add them. They may appear that they are pointing correctly but they will be pointing at the tenant the app was exported from. Simply remove them, point to your SharePoint site and add the 3 lists again.

7. Edit the flows - You will need to edit **each flow** and update the SharePoint actions to point at your SharePoint site and lists. I am assuming that you have the knowledge to know how to do this. In the future I will look to add variables to make this process easier. Each flow has SharePoint actions in it so make sure you edit each one.

8. Edit the Power App and update the admins group - Open the Power App in edit mode and locate the 'OnStart' function. Update the following code, replacing the GUID with the Id of your security group - 

`Office365Groups.ListGroupMembers("05d73b8d-a3d1-4eaf-8c7d-7593d6e35c33").value`

9. Save and publish the Power App. 

10. Get the unique Id for the Power App from your tenant - Navigate to the Power Apps portal, select the app and click 'Details' on the menu bar. Copy the 'App ID' value.

11. Embed the app in a SharePoint page. I would recommend using the 'Embed' Web Part and defining your own size. This works much better than the native Power Apps Web Part in terms of how it looks on the page. You can use the following embed code, replace the GUID after /apps/ with the Id you copied above. Feel free to change the size as you see fit.

`<iframe width="1024px" height="400px" src="https://web.powerapps.com/webplayer/iframeapp?source=iframe&amp;screenColor=rgba(104,101,171,1)&amp;appId=/providers/Microsoft.PowerApps/apps/6cfd9913-5dac-48f8-b096-520fdf9ece6c"></iframe>`

12. Republish your SharePoint page.

13. Deployment should now be complete! 😀
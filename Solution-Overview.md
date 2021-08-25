This solution was created to mimic the out of the box SharePoint modern Events Web Part. I developed this as a POC for a customer who wanted event registration functionality for their new Intranet.

The solution contains the following components:

* Canvas Power App ('Event Registration')
* 'Event Registration' Power Automate flow - Registers/unregisters users from events and creates appointments in Outlook calendars.
* 'Upload event image' Power Automate flow - Uploads images for events into a SharePoint document library ('Event Images') when an admin creates an event.
* 'Email Event Attendees' Power Automate flow - Sends an email to all attendees of an event (triggered from the Power App). 
* SharePoint Lists - 'Events', 'Event Images' and 'Event Attendees' (created using a PnP template). 

## Viewing and registering for Events

From the main screen of the app users can view upcoming events, events they have registered for and past events. Clicking on an event tile displays further details about the event including the full description. Users can register for events by clicking the 'Register' buttons. This triggers the 'Event Registration' flow which creates an item in the 'Event Attendees' SharePoint list and creates an event in the users' Outlook Calendar.

[[/Images/register-event.png|Registering for an event]]

Once a user has registered for an event, a checkmark appears next to the event to show they are registered.   

[[/Images/registered-event.png|Registered for an event]]

A user can unregister for an event by clicking the 'Unregister' button, this will remove the event from their Outlook calendar by executing the same Power Automate Flow.

Users can use the tabs at the top to their events and past events.

## Admin Functionality

Users that are members of the admins group (security group in your tenant) which you have defined in the OnStart event of the app, will see the admin tile. 

[[/Images/admin-tile.png|Admin tile]]

_Note - There is a 'Settings' option in the admin menu. This simply navigates back to the main screen now and has not been implemented yet. _

Admins can carry out the following tasks:

* Create events
* Delete/edit events
* View event attendees
* Email event attendees

[[/Images/admin-screen.png|Admin screen]]

### Creating Events

Admins can create events by clicking the 'Create event' option in the admin menu. Simply fill out the form, add an optional image and click 'Save'. It's worth noting that in addition to creating the event as a list item in the SharePoint list, this also triggers the 'Upload event image' to upload the image to the SharePoint site and edit the list item to link to item. It's also worth noting that it can take time for the image to appear in the app as the flow uploads the image in the background so occasionally it is necessary to click refresh. 

I think the app could benefit from a timer being added to automatically refresh - one for later hopefully!

[[/Images/createevent-screen.png|Creating an event]]

### Editing/Deleting Events

From the 'Manage events' screen, admins can delete and edit events using the icons provided. They can also view the attendees of an event by clicking the people icon.

[[/Images/manageevents-screen.png|Manage events]]

### View/Email attendees

When viewing the attendees for an event, admins can email the attendees by clicking the email icon or print a list of the attendees using the print icon. Emailing attendees triggers the 'Email event attendees' flow. Printing attendees uses a dedicated print attendees screen and the new Print() function in Power Apps.

[[/Images/viewattendees-screen.png|View attendees]]

[[/Images/email-attendees.png|Email attendees]]

[[/Images/printattendees-screen.png|Print attendees]]

## SharePoint Site

The solution uses SharePoint lists, mainly because it was designed to be embedded within a SharePoint page. In the future I may create a version that uses Dataverse or Dataverse for Teams. 

The following lists are used:

* Events - Contains the events. Note - this is **not** a calendar list as Power Apps does not work with calendar lists.
* Event Images - Document library storing the event images. Event list items link to these images.
* Event Attendees - Stores attendees for each event. The attendee is stored in a 'Person or Group' column and there is a column to store the EventID (Id of the list item in the Events list). There is also a column called 'Attendee Event ID' which stores the unique Id of the event in the users' Outlook calendar. This is stored so we can retrieve it later when unregistering from an event.






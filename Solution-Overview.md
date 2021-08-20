This solution was created to mimic the out of the box SharePoint modern Events Web Part. I developed this as a POC for a customer who wanted event registration functionality for their new Intranet.

The solution contains the following components:

* Canvas Power App ('Event Registration')
* 'Event Registration' Power Automate flow - Registers/unregisters users from events and creates appointments in Outlook calendars.
* 'Upload event image' Power Automate flow - Uploads images for events into a SharePoint document library ('Event Images') when an admin creates an event.
* 'Email Event Attendees' Power Automate flow - Sends an email to all attendees of an event (triggered from the Power App). 
* SharePoint Lists - 'Events', 'Event Images' and 'Event Attendees' (created using a PnP template). 

## Viewing and registering for Events

From the main screen of the app users can view upcoming events, events they have registered for and past events. Clicking on an event tile displays further details about the event including the full description. Users can register for events by clicking the 'Register' buttons. This triggers the 'Event Registration' flow which creates an item in the 'Event Attendees' SharePoint list and creates an event in the users' Outlook Calendar.

Once a user has registered for an event, a checkmark appears next to the event to show they are registered.   

A user can unregister for an event by clicking the 'Unregister' button, this will remove the event from their Outlook calendar by executing the same Power Automate Flow.

Users can use the tabs at the top to their events and past events.

## Admin Functionality

Users that are members of the admins group

### Creating Events

Admins can create events


Some points to note about the solution in its current state:

* Currently the admin tile does not display when there are no events.
* There may be some delegation warnings in the Power App - mainly on the Events screen. It was envisaged that old events would be removed to avoid this being an issue. I will try and resolve this in the future or feel free to help 😀.
* The name of the events list is 'Events' which conflicts with the out of the box list name. For now you will need to delete your existing list if you have one. In the future I will change the name of the list used in this solution.
* The app is not fully responsive at the moment and will only resize to a degree, I do plan to implement this in a future version and use containers - any help appreciated!
* The flows are not using variables for the SharePoint site/lists. At a future point I would like to add variables for these and potentially extend the solution further to use Environment Variables. 
* Branding - All controls have fixed colours/styles at the moment, at a later date I will likely implement a collection to store the branding allowing it to easily be changed.
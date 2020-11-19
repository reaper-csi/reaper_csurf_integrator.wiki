## GoPage
Use "GoPage" to switch between Pages in CSI. Example: in the below example, there are two Pages, one called "Home" which is used for more day-to-day duties, and a second Page where the surfaces are specifically configured for a more "Mix" oriented workflow. 

The Pages are already setup in CSI's preferences, buttons on surface are assigned to switch between Pages. This is similar to GoZone, but can impact multiple surfaces in CSI.

````
Zone "Buttons|"
	Previous 	GoPage "Home" // goes directly to a named Page
	Next 		GoPage "Mix"
        Cycle           NextPage // cycles through the Pages
ZoneEnd
````
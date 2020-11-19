## GoPage
Use "GoPage" to switch between Pages in CSI

The Pages are already setup in CSI's preferences, buttons on surface are assigned to switch between Pages. This is similar to GoZone, but can impact multiple surfaces in CSI.

````
Zone "Buttons|"
	HomeButton 	GoPage "Home" // goes directly to a named Page
        Cycle           NextPage // cycles through the Pages
ZoneEnd
````
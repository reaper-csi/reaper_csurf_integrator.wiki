## GoPage and NextPage
Use "GoPage" to jump between Pages in CSI. Use NextPage to cycle between [Pages](https://github.com/GeoffAWaddington/reaper_csurf_integrator/wiki/Conceptual-Overview#pages).

The Pages need to already be setup in CSI's preferences, and then buttons on surface can be assigned to switch between Pages. This is similar to GoZone, but can impact multiple surfaces in CSI.

````
Zone "Buttons|"
	HomeButton 	GoPage "Home" // goes directly to a named Page
        Cycle           NextPage // cycles through the Pages
ZoneEnd
````
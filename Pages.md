Within CSI's preferences, you can create one or more Pages, with each Page containing the configuration information for whatever Surfaces and Actions you want CSI to recognize. Only one Page can be active in Reaper at any time, but you can switch between Pages easily. So for example, you might have a Recording Page and a Mixing Page, with the physical elements on your Surfaces (eg. buttons, faders, etc) mapped to different actions in each. You can have surfaces included, left out, or even defined completely differently on each different Page. Example: maybe in one page, your Jogwheel acts as an encoder (e.g. to control master volume), and in another page it acts as a series of button presses to allow you to move the edit cursor forwards or backwards (e.g. the Jogwheel zone of the mcu_jogwheel.zon file). 

Switching pages is instantaneous and works similar to activating a new zone. 

To create a Page:

1. Open Reaper's Preferences -> Control/OSC/Web
2. Select CSI
3. Click Edit to open the CSI Settings
4. On the left side of the CSI Settings, you can add a Page by clicking the Add button
5. Highlight the name of the Page you want to edit from the left, and add or modify surfaces on the right-hand portion of the screen

![CSI Settings Add Page Image](https://i.imgur.com/GtvtjFF.png)

CSI requires at least one page, and as a best practice, your first page should be called "Home" - any pages you create beyond that can be named whatever you'd like.

If you select a Page and click the Edit button, there are some options for...

![CSI Page Settings Image](https://i.imgur.com/sdKCT8V.png)

**Track visibility on surface follows**: select Mixer Control Panel to have the surface visibility follow Reaper's MCP or Track Control Panel to have it follow the TCP

**Banks with other checked Pages**: if checked, this will ensure your Pages will stay in 'sync'. So if you're banked to a particular place in the mixer and then change Pages, you stay in the same place.

**Reaper GUI follows surface**: if checked, the on screen Mixer/Arrange window will bank with the surfaces. Can also be enabled/disabled with the [ToggleScrollLink](https://github.com/GeoffAWaddington/reaper_csurf_integrator/wiki/ToggleScrollLink) action.

## Paging Actions
The Pages need to already be setup in CSI's preferences and then buttons on surface can be assigned to switch between Pages. This is similar to GoZone, but can impact multiple surfaces in CSI.

Use the CSI **GoPage** action to jump between Pages in CSI. Use **NextPage** to cycle between Pages.

In the below example, the surface has a button called "All" which we're using to activate the Home page, and there's a second button called "Channel" which we're using to enter a page called Mix. The Cycle button would cycle between the pages
````
Zone "Buttons|"
	All             GoPage "Home" // Activates the Home page
        Channel         GoPage "Mix"  // Activates the Mix page
        Cycle           NextPage      // Cycles through the Pages
ZoneEnd
````

## PageNameDisplay
This action can be assigned to a Display widget in order to show the name of the currently active Page.

```
MainDisplay     PageNameDisplay
```
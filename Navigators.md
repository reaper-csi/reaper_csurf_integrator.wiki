Navigators provide the context for the Actions triggered within our Zone. 

Navigators (if present) MUST be on the second line of the Zone definition.

For example, if we’ve got a Fader widget bound to the TrackVolume action, which track will it change the Volume on? The selected track? The Master Track? 

````
Zone “MyWidgets”
    Fader TrackVolume
EndZone
````

Well, the answer depends on which Navigator we associate with the Zone:

## Available Navigators
The full list of available navigators in CSI is as follows:

```
TrackNavigator
SelectedTrackNavigator
TrackSendSlotNavigator
TrackReceiveSlotNavigator
TrackFXMenuSlotNavigator
SelectedTrackSendNavigator
SelectedTrackReceiveNavigator
SelectedTrackFXMenuNavigator
SelectedTrackSendSlotNavigator
SelectedTrackReceiveSlotNavigator
FocusedFXNavigator
MasterTrackNavigator
```

The below chart (view in a new tab to see full screen) is meant to help provide a quick reference guide for each navigator and how/when to use them.
![img](https://imgur.com/USwSnEE.png)


## TrackNavigator
````
Zone "Channel|"
	TrackNavigator
	Fader|  			TrackVolume
ZoneEnd
````
The TrackNavigator is what CSI uses to manage navigation and control of widgets that may impact multiple tracks. Example: you have an 8-fader surface with 8 rotaries, 8 solo, and 8 mute buttons that you'll want assigned to different tracks. This is where TrackNavigator differs from SelectedTrackNavigator - since we have more than one fader, and we will want to assign them to more than the selected track. 

In the above example, the faders are controlling TrackVolume across multiple tracks. You'll notice the use of the pipe character (located by pressing shift+backslash on your keyboard): see the section on setting up [[Zones]] for more details on why.

## SelectedTrackNavigator
````
Zone “MyWidgets”
    SelectedTrackNavigator
    Fader TrackVolume
EndZone
````

Using the SelectedTrackNavigator will mean that the actions in that Zone act in the context of the currently selected track. The Fader will change the selected track’s volume, TrackPan alters Pan settings, etc. SelectedTrackNavigator is especially useful for tasks like setting the automation mode, record arming, or toggling input monitoring states for the selected track if, for instance, your surface doesn't have multiple sets of buttons for these actions for each channel. SelectedTrackNavigator is how that one Read or Write knob can be setup to work on an 8-fader surface -- the single button sets the automation mode for the selected track only.

## TrackSendSlotNavigator
Navigate sends slot for each channel on your surface (e.g. slot 1 on Channel 1, slot 1 on Channel 2, slot 1 on channel 3). Use the appropriate slot bank action to see the next set of send slots.

```
Zone "TrackSendSlot"
     TrackSendSlotNavigator
     DisplayUpper|      TrackSendNameDisplay
     DisplayLower|      TrackSendVolumeDisplay
     Fader|             TraclSendVolume
     BankLeft           SendSlotBank "-1"
     BankRight          SendSlotBank "1"
ZoneEnd
```

## TrackReceiveSlotNavigator
Navigate receive slots for each channel on your surface (e.g. slot 1 on Channel 1, slot 1 on Channel 2, slot 1 on channel 3). Use the appropriate slot bank action to see the next set of receive slots.  

```
Zone "TrackReceiveSlot"
     TrackReceiveSlotNavigator
     DisplayUpper|      TrackReceiveNameDisplay
     DisplayLower|      TrackReceiveVolumeDisplay
     Fader|             TrackReceiveVolume
     BankLeft           ReceiveSlotBank "-1"
     BankRight          RecieveSlotBank "1"
ZoneEnd
```

## MasterTrackNavigator
````
Zone “MyWidgets”
    MasterTrackNavigator
    Fader TrackVolume
EndZone
````

Alternatively, using a MasterTrackNavigator means all those same actions act in the context of the Master Track. TrackVolume, TrackPan, etc will all affect the Master Track, regardless of which tracks are selected.
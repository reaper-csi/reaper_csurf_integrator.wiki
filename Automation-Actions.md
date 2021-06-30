# Automation Actions

## TrackAutoMode
Use the CSI Action TrackAutoMode to assign a button to each of Reaper's Track Automation Modes. These actions require a navigator. The most common use-case will be that pressing the "Write" button enters the selected track into Write Mode. For this to work, we need to have these buttons in a zone with a SelectedTrackNavigator.

Here is an example of buttons mapped to each of the 5 automation modes in Reaper.

```` 
Zone "SelctedChannel"
        SelectedTrackNavigator
	Trim 				TrackAutoMode 0 	//Trim
	Read 				TrackAutoMode 1 	//Read
	Touch 				TrackAutoMode 2 	//Touch
	Write 				TrackAutoMode 3 	//Write
	Latch				TrackAutoMode 4 	//Latch
        Drop                            TrackAutoMode 5 	//LatchPreview
ZoneEnd
```` 

Now, if you had a surface or console with dedicated buttons automation buttons for each channel on the surface, you could then put them in a zone using the standard TrackNavigator, and using the pipe character syntax to map each button to each channel. These types of surfaces are not very common though.

## GlobalAutoMode
GlobalAutoMode is used to set Reaper's Global Automation override mode. You may want to use a modifier and put it in the same Zone as your other automation buttons as shown in the example below.

```
Zone "Buttons"
     SelectedTrackNavigator
     Read     TrackAutoMode 1     // Read
     Touch    TrackAutoMode 2     // Touch
     Write    TrackAutoMode 3     // Write
     Latch    TrackAutoMode 4     // Latch
     Trim     TrackAutoMode 0     // Trim

     Shift+Trim     GlobalAutoMode 0     // Global Trim
     Shift+Read     GlobalAutoMode 1     // Global Read
     Shift+Touch    GlobalAutoMode 2     // Global Touch
     Shift+Write    GlobalAutoMode 3     // Global Write
     Shift+Latch    GlobalAutoMode 4     // Global Latch
ZoneEnd
```

## CycleTrackAutoMode
Use the CSI action CycleTrackAutoMode when you're looking to cycle through the various automation modes in Reaper. Note: "Write" mode is left out by design in order to prevent accidental writing or over-writing of automation while cycling through modes.

Here Shift+RecordArm will cycle through the various automation modes.
```` 
	Shift+RecordArm|	CycleTrackAutoMode
```` 

Now, if your surface has displays and you'd like to see the name of the automation mode appear on the surface that can be done by adding the name of the display widget after the CSI action. In the below example, I'm using the upper display of an MCU device to show the automation mode.

```` 
	Shift+RecordArm|	CycleTrackAutoMode DisplayLower|
```` 

## TrackAutoModeDisplay
TrackAutoModeDisplay can be combined with a TrackNavigator or SelectedTrackNavigator to show you the current automation mode. In this example, pushing RotaryB7 will cycle through the automation mode on the selected track and the corresponding display will tell us which mode it's in.

```
Zone "SelectedTrack"
SelectedTrackNavigator

RotaryPushB7 CycleTrackAutoMode
DisplayRotaryPushB7 TrackAutoModeDisplay
```
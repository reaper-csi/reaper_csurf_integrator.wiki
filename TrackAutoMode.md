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
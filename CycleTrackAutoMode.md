Use the CSI action CycleTrackAutoMode when you're looking to cycle through the various automation modes in Reaper. Note: "Write" mode is left out by design in order to prevent accidental writing or over-writing of automation while cycling through modes.

Here Shift+RecordArm will cycle through the various automation modes.
```` 
	Shift+RecordArm|	CycleTrackAutoMode
```` 

Now, if your surface has displays and you'd like to see the name of the automation mode appear on the surface that can be done by adding the name of the display widget after the CSI action. In the below example, I'm using the upper display of an MCU device to show the automation mode.

```` 
	Shift+RecordArm|	CycleTrackAutoMode DisplayLower|
```` 

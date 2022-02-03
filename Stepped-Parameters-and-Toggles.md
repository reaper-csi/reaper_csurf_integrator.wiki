This page will cover mapping toggles and stepped parameters to buttons. Visit the [Encoders](https://github.com/GeoffAWaddington/reaper_csurf_integrator/wiki/Encoders#stepped-parameters) page for details on how to make stepped parameters to an endless rotary encoder.

# Toggles [ Two Steps ]

Any on/off type of parameter needs to be mapped in CSI using a syntax where the off position is normalized to a value of 0.0 and the on position is normalized to a value of 1.0. These get placed in brackets following the parameter or CSI action. 

The below example illustrates the syntax for a simple on/off toggle mapped to a button:
```
SomeButton     FXParam 10 [ 0.0 1.0 ]
```
As your about to discover, this type of syntax is the same regardless of how many steps you have.

# Parameter Resets [ One Step ]
You can even use the same syntax above to reset parameters to a particular default value that you define in the zone file. This can be a very efficient way to reset your pans, volume, input/output gains or re-center bipolar FX knobs in a plugin.zon file, etc.

In this example, Shift+Select will reset the fader to unity gain, RotaryPush will reset the pan to center, Shift+RotaryPush will reset the Pan Width to the maximum width, and so on for Pan Left and Pan Right.
```
Select|              TrackUniqueSelect
Fader|               TrackVolume        
Shift+Select         TrackVolume [ 0.716 ]  // Sets fader to unity gain
Rotary|              TrackPan "1"
RotaryPush|          TrackPan [ 0.5 ]       // Centers Pan
Shift+Rotary|        TrackPanWidth
Shift+RotaryPush|    TrackPanWidth [ 1.0 ]  // Maxes out the track width
Option+Rotary|       TrackPanL 
Option+RotaryPush|   TrackPanL [ 0.0 ]      // Full left
Rotary|              TrackPanR
Control+RotaryPush|  TrackPanR [ 1.0 ]      // Full right
```

# Stepped Parameters [ Multiple Steps ]
Mapping multiple steps is essentially the same as mapping a toggle, there are just more steps that need to be added to the list. When you're mapping multiple steps an ascending list will loop back to the beginning when it reaches the end of the list. A descending list will not loop. This is by design to avoid someone accidentally blasting themselves with volume if they assign a limiter's gain to stepped parameter list and suddenly go from silence [ 0.0 ] position to full blast [ 1.0 ] when they cycle through the list.

```
Zone "VST: TR5 Tape Machine 80 (IK Multimedia)" "Tape Machine 80"
FocusedFXNavigator
Button1  FXParam 3 [ 0.0 0.34 0.67 1.0 ]      // Step up a list: this WILL loop
Button2  FXParam 3 [ 1.0 0.67 0.34 0.0 ]      // Step down: this will NOT loop
ZoneEnd
```
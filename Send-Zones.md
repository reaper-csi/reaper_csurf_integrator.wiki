# Send Zones
You can use CSI to create zones for any Sends on the selected track in Reaper. The idea with Send zones is that you'd use them on a multi-display+fader surface, and sends 1 through 8 on the actively selected track would cascade from channels 1 through 8 on your surface. So display 1 would show send slot 1 for the selected track, and you could use fader 1 to control the send level, and so on for Display 2 and fader 2 for send slot 2, etc. 

**Note:** You'll have to setup the number of Sends (example: I have 8 faders I want to map up to 8 sends to) in your CSI Device Preferences.

## Send Mapping and Unmapping
The CSI action MapSelectedTrackSendsToWidgets needs to be assigned to a widget (e.g. a button on your surface) or virtual widget (e.g. OnTrackSelection) to engage the sends. 
```
Zone "Buttons"
      Send     MapSelectedTrackSendsToWidgets
ZoneEnd
```

Or, if you want the act of selecting a track to automatically map your sends, you could set that up like this...
```
Zone Home
     IncludedZones
     OnTrackSelection MapSelectedTrackSendsToWidgets
     IncludedZonesEnd
ZoneEnd
```

Then you'll also need a GoZone "Home" somewhere in your surface zone file to un-map sends and get back Home.
```
Zone "Buttons"
     Send        MapSelectedTrackSendsToWidgets
     Cancel      GoZone "Home"
ZoneEnd
```

Or, if you'd want to manually unmap the sends, you could assign the Unmap action to a button or modifer+button combo...
```
     Shift+Send   UnmapSelectedTrackSendsFromWidgets
```

## SelectedTrackSend Zone Example
**Note:** SelectedTrackSend zones are a special type of zone so your send zone must be named "SelectedTrackSend" (exactly) and must use the SelectedTrackSendNavigator as shown below. Sends will then engage for the selected track in Reaper.

Here's an example of a typical MCU send zone.
```
Zone "SelectedTrackSend"
     SelectedTrackSendNavigator
     DisplayUpper|                      TrackSendNameDisplay
     DisplayLower|                      TrackSendVolumeDisplay
     Mute|                              TrackSendMute
     Fader|                             TrackSendVolume
     Rotary|                            TrackSendPan
     RotaryPush|                        NoAction
ZoneEnd
```

## Send Actions
The available send zone actions are shown below.
```
TrackSendVolume
TrackSendPan
TrackSendMute
TrackSendPrePost
TrackSendInvertPolarity
TrackSendNameDisplay
TrackSendVolumeDisplay
TrackSendPanDisplay
TrackSendPrePostDisplay
MapSelectedTrackSendsToWidgets
UnmapSelectedTrackSendsFromWidgets
```
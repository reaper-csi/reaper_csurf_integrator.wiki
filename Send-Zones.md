You can use CSI to create zones for any Sends on the selected track in Reaper. The CSI action MapSelectedTrackSendsToWidgets needs to be assigned to a widget (e.g. a button on your surface) or virtual widget (e.g. OnTrackSelection) to engage the sends. Then you'll also need a GoZone "Home" somewhere in your surface zone file to un-map sends and get back Home.

**Note:** Sends are a special type of zone so your send zone must be named "Send" and must use the SendNavigator as shown below. Sends will then engage for the selected track in Reaper.

Here's an example of a zone file that uses buttons to engage the send zone.
```
Zone Home
     IncludedZones
          "Buttons"
     IncludedZonesEnd
ZoneEnd

Zone "Buttons"
     Send                              MapSelectedTrackSendsToWidgets
     Cancel                            GoZone "Home"
ZoneEnd

Zone "Send"
     SendNavigator
     DisplayUpper|                      TrackSendNameDisplay
     DisplayLower|                      TrackSendVolumeDisplay
     Mute|                              TrackSendMute
     Fader|                             TrackSendVolume
     Rotary|                            TrackSendPan
     RotaryPush|                        NoAction
ZoneEnd
```

You'll have to setup the number of Sends (example: I have 8 faders I want to map up to 8 sends to) in your CSI Device Preferences.
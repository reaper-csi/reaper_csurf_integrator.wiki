## Track Receives
Track Receives are like inverse sends. Lets say you're sending multiple mix elements to a "Room Reverb" bus. If you wanted to adjust the amount of reverb on multiple channels using Sends, you'd have to go track by track and adjust the send levels one at a time. A more efficient way would be to map the receives going into the Room Reverb bus, and adjusting the various levels from that one track.

It's ultimately a much more efficient way of controlling multiple send levels feeding the same [receive] bus. Track Receives are useful for reverb adjustments across multiple tracks, cue/headphone mixes, and even adjusting monitor mixes in a live setup.

## Mapping and Unmapping Selected Track Receives
First thing we'll need is a way to map the selected receives on the selected track. You'll need to assign to a button like:
```
SomeButton MapSelectedTrackReceivesToWidgets
```

Or use a virtual widget like:
```
OnTrackSelection MapSelectedTrackReceivesToWidgets
```

Depending on your setup, you can either "GoZone Home" to unmap the TrackReceives, or you can specifically use the unmap action.
```
SomeButton UnmapSelectedTrackReceivesFromWidgets
```

## Receive Zone Example
A Receive zone requires a "ReceiveNavigator" and the zone must be named "Receive" [exactly]. A typical example of a Receive zone is shown below.
```
Zone "Receive"
    ReceiveNavigator
    DisplayUpper|               TrackReceiveNameDisplay
    DisplayLower|               TrackReceiveVolumeDisplay
    Mute|                       TrackReceiveMute
    Fader|                      TrackReceiveVolume
ZoneEnd
```

## Receive Actions
The available receive actions are shown below.
```
TrackReceiveVolume
TrackReceivePan
TrackReceiveMute
TrackReceivePrePost
TrackReceiveInvertPolarity
TrackReceiveNameDisplay
TrackReceiveVolumeDisplay
TrackReceivePanDisplay
TrackReceivePrePostDisplay
```
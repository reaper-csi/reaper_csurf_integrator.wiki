If you read the [[Defining Control Surface Capabilities]] page, you'd know that we define Widgets in our .mst/.ost files to represent the capabilities of our surfaces. I sometimes think of these Widgets (or at least the Message Generator part) as triggers I can use to [[cause certain actions or behaviours|Defining Control Surface Behaviour]] to occur.

If we run with that analogy, then the Widgets on our surfaces are not the only things we may want to use to trigger behaviours. Sometimes we may want to trigger them when certain things occur in Reaper itself, eg when the selected track changes. 

These are called Virtual Widgets. 

We don't have to define them in our MST files, as they are not coming from a control surface. We just need to use them in our zone files like any other Widget.

The number of Channels from config is used to figure out how many ChannelTouch Widgets to make, e.g. OnChannelTouch1 - OnChannelTouch8.

The Virtual Widgets currently defined are:
* OnTrackSelection - fires when a track is selected in Reaper. 
* OnFXFocus - fires when a VST plugin window receives focus in Reaper.
* OnChannelTouchX - fires when a Channel Fader is touched, X represents the Channel -- OnChannelTouch1, OnChannelTouch2, etc.
* OnPageEnter - fires after a new Page has been entered.
* OnPageLeave - fires before the the old Page has been exited.
* OnInitialization -- fires when CSI initializes -- not valid for EuCon -- if needed for EuCon, will add later
* OnEuConFXAreaGainedFocus -- fires when the INSERTS is selected.
* OnEuConFXAreaLostFocus -- fires when the INSERTS is deselected.

As mentioned on the [[Installation]] page, the configuration of your CSI installation is ultimately stored in a file called csi.ini. 

Here's a typical CSI.ini:
```
Page "HomePage" FollowMCP NoSynchPages UseScrollLink NoTrackColoring { 39 255 45 }
MidiSurface "Console1" 7 6 "Console1.mst" "Console1" 0 0 0 0 
MidiSurface "LaunchPad" 6 7 "LaunchPadMiniMK3.mst" "LaunchPadMiniMK3" 0 0 0 0 
OSCSurface "iPad" 8001 9001 "TouchOSCPad.ost" "TouchOSCPad" 0 0 0 0  192.168.2.19
OSCSurface "iPhone" 8000 9000 "TouchOSCPhone.ost" "TouchOSCPhone" 0 0 0 0  192.168.2.11
MidiSurface "A800" 10 8 "RolandA800.mst" "RolandA800" 0 0 0 0 
EuConSurface "EuCon" "EuCon" 64 8 8 0 
```

The line starting with "Page" defines, funnily enough, a Page. In this case I have one called HomePage, which is set to follow the Master Control Panel (MCP) visibility. This let's me set up bankable tracks, so my 16 faders on my BCF2000's can bank across many more tracks in Reaper. TrackColoring is not currently implemented.

All the lines that come after that, starting with MidiSurface, represent each of my control surfaces. 

The order in which the surfaces appear governs how the channels display. Suppose you had a surface with 8 Faders and an extender with 8 Faders. If the surface is listed first it gets 1-8 and the extender gets 9-16, If you put the extender first the extender gets 1-8 and the surface gets 9-16.

Let's look look at one of them:

`MidiSurface "FCB1010" 1 2 "FCB1010.mst" FCB1010 UseZoneLink NoAutoMapSends AutoMapFX NoAutoMapFXMenu NoAutoMapFocusedFX`

From left to right, this states that:
* I have a control surface named FCB1010
* It sends MIDI into Reaper on port 1
* It receives MIDI from Reaper on port 2
* The controls it contains are defined in a file called FCB1010.mst (see [[Defining Control Surface Capabilities]])
* The zones it contains are in a directory called FCB1010 under the Zones directory (see [[Defining Control Surface Behaviour]]
* UseZoneLink means if you use GoZone "someZone" it will send GoZone "someZone" to all surfaces -- this allows you to spread out complex plugins across multiple surfaces -- in this case, each surface has a Zone named "someZone", sending GoZone "someZone" on any surface sends GoZone "someZone" to all surfaces.
* AutoMapFX [[MapSelectedTrackFXToWidgets]]
* AutoMapFocusedFX [[MapFocusedFXToWidgets]]
* AutoMapFXMenu - TBD
* AutoMapSends - TBD



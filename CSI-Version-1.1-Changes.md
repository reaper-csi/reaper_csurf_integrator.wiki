CSI v1.1 was a very large update that introduced a whole lot of great new features, some mandatory changes to zone files, and some performance and under the hood updates. If you're upgrading from a prior CSI 1.0 setup, you will need to make some changes to your .zon files to get things working in CSI 1.1. This section will outline the changes at a high level, with links for additional information.

## Changes in Version 1.1
The changes in CSI 1.1 include:

* Requires Reaper 6.16 or later (change is due to FocusedFX improvements)
* [One zone per .zon file](https://github.com/GeoffAWaddington/reaper_csurf_integrator/wiki/Zones#one-zone-per-file-csi-11-and-up)
* [SendNavigator is now called SelectedTrackSendNavigator](https://github.com/GeoffAWaddington/reaper_csurf_integrator/wiki/Navigators#selectedtracksendnavigator)
* [FXMenuNavigator is now called SelectedTrackFXMenuNavigator](https://github.com/GeoffAWaddington/reaper_csurf_integrator/wiki/Navigators#selectedtrackfxmenunavigator)
* [Added SelectedTrackReceiveNavigator](https://github.com/GeoffAWaddington/reaper_csurf_integrator/wiki/Navigators#selectedtrackreceivenavigator)
* [Added SelectedTrackSendSlotNavigator](https://github.com/GeoffAWaddington/reaper_csurf_integrator/wiki/Navigators#selectedtracksendslotnavigator)
* [Added SelectedTrackReceiveSlotNavigator](https://github.com/GeoffAWaddington/reaper_csurf_integrator/wiki/Navigators#selectedtrackreceiveslotnavigator)
* [Added TrackSendSlotNavigator](https://github.com/GeoffAWaddington/reaper_csurf_integrator/wiki/Navigators#tracksendslotnavigator)
* [Added TrackReceiveSlotNavigator](https://github.com/GeoffAWaddington/reaper_csurf_integrator/wiki/Navigators#trackreceiveslotnavigator)
* [Added TrackFXMenuSlotNavigator](https://github.com/GeoffAWaddington/reaper_csurf_integrator/wiki/Navigators#trackfxmenuslotnavigator)
* [Reintroduced Touch Modifier](https://github.com/GeoffAWaddington/reaper_csurf_integrator/wiki/Modifiers#touch)
* [New CSI Action: NoFeedback](https://github.com/GeoffAWaddington/reaper_csurf_integrator/wiki/NoFeedback)
*  [Added ability to broadcast and receive zone changes and mapping actions to and from different surfaces](https://github.com/GeoffAWaddington/reaper_csurf_integrator/wiki/Broadcast-and-Receive-Actions)
* [FX Zones can now support Sub Zones](https://github.com/GeoffAWaddington/reaper_csurf_integrator/wiki/FX-Sub-Zones)
* [Added SelectedTrackBank action](https://github.com/GeoffAWaddington/reaper_csurf_integrator/wiki/SelectedTrackBank)
* General performance improvements around loading times with large projects and large number of FX files
* Under the hood changes to how widgets are assigned during zone changes to improve reliability
* Improvements to FocusedFX handling after loss of focus


## Mandatory Changes if Upgrading From CSI v1.0
Looking at the list above, there are only a small number of mandatory changes that anyone upgrading from CSI v1.0 will need to make to their files to seamlessly upgrade to CSI 1.1. Just to specifically call those out they are:

* One zone per file

* Any zones that used SendNavigator need the navigator renamed to SelectedTrackSendNavigator
  * The zone name also needs to change from Send to SelectedTrackSend

* Any zones that used FXMenuNavigator need the navigator renamed to SelectedTrackFXMenuNavigator
  * The zone name needs to change from FXMenu to SelectedTrackFXMenu.

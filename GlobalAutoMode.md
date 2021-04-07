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
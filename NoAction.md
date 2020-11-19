The cunningly named NoAction action, does nothing. 
 
I'll just pause for a second while that sinks in. 

Now, contrary to what you might be thinking, this can be really useful. 

Let's say you [[GoZone|Zone-Actions]] from "Home" to "FX". As discussed on the [[Zones]] page, this effectively overlays "FX" over the top of "Home". Any widgets mapped in "FX" will no longer perform the actions defined for them in Zone A, while any others not mentioned in "FX" will keep doing what "Home" set them up to do. 

However, what if you want to stop this behaviour? Maybe in "FX", we don't want a particular widget doing what it was defined to do in "Home", but we don't have anything in particular we want it to do instead. For example, perhaps in "Home" I have the transport controls mapped to widgets, but in"FX" I want to "disable" these mappings?

In that case, map them to NoAction in "FX" and they will defiantly ignore your presses until you [[GoZone|Zone-Actions]] back to "Home".
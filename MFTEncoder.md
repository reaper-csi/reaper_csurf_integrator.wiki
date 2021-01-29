## Midi Fighter Twister
The Midi Fighter Twister is a four by four twisted knob unit where each knob has a push functionality, plus six buttons on the left- and right-hand sides of the unit. It can be setup with the MF Utility provided by DJ Techtools to send out different types of data.

Encoders are knobs that are configured to send out relative control data, not absolute values. They are meant to increase or decrease the value of the parameter they are meant to control. As the Midi Fighter Twister sends out absolute control data by default, the unit must be reconfigured with the MF Utility by DJ Techtools.

The relative control of Midi Fighter Twister knobs configured as encoders come in three varieties, one of which allows for acceleration values to be included. This is the mode we will focus on here. The unit can be configured to use acceleration but CSI can ignore them and treat them as non-acceleration values.

## Configuring the knobs to be encoders - necessary settings
### Encoder MIDI Type    _ENC 3FH/41H_
Relative control data instead of absolute control data is sent

Sensitivity  _Velocity Sensitive_
This sets up acceleration. Instead of just the hex values 3Fh and 41h being used to indicate decrease and increase, a range of values are not used.

## Configuring the knobs to have switch functionality
### Switch Action Type     _Note Hold_
The push action of each knob will now send out a NOTE ON message on pressing down and a NOTE OFF message when letting go. The _Note Toggle_ would alternate between the NOTE ON and NOTE OFF message with each press, which can be useful to toggle between two absolute value for a parameter but the same can be acomplished with just one MST widget and one action in the zone file.


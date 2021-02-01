Welcome to the phyphox-midi-bridge wiki!

Phyphox-midi-bridge makes it possible to use the sensors in your phone (e.g. magnetometer) to send continuous controller (CC1) messages to a computer virtual instrument (VI).  Currently, the app is written to take the magnetometer data and control the modulation wheel.  Other implementations are possible.

REQUIREMENTS:

1. Smartphone with Phyphox app running
2. Computer with Virtual instrument
3. Wifi network that both devices are connected to
4. loopMIDI is also necessary to create a virtual midi port on Windows

ORIGINAL PURPOSE:

The original purpose of this app was to enable control of a sampled piano instrument that I made called The Experience. The Experience was recorded binaurally at different head angles (left/right) to recreate a piano's soundstage as accurately as possible from the player's perspective.  The Experience uses the modulation wheel (CC1) to control the head angle.  Using phyphox-midi-bridge to control The Experience allows the pianist to move his head while playing and experience the virtual soundstage move.  That is, the piano strings and hammers remain in the same place regardless of the player's head angle.
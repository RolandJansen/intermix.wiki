I just read the [DSSI RFC](http://dssi.sourceforge.net/RFC.html) and there are some good ideas that could be used in intermix:

* Realtime-Plugins should be restricted to audio processing. No blocking I/O stuff or other things in realtime-mode
* Mandatory functions (OSC addresses) like activate/deactivate or cleanup (like dispose) (in dssi they are organized in different classes like "instanciate", "control" and "audio")
* More than one control-channel. Plugins can have different configurations for different voices.
* Something like program change (there is no preset mgmt at the moment in intermix)

I also read an interesting paper about a midi-like osc protocol called [SonOSCCopy](https://github.com/fabb/SynOSCopy/wiki).

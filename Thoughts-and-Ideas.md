I just read the [DSSI RFC](http://dssi.sourceforge.net/RFC.html) and there are some good ideas that could be used in intermix:

* Realtime-Plugins should be restricted to non blocking operation. This could be archived by converting each plugin into a webworker (it doesn't prevent plugins from using blocking stuff but there would be no impact on the main thread).
* Mandatory functions (OSC addresses) like activate/deactivate or cleanup (like dispose) (in dssi they are organized in different classes like "instanciate", "control" and "audio")
* More than one control-channel. Plugins can have different configurations for different voices.
* Something like program change (there is no preset mgmt at the moment in intermix)
* "A synth user interface is an executable program, not a part of the plugin or a separate shared object. A host may elect to start or stop the UI for a plugin at any time, starting and terminating the executable at will." - you can't do this 1:1 in a browser but the idea should be clear: synth and UI are two seperate things.

I also read an interesting paper about a midi-like osc protocol called [SynOSCopy](https://github.com/fabb/SynOSCopy/wiki).

***

Currently there is just one type of auto-generated reducer that saves a value to the field which name corresponds to the action type:

    { type: "FREQUENCY", payload: 0.1 } -> { FREQUENCY: 0.1 }

However, that's not enough for complex operation like program change or channel select. There should be different types of reducers, predefined for different plugin types (or other objects).

***

Ideas for preset messages:

    .../plugin/instrument/preset/change,i
    .../plugin/instrument/preset/save,i

These commands should be sent by the preset UI. `save` should not automatically change the preset. So `save` should normally be sent in sequence (1st save, then change).

One case where you won't change preset after saving is when a plugin is instanciated and saves its default presets to the state object. Don't know if this is the right way to handle this as it may consume more memory as needed (by a rompler e.g.).

preset state:
```
state.plugins.instruments.<uid>
{
    currentPreset: number, // [0; (n-1)], 
    presets: [
        "presetName1",
        "presetName2",
        ...
    ]
    ...
}
state.presets.<uid>.<number>
```

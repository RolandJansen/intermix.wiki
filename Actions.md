## Basics

All intermix components communicate through actions. An action is an amalgam of a [Redux action](https://redux.js.org/basics/actions) and an [OSC](http://opensoundcontrol.org/spec-1_0) message:

```
interface IAction {
    address: string,
    payload: number | string | (number|string)[]
}
```

The _address_ of an action is an OSC address string (more on that later) and the _payload_ can be any value of type _number_ or _string_ or an array with a combination of the former types. The OSC type _blob_ is not supported.

## Action Definitions

There are only a few predefined actions in intermix so every plugin has to define its own ones. To archive this, intermix has to know about these types so it expects the plugin to have a property of name "actionDefs" that holds an array of action definitions.

An action definition is a plain object:
```
interface IActionDef {
    address: string,
    valueName: string,
    valueType: ("i"|"f"|"s")[],
    value: number | string | (number|string)[]
    range?: [number, number]
    description: string,    
}
```

### address

This is an OSC address pattern of the form "/a/b/c". In the OSC terminology an address is built out of a method and containers. It begins with the "/" character followed by 0 or more containers and a method. Conainers and methods are also divided by "/". In the example above, _a_ and _b_ are containers and _c_ is the method.

In an intermix action, all information except for the value itself is encoded in the address pattern:

    /intermix/plugins/instruments/<UID>/frequency

here, the first container "intermix" defines the namespace or the receiver system. The next two containers tell intermix, that this message goes to an instrument plugin, followed by the exact identifier of the plugin (placeholders are enclosed by "<>"). The method "frequency" is the name of the reducer function that computes the value of the action (payload). In case of control-values, it is normally a good idea to give the same name to the method and the property that will be altered (frequency, attack, waveform, etc). 

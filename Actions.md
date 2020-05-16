## Basics ##

All intermix components communicate through actions. An action is an amalgam of a [Redux action](https://redux.js.org/basics/actions) and an [OSC](http://opensoundcontrol.org/spec-1_0) message:

```
interface IAction {
    address: string,
    payload: number | string | (number|string)[]
}
```

The _address_ of an action is an OSC address string (more on that later) and the _payload_ can be any value of type _number_ or _string_ or an array with a combination of the former types. The OSC type _blob_ is not supported.

## Action Definitions ##

There are only a few predefined actions in intermix so every plugin has to define their own ones. To archive this, intermix has to know about these types so it expects the plugin to have a property of name "actionDefs" that holds an array of action definitions.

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


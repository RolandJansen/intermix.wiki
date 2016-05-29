These are just notes for me to design audio components. See [#48](../issues/48).

I think that all routing elements should be implemented within intermix. Modules are problematic because the more concrete the implementation, the less flexible it gets. I's probably a good idea to implement a basic input strip, then take the shell as a generic module and write a tutorial on how to build an input strip.

# Routing
Keys elements in digital mixers are patchbays and busses. All mixers have an input/output patchbays and different busses like aux, solo, main, matrix, "bus". Patches/busses should be as generic as possible so that users can build any kind of mixer they want.

## Patchbay
- one2one
- every input can be connected to any output

## Bus
- many2many
- no active routing. All inputs are merged and sent to all outputs

# Modules
Modules (or functional units in the ticket) are containers for audio nodes. A module can be connected to busses/patchbays but not to other modules. It can have multiple input/outputs. Common modules are

- input strip
- auxiliary
- effect
- main

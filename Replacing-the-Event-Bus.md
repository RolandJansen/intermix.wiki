# Draft
This doesn't work until V0.4 or later!

The EventBus is the place where it all comes together. Normally you don't have to bother about it because it 'automagically' connects everything right and just works. However, there could be situations where it makes sense it not use it. You probably want to deeply integrate intermix into your system that already uses an event system. Intermix makes it easy to do that in a few steps.

## Warning
The intermix EventBus is designed to be fast in the first place. In a realtime environment speed matters so make shure that your custom event system meets this demand.

## Replacement
All components are designed to for an event bus in "window.intermix.eventBus". So you just have to override it:

    window.intermix.eventBus = myEventBus;

Mission accomplished! Intermix uses events of the form (<address>, <message>) so it should be compatible with most event dispatchers.

## Example
Let's say we want to use a [Backbone](http://backbonejs.org/) dispatcher (which is nonsense but a good example):

    var dispatcher = _.extend({}, Backbone.Events);
    intermix.eventBus = dispatcher;

### Problems
There are no relays, the dispatcher have to be extended. Also it should be able to generate uids.
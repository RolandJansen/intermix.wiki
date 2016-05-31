# Draft
This doesn't work until V0.4 or later!

The EventBus is the place where it all comes together. Normally you don't have to bother because it 'automagically' connects things and just works. However there could be situations where it makes sense not to use it. You probably want to deeply integrate Intermix into your system that already has an event bus. Intermix makes it easy to do so.

## Warning
The Intermix event bus is designed to be fast in the first place. In a realtime environment speed matters so make shure that your custom event system meets this demand.

## Replacement
To replace the event bus simply override it:

    window.intermix.eventBus = myEventBus;

Mission accomplished! Intermix uses events of the form "\<address>, \<message>" so it should be compatible with most event dispatchers. However there have to be some modifications to your event bus to work seamlessly with Intermix as discussed in the following example.

## Example
Let's say we want to use a [Backbone](http://backbonejs.org/) dispatcher (which is nonsense but makes a good example):

    var dispatcher = _.extend({}, Backbone.Events);
    intermix.eventBus = dispatcher;

### Problems
There are no relays, the dispatcher have to be extended. Also it should be able to generate uids.
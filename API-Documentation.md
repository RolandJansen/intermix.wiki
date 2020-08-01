Type can be one of the following:

Basic Types:

| Type Tag | Type    | Javascript Type |
| ---      | ---     | ---             |
| i        | Integer | number          |
| f        | Float   | number          |
| s        | String  | string          |
| b        | Blob    | ArrayBuffer     |

Additional Types

| Type Tag | Type      | Javascript Type |
| ---      | ---       | ---             |
| t        | timetag   | number          |
| T        | True      | 1 (number)      |
| F        | False     | 0 (number)      |
| N        | Nil       | -               |
| P        | Procedure | function        |

## System

**Prefix:** /intermix/system

Messages that get processed by the intermix core. They're normally just used intermally so app/plugin developers don't have to deal with them.

| OSC Address   | Value Name   | Type | Range | Since | Comment |
| ---           | ---          | ---  | ---   | ---   | ---     |
| /addPlugin    | addPlugin    | s    | none  | 0.5.0 | Adds a plugin-reference to the store. Payload is the item ID. |
| /removePlugin | removePlugin | s    | none  | 0.5.0 | Removes a plugin-reference from the store. Payload is the item ID. |
| /addPart      | addPart      | s    | none  | 0.5.0 | Adds a part-reference to the store. Payload is the item ID. |
| /removePart   | removePart   | s    | none  | 0.5.0 | Removes a part-reference to the store. Payload is the item ID. |

## Common Messages for Instruments

**Plugin Type:** Instrument

**Prefix:** /intermix/plugin/{UID}

Common tasks. Every instrument plugin will have these messages attached when added to the registry.

| OSC Address  | Value Name | Type  | Range | Since | Comment |
| ---          | ---        | ---   | ---   | ---   | ---     |
| /note        | note       | siiff | none  | 0.5.0 | name, note-value, velocity, duration, starttime |
| /volume      | volume     | sff   | none  | 0.5.0 | name, loudness-value, starttime |
| /savePreset  | savePreset | s     | none  | 0.6.0 | saves all properties defined in 'actionDefs' to a preset |
| /loadPreset  | loadPreset | s     | none  | 0.6.0 | loads a preset and changes plugin settings accordingly |
| /presetSlotNumber | presetSlotNumber | i | none | 0.6.0 | sets the preset slot that presets can be loaded from or saved to |
| /presetSlotName | presetSlotName | s | none | 0.6.0 | sets the name of a preset to the current slot |

## Sequencer

**Plugin Type:** Controller

**Prefix:** /intermix/plugin/{UID}

| OSC Address     | Value Name       | Type | Range   | Since | Comment |
| ---             | ---              | ---  | ---     | ---   | ---     |
| /start          | running          | T    | none    | 0.5.0 | starts sequencing |
| /stop           | running          | F    | none    | 0.5.0 | stops sequencing |
| /position       | position         | i    | none    | 0.6.0 | jump to a specific step in the score |
| /reset          | running, pointer | N    | none    | 0.5.0 | stops sequencing and sets the score pointer to 0 |
| /bpm            | bpm              | f    | [0;240] | 0.5.0 | sets tempo in BeatsPerMinute |
| /loopStart      | loopStart        | i    | none    | 0.5.0 | sets the loop startpoint in steps |
| /loopEnd        | loopEnd          | i    | none    | 0.5.0 | sets the loop endpoint in steps |
| /loopActivate   | loopActive       | T    | none    | 0.5.0 | sets the loop active |
| /loopInactivate | loopActive       | F    | none    | 0.5.0 | sets the loop inactive |
| /activeStep     | activeStep  | i    | none    | 0.5.0 | Chooses the step where the next operation will take place |
| /addPart        | addedPart        | s    | none    | 0.5.0 | Adds a part reference to the active step |
| /removePart     | removedPart      | s    | none    | 0.5.0 | Removes a part reference from the active step |

## SeqPart

SeqParts are not plugins but behave similarly.

**Prefix:** /intermix/seqpart/{UID}

| OSC Address   | Value Name  | Type       | Range   | Since | Comment |
| ---           | ---         | ---        | ---     | ---   | ---     |
| /activateStep | activeStep  | i          | none    | 0.5.0 | Chooses the step where the next operation will take place |
| /addNote      | note        | Note       | none    | 0.5.0 | Adds a note to the pattern |
| /addCtrl      | addedCtrl   | Controller | none    | 0.5.0 | Adds a controller to the pattern |
| /removeNote   | removedNote | Note       | none    | 0.5.0 | Removes a note from the pattern |
| /removeCtrl   | removedCtrl | Controller | none    | 0.5.0 | Removes a controller from the pattern |

You can bundle _/activateStep_ with any of the other actions.

## Synth

**Plugin Type:** Instrument

**Prefix:** /intermix/plugin/{UID}

| OSC Address | Value Name | Type | Range | Since | Comment |
| ---         | ---        | ---  | ---   | ---   | ---     |
| /envAttack  | envAttack  | f    | [0;1] | 0.5.0 | Filter Envelope Attack |
| /envDecay   | envDecay   | f    | [0;1] | 0.5.0 | Filter Envelope Decay |

## Sampler

**Plugin Type:** Instrument

**Prefix:** /intermix/plugin/{UID}

| OSC Address | Value Name | Type | Range | Since | Comment |
| ---         | ---        | ---  | ---   | ---   | ---     |
| /stop       | 

# V0.3.0 doc

## Classes

<dl>
<dt><a href="#EventBus">EventBus</a></dt>
<dd></dd>
<dt><a href="#Part">Part</a></dt>
<dd></dd>
<dt><a href="#Sequencer">Sequencer</a></dt>
<dd></dd>
<dt><a href="#Sound">Sound</a></dt>
<dd></dd>
<dt><a href="#SoundWave">SoundWave</a></dt>
<dd></dd>
</dl>

## Functions

<dl>
<dt><a href="#Helper">Helper()</a> ⇒ <code>Object</code></dt>
<dd><p>This class provides some functions that makes
working with Intermix even more easier.</p>
</dd>
</dl>

<a name="EventBus"></a>

## EventBus
**Kind**: global class  

* [EventBus](#EventBus)
    * [new EventBus()](#new_EventBus_new)
    * [.addRelayEndpoint(relay, data, context)](#EventBus+addRelayEndpoint) ⇒ <code>String</code>
    * [.removeRelayEndpoint(relay, uid)](#EventBus+removeRelayEndpoint) ⇒ <code>Void</code>
    * [.getEndpointSpec(uid)](#EventBus+getEndpointSpec) ⇒ <code>Object</code>
    * [.getAllRelayEndpointSpecs(relay)](#EventBus+getAllRelayEndpointSpecs) ⇒ <code>Object</code>
    * [.sendToRelay(relay, msg)](#EventBus+sendToRelay) ⇒ <code>Void</code>
    * [.sendToRelayEndpoint(uid, msg)](#EventBus+sendToRelayEndpoint) ⇒ <code>Void</code>
    * [.getRelayNames()](#EventBus+getRelayNames) ⇒ <code>Array</code>
    * [.getAllMessageTypes()](#EventBus+getAllMessageTypes) ⇒ <code>Array</code>
    * [.subscribe(msg, fn, context)](#EventBus+subscribe) ⇒ <code>Void</code>
    * [.unsubscribe(msg, context)](#EventBus+unsubscribe) ⇒ <code>Void</code>
    * [.sendMessage(msg, data)](#EventBus+sendMessage) ⇒ <code>Void</code>
    * [.getUID()](#EventBus+getUID) ⇒ <code>String</code>

<a name="new_EventBus_new"></a>

### new EventBus()
This is an event bus that can be used to connect
intermix (and other) components.
It has the usual message events that you can
subscribe/unsubscribe to like in Backbone, jquery etc.
The more interesting part is a relay
system that can be used to share control data between
relay attendees.
An attendee has to add itself to a relay to become
a relay endpoint. Now, all other bus attendees can
read out its controllers and send/receive data to/from it.
The event bus has two buildin relays 'instrument' and 'fx',
others can be added.
Sounds complex? Here are some examples:

**Example**  
```js
<caption>Registering to a relay<caption>
var myNewInstrument = function(eventBus) {

  this.ctrlSpec = {
    'title': String,
    'volume': [0, 127],
    'pan': [-63, 64],
  };

  this.uid = eventBus.addRelayEndpoint('instrument', ctrlSpec, this);
  ...
```
**Example** *(Sending data to the relay is easy)*  
```js
  ...
  eventBus.fireEvent({'volume': 23}, uid);
  ...
```
**Example** *(To receive events you have to implement &#x27;handleRelayData&#x27;)*  
```js
  ...
  this.handleRelayData = function(data) {
    // do something with the data
  };
};
```
<a name="EventBus+addRelayEndpoint"></a>

### eventBus.addRelayEndpoint(relay, data, context) ⇒ <code>String</code>
Adds an endpoint (sequencer, instrument, etc) to a
relay and returns a unique id that serves as a
key to identify this endpoint from now on.

**Kind**: instance method of <code>[EventBus](#EventBus)</code>  
**Returns**: <code>String</code> - A binary-like string ([0-f]*) that serves as a uid  

| Param | Type | Description |
| --- | --- | --- |
| relay | <code>String</code> | The relay to register to |
| data | <code>Object</code> | Custom controller definition, can be an empty object if the endpoint doesn't use custom controllers. |
| context | <code>Object</code> | The endpoint object itself (this) |

<a name="EventBus+removeRelayEndpoint"></a>

### eventBus.removeRelayEndpoint(relay, uid) ⇒ <code>Void</code>
Deletes an endpoint (sequencer, instrument, etc) from a relay.

**Kind**: instance method of <code>[EventBus](#EventBus)</code>  

| Param | Type | Description |
| --- | --- | --- |
| relay | <code>String</code> | The relay to be removed from |
| uid | <code>String</code> | Unique identifier of the endpoint |

<a name="EventBus+getEndpointSpec"></a>

### eventBus.getEndpointSpec(uid) ⇒ <code>Object</code>
Get an object of controller definitions of a specific relay endpoint.

**Kind**: instance method of <code>[EventBus](#EventBus)</code>  
**Returns**: <code>Object</code> - Controller definitions  

| Param | Type | Description |
| --- | --- | --- |
| uid | <code>String</code> | Unique idenifier of the endpoint |

<a name="EventBus+getAllRelayEndpointSpecs"></a>

### eventBus.getAllRelayEndpointSpecs(relay) ⇒ <code>Object</code>
Get all endpoint specifications for a specific relay.

**Kind**: instance method of <code>[EventBus](#EventBus)</code>  
**Returns**: <code>Object</code> - Dictionary of endpoint ids and controller definitions  

| Param | Type | Description |
| --- | --- | --- |
| relay | <code>String</code> | The relay of interest |

<a name="EventBus+sendToRelay"></a>

### eventBus.sendToRelay(relay, msg) ⇒ <code>Void</code>
Sends a message to all endpoints of a relay (e.g. all instruments)

**Kind**: instance method of <code>[EventBus](#EventBus)</code>  

| Param | Type | Description |
| --- | --- | --- |
| relay | <code>String</code> | Relay to send the message to |
| msg | <code>Object</code> | The message |

<a name="EventBus+sendToRelayEndpoint"></a>

### eventBus.sendToRelayEndpoint(uid, msg) ⇒ <code>Void</code>
Sends a message to a specific endpoint of a relay.

**Kind**: instance method of <code>[EventBus](#EventBus)</code>  

| Param | Type | Description |
| --- | --- | --- |
| uid | <code>String</code> | Unique id of the relay endpoint |
| msg | <code>Object</code> | The message |

<a name="EventBus+getRelayNames"></a>

### eventBus.getRelayNames() ⇒ <code>Array</code>
Get a list with the names of all relays

**Kind**: instance method of <code>[EventBus](#EventBus)</code>  
**Returns**: <code>Array</code> - List with relay names  
<a name="EventBus+getAllMessageTypes"></a>

### eventBus.getAllMessageTypes() ⇒ <code>Array</code>
Get a list with the names of all currently available message types

**Kind**: instance method of <code>[EventBus](#EventBus)</code>  
**Returns**: <code>Array</code> - List with message types  
<a name="EventBus+subscribe"></a>

### eventBus.subscribe(msg, fn, context) ⇒ <code>Void</code>
Subscribe to a message type

**Kind**: instance method of <code>[EventBus](#EventBus)</code>  

| Param | Type | Description |
| --- | --- | --- |
| msg | <code>String</code> | The message type to subscribe to |
| fn | <code>function</code> | Callback function |
| context | <code>Object</code> | The subscriber context (this) |

<a name="EventBus+unsubscribe"></a>

### eventBus.unsubscribe(msg, context) ⇒ <code>Void</code>
Unsubscribe to a message type

**Kind**: instance method of <code>[EventBus](#EventBus)</code>  

| Param | Type | Description |
| --- | --- | --- |
| msg | <code>String</code> | The message type to unsubscribe to |
| context | <code>Object</code> | The (un)subscriber context (this) |

<a name="EventBus+sendMessage"></a>

### eventBus.sendMessage(msg, data) ⇒ <code>Void</code>
Send a message to the bus

**Kind**: instance method of <code>[EventBus](#EventBus)</code>  

| Param | Type | Description |
| --- | --- | --- |
| msg | <code>String</code> | The message type |
| data | <code>Object</code> &#124; <code>Array</code> &#124; <code>String</code> &#124; <code>Number</code> &#124; <code>Boolean</code> &#124; <code>ArrayBuffer</code> | A message of any format |

<a name="EventBus+getUID"></a>

### eventBus.getUID() ⇒ <code>String</code>
Creates 16 bytes random data represented as a string

**Kind**: instance method of <code>[EventBus](#EventBus)</code>  
**Returns**: <code>String</code> - Random, binary-like UID  
<a name="Part"></a>

## Part
**Kind**: global class  

* [Part](#Part)
    * [new Part(length)](#new_Part_new)
    * [.addEvent(seqEvent, position)](#Part+addEvent) ⇒ <code>Object</code>
    * [.removeEvent(seqEvent, position)](#Part+removeEvent) ⇒ <code>Object</code>
    * [.removeEvents(position)](#Part+removeEvents) ⇒ <code>Object</code>
    * [.getLength()](#Part+getLength) ⇒ <code>Int</code>
    * [.getNotePositions()](#Part+getNotePositions) ⇒ <code>Array</code>
    * [.extendOnTop(extLength)](#Part+extendOnTop) ⇒ <code>Void</code>
    * [.extendOnEnd(extLength)](#Part+extendOnEnd) ⇒ <code>Void</code>

<a name="new_Part_new"></a>

### new Part(length)
Represents a part of a sequence. It can be
used in many ways:
<ul>
<li>A part of a track like in piano-roll sequencers</li>
<li>A pattern like in step sequencers, drum computers and trackers</li>
<li>A loop like in live sequencers</li>
</ul>
Technically it can store any type of event your system is capable of.
This means it is not limited to audio, midi, osc or dmx but can hold
any type of javascript object. A possible usecase would be to trigger
screen events with the draw function of the sequencer object.


| Param | Type | Description |
| --- | --- | --- |
| length | <code>float</code> | Length of the part in 64th notes (default: 64) |

**Example**  
```js
var sound = new intermix.Sound(soundWaveObject);
var seq = new intermix.Sequencer();
var part = new intermix.Part();
var note = intermix.events.createAudioNote('a3', 1, 0, sound);
part.addEvent(note, 0);
part.addEvent(note, 4);
seq.addPart(part, 0);
```
<a name="Part+addEvent"></a>

### part.addEvent(seqEvent, position) ⇒ <code>Object</code>
Adds an event to the pattern at a given position

**Kind**: instance method of <code>[Part](#Part)</code>  
**Returns**: <code>Object</code> - The part object to make the function chainable.  

| Param | Type | Description |
| --- | --- | --- |
| seqEvent | <code>Object</code> | The event (note, controller, whatever) |
| position | <code>Int</code> | Position in the pattern |

<a name="Part+removeEvent"></a>

### part.removeEvent(seqEvent, position) ⇒ <code>Object</code>
Removes one event at a given position

**Kind**: instance method of <code>[Part](#Part)</code>  
**Returns**: <code>Object</code> - The part object to make the function chainable  

| Param | Type | Description |
| --- | --- | --- |
| seqEvent | <code>Object</code> | The event (note, controller, whatever) |
| position | <code>Int</code> | Position in the pattern |

<a name="Part+removeEvents"></a>

### part.removeEvents(position) ⇒ <code>Object</code>
Removes all events at a given position

**Kind**: instance method of <code>[Part](#Part)</code>  
**Returns**: <code>Object</code> - The part object to make the function chainable  

| Param | Type | Description |
| --- | --- | --- |
| position | <code>Int</code> | Position in the pattern |

<a name="Part+getLength"></a>

### part.getLength() ⇒ <code>Int</code>
Get the length of the pattern in 64th notes

**Kind**: instance method of <code>[Part](#Part)</code>  
**Returns**: <code>Int</code> - Length of the pattern  
<a name="Part+getNotePositions"></a>

### part.getNotePositions() ⇒ <code>Array</code>
Get all positions that contain at least one event.
Can be handy to draw events on the screen.

**Kind**: instance method of <code>[Part](#Part)</code>  
**Returns**: <code>Array</code> - List with all non-empty pattern entries  
**Example** *(from {@tutorial Stepsequencer})*  
```js
bdSteps = bdPart.getNotePositions();
bdSteps.forEach(function(pos) {
  document.getElementById('bd' + pos).style.backgroundColor = 'red';
});
```
<a name="Part+extendOnTop"></a>

### part.extendOnTop(extLength) ⇒ <code>Void</code>
Extends a part at the top/start.

**Kind**: instance method of <code>[Part](#Part)</code>  

| Param | Type | Description |
| --- | --- | --- |
| extLength | <code>float</code> | Length in 64th notes |

<a name="Part+extendOnEnd"></a>

### part.extendOnEnd(extLength) ⇒ <code>Void</code>
Extends a part at the end

**Kind**: instance method of <code>[Part](#Part)</code>  

| Param | Type | Description |
| --- | --- | --- |
| extLength | <code>float</code> | Length in 64th notes |

<a name="Sequencer"></a>

## Sequencer
**Kind**: global class  

* [Sequencer](#Sequencer)
    * [new Sequencer()](#new_Sequencer_new)
    * [.setQueuePointer(position)](#Sequencer+setQueuePointer) ⇒ <code>Void</code>
    * [.resetQueuePointer()](#Sequencer+resetQueuePointer) ⇒ <code>Void</code>
    * [.start()](#Sequencer+start) ⇒ <code>Void</code>
    * [.stop()](#Sequencer+stop) ⇒ <code>Void</code>
    * [.pause()](#Sequencer+pause) ⇒ <code>Boolean</code>
    * [.resume()](#Sequencer+resume) ⇒ <code>Boolean</code>
    * [.updateFrame(lastPlayedStep)](#Sequencer+updateFrame) ⇒ <code>Void</code>
    * [.addPart(part, position)](#Sequencer+addPart) ⇒ <code>Void</code>
    * [.removePart(part, position)](#Sequencer+removePart) ⇒ <code>Void</code>
    * [.setBpm(bpm)](#Sequencer+setBpm) ⇒ <code>Void</code>

<a name="new_Sequencer_new"></a>

### new Sequencer()
The main class of the sequencer. It does the queuing of
parts and events and runs the schedulers that fire events
and draws to the screen.

**Example**  
```js
var part = new intermix.Part();
var seq = new intermix.Sequencer();
part.addEvent(someNote, 0);
seq.addPart(part, 0);
seq.start();
```
<a name="Sequencer+setQueuePointer"></a>

### sequencer.setQueuePointer(position) ⇒ <code>Void</code>
Jump to a specific point in the queue.

**Kind**: instance method of <code>[Sequencer](#Sequencer)</code>  

| Param | Type | Description |
| --- | --- | --- |
| position | <code>Int</code> | New position in the master queue |

<a name="Sequencer+resetQueuePointer"></a>

### sequencer.resetQueuePointer() ⇒ <code>Void</code>
Resets the queue pointer (set to position 0).

**Kind**: instance method of <code>[Sequencer](#Sequencer)</code>  
<a name="Sequencer+start"></a>

### sequencer.start() ⇒ <code>Void</code>
Starts the sequencer

**Kind**: instance method of <code>[Sequencer](#Sequencer)</code>  
<a name="Sequencer+stop"></a>

### sequencer.stop() ⇒ <code>Void</code>
Stops the sequencer (halts at the current position)

**Kind**: instance method of <code>[Sequencer](#Sequencer)</code>  
<a name="Sequencer+pause"></a>

### sequencer.pause() ⇒ <code>Boolean</code>
Stops the sequencer and suspends the AudioContext to
globally halt all audio streams. It just halts if
if sequencer and AudioContext both are in running state.

**Kind**: instance method of <code>[Sequencer](#Sequencer)</code>  
**Returns**: <code>Boolean</code> - true if halted, false if not  
<a name="Sequencer+resume"></a>

### sequencer.resume() ⇒ <code>Boolean</code>
Resumes the AudioContext and starts the sequencer at its
current position. It just starts if sequencer and AudioContext
both are stopped.

**Kind**: instance method of <code>[Sequencer](#Sequencer)</code>  
**Returns**: <code>Boolean</code> - true if resumed, false if not  
<a name="Sequencer+updateFrame"></a>

### sequencer.updateFrame(lastPlayedStep) ⇒ <code>Void</code>
Runs between screen refresh. Has to be overridden by the
app to render to the screen.

**Kind**: instance method of <code>[Sequencer](#Sequencer)</code>  

| Param | Type | Description |
| --- | --- | --- |
| lastPlayedStep | <code>Int</code> | The 64th step that was played recently |

<a name="Sequencer+addPart"></a>

### sequencer.addPart(part, position) ⇒ <code>Void</code>
Adds a part to the master queue.

**Kind**: instance method of <code>[Sequencer](#Sequencer)</code>  

| Param | Type | Description |
| --- | --- | --- |
| part | <code>Object</code> | An instance of Part |
| position | <code>Int</code> | Position in the master queue |

<a name="Sequencer+removePart"></a>

### sequencer.removePart(part, position) ⇒ <code>Void</code>
Removes a part object from the master queue

**Kind**: instance method of <code>[Sequencer](#Sequencer)</code>  

| Param | Type | Description |
| --- | --- | --- |
| part | <code>Object</code> | Part instance to be removed |
| position | <code>Int</code> | Position in the master queue |

<a name="Sequencer+setBpm"></a>

### sequencer.setBpm(bpm) ⇒ <code>Void</code>
Set beats per minute

**Kind**: instance method of <code>[Sequencer](#Sequencer)</code>  

| Param | Type | Description |
| --- | --- | --- |
| bpm | <code>Int</code> | beats per minute |

<a name="Sound"></a>

## Sound
**Kind**: global class  

* [Sound](#Sound)
    * [new Sound(soundWave)](#new_Sound_new)
    * [.start(playLooped, delay, duration)](#Sound+start) ⇒ <code>Void</code>
    * [.stop()](#Sound+stop) ⇒ <code>Void</code>
    * [.pause()](#Sound+pause) ⇒ <code>Void</code>
    * [.resume()](#Sound+resume) ⇒ <code>Void</code>
    * [.processSeqEvent(seqEvent)](#Sound+processSeqEvent) ⇒ <code>Void</code>
    * [.setLoopStart(value)](#Sound+setLoopStart) ⇒ <code>Void</code>
    * [.setLoopEnd(value)](#Sound+setLoopEnd) ⇒ <code>Void</code>
    * [.releaseLoop()](#Sound+releaseLoop) ⇒ <code>Void</code>
    * [.resetLoop()](#Sound+resetLoop) ⇒ <code>Void</code>
    * [.setGlobalPlaybackRate(value)](#Sound+setGlobalPlaybackRate) ⇒ <code>Void</code>
    * [.getPlaybackRate()](#Sound+getPlaybackRate) ⇒ <code>float</code>
    * [.getSemiTonePlaybackRate(note)](#Sound+getSemiTonePlaybackRate) ⇒ <code>Float</code>
    * [.getTone()](#Sound+getTone) ⇒ <code>float</code>
    * [.setDetune(value)](#Sound+setDetune) ⇒ <code>Void</code>
    * [.getDetune()](#Sound+getDetune) ⇒ <code>Integer</code>

<a name="new_Sound_new"></a>

### new Sound(soundWave)
<p>
Play a sound that can be looped. Pause/Start works sample-accurate
at any rate. Hit the start button multiple times to have multiple
sounds played. All parameters are adjustable in realtime.
</p>


| Param | Type | Description |
| --- | --- | --- |
| soundWave | <code>Object</code> | SoundWave object including the buffer with audio data to be played |

**Example**  
```js
var soundWave = new intermix.SoundWave('audiofile.wav');
var sound = new intermix.Sound(soundWave);
sound.start();
```
<a name="Sound+start"></a>

### sound.start(playLooped, delay, duration) ⇒ <code>Void</code>
Starts a sound (AudioBufferSourceNode) and stores a references
in a queue. This enables you to play multiple sounds at once
and even stop them all at a given time.

**Kind**: instance method of <code>[Sound](#Sound)</code>  

| Param | Type | Description |
| --- | --- | --- |
| playLooped | <code>Boolean</code> | Whether the sound should be looped or not |
| delay | <code>float</code> | Time in seconds the sound pauses before the stream starts |
| duration | <code>float</code> | Time preriod after the stream should end |

<a name="Sound+stop"></a>

### sound.stop() ⇒ <code>Void</code>
Stops all audio stream, even the ones that are just scheduled.
It also cleans the queue so that the sound object is ready for another round.

**Kind**: instance method of <code>[Sound](#Sound)</code>  
<a name="Sound+pause"></a>

### sound.pause() ⇒ <code>Void</code>
Stops all audio streams of this sound temporarily.
This currently just works in Chrome 49+ only.
If you want a global, accurate pause function
use suspend/resume from the core module.

**Kind**: instance method of <code>[Sound](#Sound)</code>  
<a name="Sound+resume"></a>

### sound.resume() ⇒ <code>Void</code>
Resumes all streams if they were paused.

**Kind**: instance method of <code>[Sound](#Sound)</code>  
<a name="Sound+processSeqEvent"></a>

### sound.processSeqEvent(seqEvent) ⇒ <code>Void</code>
Processes an event fired by the sequencer.
This is no longer in use and will be removed at some point.

**Kind**: instance method of <code>[Sound](#Sound)</code>  

| Param | Type | Description |
| --- | --- | --- |
| seqEvent | <code>Object</code> | A sequencer event |

<a name="Sound+setLoopStart"></a>

### sound.setLoopStart(value) ⇒ <code>Void</code>
Sets the startpoint of the loop

**Kind**: instance method of <code>[Sound](#Sound)</code>  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>float</code> | loop start in seconds |

<a name="Sound+setLoopEnd"></a>

### sound.setLoopEnd(value) ⇒ <code>Void</code>
Sets the endpoint of the loop

**Kind**: instance method of <code>[Sound](#Sound)</code>  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>float</code> | loop end in seconds |

<a name="Sound+releaseLoop"></a>

### sound.releaseLoop() ⇒ <code>Void</code>
Releases the loop of all running nodes,
Nodes will run until end and stop.

**Kind**: instance method of <code>[Sound](#Sound)</code>  
<a name="Sound+resetLoop"></a>

### sound.resetLoop() ⇒ <code>Void</code>
Resets the start and endpoint to start end endpoint of the AudioBuffer

**Kind**: instance method of <code>[Sound](#Sound)</code>  
<a name="Sound+setGlobalPlaybackRate"></a>

### sound.setGlobalPlaybackRate(value) ⇒ <code>Void</code>
Set the playback rate for all nodes in percentage
(1 = 100%, 2 = 200%)

**Kind**: instance method of <code>[Sound](#Sound)</code>  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>float</code> | Rate in percentage |

<a name="Sound+getPlaybackRate"></a>

### sound.getPlaybackRate() ⇒ <code>float</code>
Get the current playback rate

**Kind**: instance method of <code>[Sound](#Sound)</code>  
**Returns**: <code>float</code> - The playback rate in percentage (1.25 = 125%)  
<a name="Sound+getSemiTonePlaybackRate"></a>

### sound.getSemiTonePlaybackRate(note) ⇒ <code>Float</code>
Sets the note frequency/playback rate for a note

**Kind**: instance method of <code>[Sound](#Sound)</code>  
**Returns**: <code>Float</code> - PlaybackRate for the given note  

| Param | Type | Description |
| --- | --- | --- |
| note | <code>Integer</code> | value between 0 and 127 |

<a name="Sound+getTone"></a>

### sound.getTone() ⇒ <code>float</code>
Get the last played semitone. This doesn't has to be an
integer between -/+12 as the sound can be detuned with
more precision.

**Kind**: instance method of <code>[Sound](#Sound)</code>  
**Returns**: <code>float</code> - Semitone between -/+12  
<a name="Sound+setDetune"></a>

### sound.setDetune(value) ⇒ <code>Void</code>
Detune the sound oscillation in cents (+/- 1200)

**Kind**: instance method of <code>[Sound](#Sound)</code>  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Integer</code> | detune in cents |

<a name="Sound+getDetune"></a>

### sound.getDetune() ⇒ <code>Integer</code>
get the current detune in cents (+/- 1200)

**Kind**: instance method of <code>[Sound](#Sound)</code>  
**Returns**: <code>Integer</code> - Detune in cents  
<a name="SoundWave"></a>

## SoundWave
**Kind**: global class  

* [SoundWave](#SoundWave)
    * [new SoundWave(audioSrc)](#new_SoundWave_new)
    * [.loadMultipleFiles(filenames)](#SoundWave+loadMultipleFiles) ⇒ <code>Promise</code>
    * [.decodeAudioSources(buffers)](#SoundWave+decodeAudioSources) ⇒ <code>Promise</code>
    * [.storeMetaData(audioBuffers, names)](#SoundWave+storeMetaData) ⇒ <code>Promise</code>
    * [.getMetaData(buffer, name, start)](#SoundWave+getMetaData) ⇒ <code>Object</code>
    * [.getBufferFragment(start, end)](#SoundWave+getBufferFragment) ⇒ <code>AudioBuffer</code>
    * [.useWave(waveSource)](#SoundWave+useWave) ⇒ <code>Void</code>

<a name="new_SoundWave_new"></a>

### new SoundWave(audioSrc)
<p>
Creates a wrapper in which an audio buffer lives.
A SoundWave object just holds audio data and does nothing else.
If you want to play the sound, you have to additionally create a
<a href="Sound.html">Sound</a> object.
It can handle one or more ArrayBuffers or filenames
(*.wav, *.mp3) as data sources.
</p><p>
Multiple sources will be concatenated into one audio buffer.
This is not the same as creating multiple SoundWave objects.
It's like a wavetable: All start/end positions will be saved so
you can trigger the original samples without using multiple buffers.
Possible usages are multisampled sounds, loops or wavesequences (kind of).
</p>


| Param | Type | Description |
| --- | --- | --- |
| audioSrc | <code>Object</code> &#124; <code>Array.&lt;Object&gt;</code> &#124; <code>string</code> | One or more ArrayBuffers or filenames |

**Example** *(Play a sound from an audio file:)*  
```js
var soundWave = new intermix.SoundWave('file.wav');
var sound = new intermix.Sound(soundWave);
sound.play;
```
**Example**  
```js
<caption>Concatenate multiple source files into one buffer<br>
in the given order and play them:</caption>
var soundWave = new intermix.SoundWave(['file1.wav,file2.wav,file3.wav']);
var sound = new intermix.Sound(soundWave);
sound.play;
```
**Example**  
```js
<caption>
Using ArrayBuffers instead of filenames will come in handy if you want<br>
to have full control over XHR or use a preloader (here: preload.js):
</caption>
var queue = new createjs.LoadQueue();
queue.on('complete', handleComplete);
queue.loadManifest([
    {id: 'src1', src:'file1.wav', type:createjs.AbstractLoader.BINARY},
    {id: 'src2', src:'file2.wav', type:createjs.AbstractLoader.BINARY}
]);

function handleComplete() {
    var binData1 = queue.getResult('src1');
    var binData2 = queue.getResult('src2');
    var wave1 = new intermix.SoundWave(binData1);
    var wave2 = new intermix.SoundWave(binData2);
    var concatWave = new intermix.SoundWave([binData1, binData2]);
};
```
<a name="SoundWave+loadMultipleFiles"></a>

### soundWave.loadMultipleFiles(filenames) ⇒ <code>Promise</code>
Takes an array of filenames and returns a promise that resolves
to an AudioBuffer including the PCM data of all files on success.
Returns an error on failure.

**Kind**: instance method of <code>[SoundWave](#SoundWave)</code>  
**Returns**: <code>Promise</code> - Resolves to AudioBuffer or throws error.  

| Param | Type | Description |
| --- | --- | --- |
| filenames | <code>Array</code> | Array with filenames to be loaded |

<a name="SoundWave+decodeAudioSources"></a>

### soundWave.decodeAudioSources(buffers) ⇒ <code>Promise</code>
Takes one or more ArrayBuffers and returns an equal number of AudioBuffers.

**Kind**: instance method of <code>[SoundWave](#SoundWave)</code>  
**Returns**: <code>Promise</code> - Resolves to an array of AudioBuffers or error  

| Param | Type | Description |
| --- | --- | --- |
| buffers | <code>Array</code> | Array with ArrayBuffers |

<a name="SoundWave+storeMetaData"></a>

### soundWave.storeMetaData(audioBuffers, names) ⇒ <code>Promise</code>
Stores metaData objects in the metaData array.

**Kind**: instance method of <code>[SoundWave](#SoundWave)</code>  
**Returns**: <code>Promise</code> - Resolves to a metaData array or error.  

| Param | Type | Description |
| --- | --- | --- |
| audioBuffers | <code>Array</code> | Array of AudioBuffers |
| names | <code>Array</code> | Array of names |

<a name="SoundWave+getMetaData"></a>

### soundWave.getMetaData(buffer, name, start) ⇒ <code>Object</code>
Creates a dictionary with start/stop points and length in sample-frames
of a buffer fragment..

**Kind**: instance method of <code>[SoundWave](#SoundWave)</code>  
**Returns**: <code>Object</code> - Dictionary with meta data or error msg  

| Param | Type | Description |
| --- | --- | --- |
| buffer | <code>AudioBuffer</code> | Buffer with the appendable pcm fragment |
| name | <code>String</code> | Name of the fragment |
| start | <code>Int</code> | Startpoint of the fragment |

<a name="SoundWave+getBufferFragment"></a>

### soundWave.getBufferFragment(start, end) ⇒ <code>AudioBuffer</code>
Get an AudioBuffer with a fragment of the AudioBuffer
of this object.

**Kind**: instance method of <code>[SoundWave](#SoundWave)</code>  
**Returns**: <code>AudioBuffer</code> - AudioBuffer including the fragment  

| Param | Type | Description |
| --- | --- | --- |
| start | <code>Int</code> | Startpoint of the fragment in samples |
| end | <code>Int</code> | Endpoint of the fragment in samples |

<a name="SoundWave+useWave"></a>

### soundWave.useWave(waveSource) ⇒ <code>Void</code>
Specifies which internal buffer to expose to the public.

**Kind**: instance method of <code>[SoundWave](#SoundWave)</code>  

| Param | Type | Description |
| --- | --- | --- |
| waveSource | <code>Integer</code> | Number of the buffer (0=buffer, 1-n=fragment) |

<a name="Helper"></a>

## Helper() ⇒ <code>Object</code>
This class provides some functions that makes
working with Intermix even more easier.

**Kind**: global function  
**Returns**: <code>Object</code> - An instance(!) of the Helper class  
**Example**  
```js
<caption>Create a note event. Uid is the unique id of the
event receiver.</caption>
var noteEvent = intermix.helper.createNoteEvent(<uid>, 'c3', 0.5);
```
**Example** *(Get the frequency of a note)*  
```js
var frequencyOfGis4 = intermix.helper.getNoteFrequency('g#4');
```

* [Helper()](#Helper) ⇒ <code>Object</code>
    * [.createNoteEvent(uid, note, velocity)](#Helper+createNoteEvent) ⇒ <code>Object</code>
    * [.createVolumeEvent(uid, volume)](#Helper+createVolumeEvent) ⇒ <code>Object</code>
    * [.validateEvent(evt)](#Helper+validateEvent) ⇒ <code>Boolean</code>
    * [.getNoteFrequency(note)](#Helper+getNoteFrequency) ⇒ <code>Float</code>
    * [.getNoteNumber(tone)](#Helper+getNoteNumber) ⇒ <code>Int</code>
    * [.isPlainObject(obj)](#Helper+isPlainObject) ⇒ <code>Boolean</code>

<a name="Helper+createNoteEvent"></a>

### helper.createNoteEvent(uid, note, velocity) ⇒ <code>Object</code>
Creates an event of type "note".

**Kind**: instance method of <code>[Helper](#Helper)</code>  
**Returns**: <code>Object</code> - A note event  

| Param | Type | Description |
| --- | --- | --- |
| uid | <code>String</code> | Unique ID of the event receiver |
| note | <code>String</code> &#124; <code>Int</code> | Note (like "c3", "a#5") or midi note number |
| velocity | <code>Float</code> | Like Midi velocity but high res float of range [0, 1] |

<a name="Helper+createVolumeEvent"></a>

### helper.createVolumeEvent(uid, volume) ⇒ <code>Object</code>
Creates an event of type "volume".

**Kind**: instance method of <code>[Helper](#Helper)</code>  
**Returns**: <code>Object</code> - A volume event  

| Param | Type | Description |
| --- | --- | --- |
| uid | <code>String</code> | Unique ID of the event receiver. |
| volume | <code>Int</code> | Like Midi Volume (Integer of range [0, 127]) |

<a name="Helper+validateEvent"></a>

### helper.validateEvent(evt) ⇒ <code>Boolean</code>
Validate the datastructure of an event.

**Kind**: instance method of <code>[Helper](#Helper)</code>  
**Returns**: <code>Boolean</code> - True if event is valid, false if not.  

| Param | Type | Description |
| --- | --- | --- |
| evt | <code>Object</code> | An intermix event |

<a name="Helper+getNoteFrequency"></a>

### helper.getNoteFrequency(note) ⇒ <code>Float</code>
Returns the frequency of a note.

**Kind**: instance method of <code>[Helper](#Helper)</code>  
**Returns**: <code>Float</code> - Frequency  

| Param | Type | Description |
| --- | --- | --- |
| note | <code>String</code> &#124; <code>Int</code> | Note (like "c3", "a#5") or midi note number |

<a name="Helper+getNoteNumber"></a>

### helper.getNoteNumber(tone) ⇒ <code>Int</code>
Takes a string of the form c3 or d#4 and
returns the corresponding number. Upper classes
strings are allowed and "h" will be converted to "b".

**Kind**: instance method of <code>[Helper](#Helper)</code>  
**Returns**: <code>Int</code> - Number representing a note  

| Param | Type | Description |
| --- | --- | --- |
| tone | <code>String</code> | String representing a note |

<a name="Helper+isPlainObject"></a>

### helper.isPlainObject(obj) ⇒ <code>Boolean</code>
Tests if an object is a plain javascript object (object literal)
and not a constructor, instance, null or anything else.
as suggested by RobG:
http://stackoverflow.com/questions/5876332/how-can-i-differentiate-between-an-object-literal-other-javascript-objects

**Kind**: instance method of <code>[Helper](#Helper)</code>  
**Returns**: <code>Boolean</code> - True if plain js object, false if not  

| Param | Type | Description |
| --- | --- | --- |
| obj | <code>Object</code> | Any javascript object |


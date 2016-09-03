In this tutorial you'll learn how to create a basic synthesizer and control it with a sequencer and GUI controlls. You can see this in action by the BasicSynth demo on the homepage (which is still vaporware). You should have a basic knowledge about subtractive synthesis, especially [how filters and envelopes work](https://en.wikipedia.org/wiki/Synthesizer#Filter). Some basic knowledge of the [Web Audio Api](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API) can be helpful but is not necessary.

To keep things simple this synthesizer has just three components:

* An oscillator that runs a sawtooth waveform
* A lowpass filter directly connected to the audio output
* An AD envelope (attack/decay) that modifies the filter cutoff frequency

The note (osc freq) and envelope parameters will be exposed to the Intermix event bus so that they can be controlled by other Intermix components such as the sequencer.

We start with a constructor function that creates the filter:

    var BasicSynth = function() {
      this.filter = intermix.createBiquadFilter();
    };

Technically, Intermix is just an extension to the [AudioContext](https://developer.mozilla.org/de/docs/Web/API/AudioContext) of the Web Audio API. This means we can use all properties and methods of this object within Intermix. The _createBiquadFilter_ function is one of them. It creates a bare filter that can be configured at will:

    var BasicSynth = function() {
      ...
      this.initFilter();
      this.connect();
    };

    BasicSynth.prototype.initFilter = function() {
      this.filter.type = 'lowpass';
      this.filter.Q.value = 15;
      this.filter.frequency.value = 1000;
    };

    BasicSynth.prototype.connect = function() {
      this.filter.connect(intermix.destination);
    };

This makes the filter a lowpass filter, sets the quality to 15, the cutoff frequency to 1kHz and wires it to the soundcard output.

The oscillator also comes from the Web Audio API. Like all tone generators of this API, an oscillator can produce just one tone and gets destroyed afterwards. This means we have to create and wire new oscillators for every single note that gets played. A good solution for this is a little oscillator factory:

    BasicSynth.prototype.getNewOsc = function(freq) {
      var osc = intermix.createOscillator();
      osc.type = 'sawtooth';
      osc.frequency.value = freq;
      osc.connect(this.filter);
      return osc;
    };

Now we can call the _getNewOsc_ function with an audio frequency and we'll get a shiny new oscillator with a sawtooth waveform and its output connected to the filter.

Now that the audio chain is ready we can start to make noise:

    BasicSynth.prototype.start = function(freq, duration) {
      var osc = this.getNewOsc(freq);
      osc.start();
      osc.stop(duration);
    };

The _start_ function takes two arguments: frequency in hertz and duration in seconds. An oscillator gets created, starts playing at the given frequency and stops if duration is expired. When the oscillator is stopped it will be deleted by the garbadge collection and the connection to the filter will be destroyed automatically.

To play a note we can make an instance of BasicSynth and call start. E.g. if we want to play standard pitch A for one second we can do something like _synthInstance.start(440, 1)_. This would work but the output would sound boring and 'static'. To get a more dynamic sound we should have a simple envelope to modulate the cutoff frequency of the filter:

    var BasicSynth = function() {
      this.attack = 0.1;
      this.decay = 0.1;
      ...
    };

    BasicSynth.prototype.startEnvelope = function() {
      var now = intermix.currentTime;
      var parameter = this.filter.frequency;
      parameter.cancelScheduledValues(now);
      parameter.setValueAtTime(12000, now);
      parameter.linearRampToValueAtTime(22050, now + this.attack);
      parameter.linearRampToValueAtTime(1000, now + this.decay);
    };

If you are familiar with the web-audio-api you've probably seen something like this before. These are just a couple of scheduled value changes. First we have to cancel all scheduled frequency changes because value changes start at the end of the last scheduled change. We need to start it with a delay starting from current time so we have to delete these scheduled values.


But we can define custom events and handlers:

    var BasicSynth = function() {
      ...
      this.events = {
        filterEnvAttack: [0, 0.2, 0.1],
        filterEnvDecay: [0, 0.2, 0.1],
      };
  
      this.handleEvents = {
        note: this.handleNote,
        filterEnvAttack: this.handleAttack,
        filterEnvDecay: this.handleDecay
      };
    };

Custom events should be defined with a name and an array with min/max/default values. Furthermore we have to register our instrument to the event bus:

    var BasicSynth = function() {
      ...
      this.uid = intermix.eventBus.addRelayEndpoint('instrument', this.events, this);
    };

This is probably the most important step because it makes the instrument accessible to other Intermix components. The function addRelayEndpoint takes three arguments:
* The relay from which this component should be accessible (the instrument relay)
* An array of custom events
* The component itself

It returns a unique identifier for this component. Here we store it in a property although we don't need it. It can become handy in more complex scenarios. Now we should define the filter behaviour and connect it to the audio output:

 Now we can build the envelope generator:

    BasicSynth.prototype.startEnvelope = function(delay) {
      var parameter = this.filter.frequency;
      parameter.cancelScheduledValues(delay)
      parameter.setValueAtTime(12000, delay);
      parameter.linearRampToValueAtTime(22050, delay + this.attack);
      parameter.linearRampToValueAtTime(1000, delay + this.decay);
    };

 Next is to set a value as starting point of the envelope.
In this tutorial you'll learn how to create a basic synthesizer and control it with a sequencer and GUI controlls. You can see this in action by the BasicSynth demo on the homepage (which is still vaporware).

To keep things simple this synthesizer has just three components:

* An oscillator that runs a sawtooth waveform
* A lowpass filter directly connected to the audio output
* An AD envelope (attack/decay) that modifies the filter cutoff frequency

The note (osc freq) and envelope parameters will be exposed to the Intermix event bus so that they can be controlled by other Intermix components such as the sequencer.

First we need a constructor function that creates the filter and default values for the envelope. We can't create the oscillator and envelope yet because they will be dynamically created for each tone at runtime:

    var BasicSynth = function() {
      this.filter = intermix.createBiquadFilter();
      this.attack = 0.1;   // 0.1 seconds
      this.decay = 0.1;    // 0.1 seconds
    }


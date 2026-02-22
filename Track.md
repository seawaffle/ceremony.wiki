## track screen: your home in ceremony

the track screen is where most of the action happens. you get to tweak all these parameters to your heart's content. don't like what you're hearing? randomize stuff! do whatever makes you happy. the track screen is the place for you.

![track screen](https://github.com/seawaffle/ceremony/raw/main/images/track.png)

## what's going on here?

let's start from the top of the screen and work our way down. 

first, you have the track tabs. these let you know what track you're currently on. in the image above, we're on track 1. pretty self-explanatory, if you ask me.

next, it's the waveform. it looks cool, and the playhead moves. this gives you a visual representation of the current segment. other than that, you're not really interacting with it.

after that, you've got the parameter section. this is the meat of the screen. it's separated into four tabs (navigated by pressing tab):
- playback: this has your core playback functionality
  - playback: this can either be drone or sequence. drone endlessly loops over the segment, while sequence triggers when the noise grid sends reaches a certain level.
  - level: your basic volume control
  - pan: does what it says on the box. left and right
  - speed: let's you control how fast the playback occurs. this will also modify pitch, i'm not smart enough to do actual time-stretching.
- filter: has the filter, as well as various other parameters to impact the sound
  - filter type: switches between lowpass, highpass and bandpass
  - filter cutoff: controls where the cutoff of the filter is
  - filter res: the resonance of the filter
  - overdrive: level for a basic overdrive
  - tone: tone control for the overdrive
  - decimation: sample rate reduction (4kHz to 48kHz)
  - bit depth: bitcrushing (4 bits to 16 bits)
- delay: controls for per-track delay and reverb
  - delay time: delay time (10ms to 1s)
  - delay fb: delay feedback
  - delay mix: dry/wet mix for delay
  - reverb size: room size for reverb
  - reverb damp: damping
  - reverb decay: decay
  - reverb mix: dry/wet mix for reverb
- sequencing: controls for perlin noise sequencing. [this has a page to itself](Sequencing).
  - perlin x
  - perlin y
  - threshold
  - scale
  - beat div: (from whole note, to 16th note divisions, including dotted and triplets)

finally you have the status bar, but that's on every page. it lets you know play state, bpm, special messages, and some of the keypresses.

##  modifying parameters

to modify a parameter, press tab until you're on the correct tab and navigate to it with the cursor. then modify the parameter using ctrl+arrow keys. use up/down for coarse adjustments, left/right for fine adjustments. if you want to use a modulator, press one of the modulator keys (q/w/e/r). this will set the modulator on the given parameter. then you can press shift+arrow keys to adjust the depth of the modulation. note: a single modulator can modulate as many parameters as you want! don't feel shy about using them. a parameter can only be modulated by one modulator at a time. pressing another modulator key will switch to using that modulator. pressing the key for the current modulator will remove it from the parameter.
## modulator screen: get those parameters moving
![modulator screen](https://github.com/seawaffle/ceremony/blob/main/images/modulators.png?raw=true)
the modulator screen is where things can get weird. hopefully this gives you enough tools to really warp your sound to fit you. let's see what's going on. there are four identical sections on this page, one for each of the four modulators per track (q/w/e/r). each section has a cool waveform to show you what is going on, and some parameters. the available parameters change based on modulator type (changed via the type parameter):
- wave type modulators (sine, triangle, saw, square): your basic modulation. not a whole lot new happening here
  - sync: sync to tempo or free-running
  - rate/division: speed of the modulator. unsynced it goes from 0.01 Hz to 20 Hz, synced it goes from 4 bars to 1/32 note.
  - fold: a basic wavefolder. the most interesting on sine.
- turing modulator: based on an analog shift register/the turing machine module in eurorack
  - sync: again, sync to tempo or free running
  - rate: how quickly we're changing steps.
  - probability: the chance that the next step will change value. set to 100% for random, set to 0% to lock the loop you have
  - smooth: smooth the transition between steps
  - length: how long the turing modulator pattern is. between 2-16 steps
- envelope follower: follow the amplitude of another track. useful if you wanted something like sidechaining
  - source: choose a track to get the envelope from
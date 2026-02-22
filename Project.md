## project screen: save early, save often!
![project screen](https://github.com/seawaffle/ceremony/blob/main/images/project.png?raw=true)

the project screen has some important features:
- bpm: pretty explanatory, determines how fast the sequencer triggers
- swing: offsets every other trigger by some amount. maybe you can try your hardest to make ceremony make some ukg. i'd love to hear it.
- theme: choose between a couple of hastily made themes. at least it doesn't look gross
  - each theme should have a 256-color variant for those of you with uncool old terminals. it can be accessed using --color=256 from the command line
  - ceremony does support the [NO_COLOR environment variable](https://no-color.org/). that can also be accessed using --color=mono from the command line. don't get mad if it's hard to understand modulators and stuff.
- save project: this saves a ceremony project file (.cm). navigate to where you want and press tab to focus the field to enter a name. the project file is binary and encodes the wav file inside it, along with all parameters and scenes. also accessible everywhere using ctrl+s
- load project: loads a .cm file.
- open wav file: you can load a new wav file here. also accessible everywhere using ctrl+o
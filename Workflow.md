## what happens when i load a file?

when you load a file, ceremony randomly selects eight 'segments' and assigns them to the eight tracks. these segments are sections of the wav file you opened. they have a random length of between 1/32 and 1/256 of the length of the file you opened. additionally, each track gets randomly assigned a playback mode (drone or sequence). if it is in sequence mode, it also gets a beat division for the perlin noise grid. this controls how long each step on the noise grid takes. the noise grid itself is also randomized per track on file load. make sure to check out the [sequencing](Sequencing) page for more information on the noise grid.

all of the randomization can be redone at will by pressing enter (to randomize the current track) or shift-enter (to randomize all tracks).

## how do i make sense of any of this?

it can be a lot at first! please remember, this is a dumb idea i made for myself, it's going to be confusing. think of it like joining a new friend group. you're going to have to feel your way around for a bit, be confused by their inside jokes, learn what they think about things. this is usually my workflow when trying to get something happening:
- solo track one (press s). now instead of eight things yelling at me at once, i have one i can focus on. 
- press enter a few times. does anything sound good? if not, try pressing it some more.
- if i've found an interesting segment, then i start tweaking. maybe i change the playback speed. maybe i modify the perlin grid sequencing parameters to get different rhythms. maybe i slap some modulation on a parameter like filter cutoff.
- once i'm happy with how it sounds, i'll solo the next track and play some more.
- maybe i'll pop over to the mixer and mute the other tracks so i can see how these tracks are playing together.
- once i've got some stuff going in a way i like it, i'll save to a scene. that way i know i can always get back to a nice state.
- start all over again trying to find more sounds! save them to scenes.
- flip between scenes! treat it like an instrument.
- record things (press =). it will record anything that you do, so feel free to change scenes and modify while you're recording.
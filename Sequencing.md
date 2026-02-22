## how does sequencing work?

when a track is in sequence mode, it uses its randomly assigned grid of perlin noise. this is a 64x64 step grid, with an adjustable 4x4 window that is actually used for your sequencing. here are how the parameters available to you impact the sequencing:
- perlin x and y: these parameters shift the location of the window around the grid. this allows you to change the rhythms that the noise grid is giving you. protip: try modulating this! you can get some fun rhythms out of it
- threshold: this changes the value of the noise required to cause the segment to trigger. if you want it to trigger constantly, lower it to 0. if you want it to basically never trigger, bump it up to 1.
- scale: view this as zooming in and out of the noise. it changes the granularity of the noise. if you use smaller levels, you're going to get smoother noise with more similar steps. mess around, see what you like!
- beat division: choose how often the grid gets checked. goes from whole notes to 16th notes.

## why can't i control this how i want to?

i didn't want to have that level of control. ceremony is meant to make some happy accidents, it's not going to be what you want for complicated drum patterns. on the other hand, you can certainly do some basic stuff. for instance, if you wanted a four on the floor sound, lower threshold to 0 and change beat div to 1/4. maybe find a transient heavy segment and lower the speed, add some pitch modulation. now you've got a techno kick (sort of).
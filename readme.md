# PIANO PI

### _A Simple Portable Piano_

This is the documentation for my Piano Pi.

> I had the idea to create this project after recieving a Nektar SE25 keyboard from Jame Gam. It's really neat, but I really wanted to use it _on the subway_. I take the NYC Subway to + from school every day, and I'm always bored out of my mind. So why not play the piano?

For an explanation of how it works, see [explanation.md](explanation.md).

For my journal, see [journal.md](journal.md).

Total hours: 5.5 hours (+ 30 min testing)

# Piano Pi: explained

The system consists of:

1. A Nektar SE25 (thank you Jame Gam)
2. Rasp Pi 4B
3. USB Stick
4. Power Bank
5. Earphones

![hardware setup](image.jpg)

The Nektar sends MIDI signals. The Rasp Pi, powered by the bank and booted from the USB stick, interprets those signals and creates audio, which goes through the earphones.

Easy peasy.

_But how does the Rasp Pi convert MIDI to sound?_

Elementary, my peep.

1. Press key on keyboard
2. Keyboard sends a signal to the Pi in MIDI form
3. Advanced Linux Sound Architecture (ALSA) forwards MIDI from the keyboard's MIDI port -> FluidSynth's input
4. FluidSynth is a synthesizer which uses a SoundFont (collection of instrument sounds) to generate audio after recieving those MIDI inputs.

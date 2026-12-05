<!-------- ##

title: "Subway Keys"
github: "your repo"
description: "A way for me to use my MIDI keyboard anywhere without bringing my laptop!"
created_at: "2026-12-3"
------->

# December 3rd: Init

Okay! First journal of the project. First journal I've ever written, actually. Technically, it's December 3rd, but in 14 seconds it'll pass midnight, and.......... NOW it's December 4th. Oh no, my journal is entirely INACCURATE. Whatever will I do...

What was I doing again? Oh, right.

I had the idea to create this project after recieving a Nektar SE25 keyboard from Jame Gam. It's really neat, but I really wanted to use it _on the subway_. I take the NYC Subway to + from school every day, and I'm always bored out of my mind. So why not play the piano?

It would sharpen my skills, give me something to do, and (let's be honest) give me an opportunity to farm some serious aura off the depressed office workers heading off to their shift at BlackRock.

I figure the flow will go as follows:

1. Input on keyboard
2. Rasp Pi (I don't have a smaller controller) picks up that input
3. Input is converted into sound and outputted as MP3
4. It goes through the helpful headphone jack on the pi, straight into my ears.

So right now I'm downloading the Rasp Pi lite imager. Lite because the only method of Pi transfer I have is this crappy old 8 GB USB stick. Before I used it, I had to transfer all these childhood files into my Google Drive. I'm _NEVER_ letting anyone see them, but I'm certainly not deleting them. I think that Gen Z will be cursed by having their cringey childhood moments immortalized in digital format. In 20 years, I'm sure my family will love making fun of me for the contents of this Drive. Which is why I'm not letting them see it.

The Pi is charging in my lap right now. Once the image finishes, I'll transfer everything to the Pi. Hopefully I can get it recieving inputs before I go to bed.

IF I CAN BURN IT, that is. It's very very laggy ohhh there goes a spike

And off we go!

![alt text](image.png)

Also... I originally named this "Subway Keys" but I think "Piano Pi" might be better... The former emphasizes the _purpose_ while the latter sounds a lot nicer. I'll sleep on it.

And I just dropped my Pi. Doesn't seem to be damaged, but I'll put it somewhere safer than my lap... yeah, printer table works.

Wow... this imaging work is slowwwwwww. Doesn't help that my Wi-Fi sucks for some reason.

Y'know, this could be a legitimate product. If I use a cheaper board, add a battery, and get a clean case, this could be a very solid companion product, sold ALONG piano boards for like $25. If I can get it to work, I'll theorycraft that idea. Also, I just realized I don't even know if I have plug headphones. The ones I use every day are BlueTooth, and I am _NOT TRYING TO MAKE BLUETOOTH WORK_ (on my first try).

43%...
44%...
I guess this is what I'm doing with my life...

... how is it still at 46?

... how the HELL is it _STILL_ at 46????

Storage device write speed is 4 MB/s. But something is slowing it down. Maybe my computer is running slow... I'll close some programs. -> Yep, that did it. I was running a YT video in the background, and once I paused it the Imager got much faster. I guess I'll just... sit in silence... until it reaches 100%...

![alt text](image-1.png)

Phew! Finally done with that.

Next, SSH hell. First time setting it up. Unfortunately, probably won't be my last. But I got it to work WITHOUT stealing my dad's phone and opening the Spectrum app at two in the morning

![image](https://cdn.hackclub.com/01a23fbe-6ff4-79de-ba35-36e3969f9684/paste-1796365774168.png)

I might as well install FluidSynth and the MIDI Soundfont. I swear to God, it took me 15 minutes to write "sudo apt install fluidsynth fluid-soundfont-gm alsa-utils -y"

Okay... slight hiccup. I... don't actually have the headphones. I _THOUGHT_ I did. But it turns out my backup pair was actually wireless this whole time. So I'll have to find wired headphones. Not much of an issue. Pretty sure there are at least 3 pairs around the house. But I won't go looking this late at night. I'll continue tomorrow. All the other Powershell stuff worked pretty well. Software is set up. I think I just need to connect headphones, add some code, troubleshoot, and figure out how to make it actually work on the REAL subway.

**Today's time: 2 hr 24 minutes**

# December 4

My Pi has been connected to an energy source and to the Nektar. I just have to finish setting up the code, which I can do in a few hours.

I've been screwing around in Powershell. Two windows, actually. It's really hard to work with, and it's entirely new to me. But I'm slowly making progress.

![image](https://cdn.hackclub.com/01a24350-e61a-70e6-b4b6-41b233aad819/paste-1796425706126.png)

Lots of testing and debugging. Using a command to read all input from my keyboard. There was a delay, so I screwed around with my scripts. Still not fixed. I can't tell if it's

1. lag from my laptop
2. lag from my Pi
3. lag from Wi-Fi
4. built-in latency

Hopefully when I plug in my headphones and start testing, it'll be faster (since it doesn't need to go through my computer screen and the internet). Speaking of which... don't have any wired headphones. I looked around today, but couldn't find any. Either I find a pair tomorrow, or I buy one for cheap.

That's it for today.

**Today's time: 57 minutes**

# December 5

IT WORKS!

I did most of the terminal stuff yesterday. Today, I just had to wake everything up, connect stuff, and ta-da! I can now recieve notes after pressing a key on the MIDI keyboard. Right now I'm testing startup procedures. While I can get it to work via SSH on a laptop, the whole point is to NOT have the laptop on the subway. So I've been turning everything on and off, getting it to initialize.

I found a pair of earphones, which work well. I've also connected the pi to a charging bank instead of my desktop charger, and it worked perfectly. I think I'll take it to the subway soon, I just have to confirm it works as a portable device.

Also, I _might_ want to come up with a better way of storing this. Right now, all my components are sitting in a Ziploc bag, which DOES fit in my coat, but could melt. I don't know. I'll see what happens during the test.

Here's the hardware:

![hardware setup](finalsetup.jpg)

I'm also writing a lot today. Obviously this journal, but also my [explanation document](explanation.md) and README.

It's taking a surprising amount of time to debug and test. I'm having to write another script to automatically connect MIDI inputs to FluidSynth, since that's what isn't happening upon reboot.

_THERE_ we go! After a minute or so to boot up, the Pi is playing on its own. Soon, I'll test it on the subway. But the system works for now.

**Today's time: 2 hr 6 min**

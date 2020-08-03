# Welcome to the PianoScript wiki!
PianoScript is a 100% one-way music notation. What we mean by that is that there is only one way to display a piece of music. Because of that, it is totally possible to convert a midi-file to PianoScript notation. And that is the goal of this project: to create a program that converts any midi-file(for piano) into PianoScript notation. Like the name already says, PianoScript is meant for piano players.

In this wiki, we will explain every detail about PianoScript and how it works. PianoScript is still in development which means that we can still improve the musical language. If you like(after reading this wiki of course) to puzzle with us you are more than welcome to do so!

___

### pitch
We display pitch like this:

<img src="https://raw.githubusercontent.com/Floepke/PianoScript/play/wiki%20images/PianoScript%20Staff.png" width="200" />

The lines are the black keys, it is groups of two and three lines. On and in between the lines are the piano notes written as circles. The fill of the note is the same as the color of the piano key. A note consists of a notehead and a stem that points in the direction of the hand you have to use to play the note and is in this case, the right hand.

### chords

<img src="https://raw.githubusercontent.com/Floepke/PianoScript/play/wiki%20images/PianoScript%20e-f.png" width="200" />

The c#-d# and f#-g#-a# lines distance is 1.5 notehead height. In this way, the interval distances are equal. The figure shows hoe we can display an e and f inside a chord. But what do we do if a c and db are in the same chord?

### intervals

If a black and white key next to each other is played at the same time we draw them like this:

<img src="https://raw.githubusercontent.com/Floepke/PianoScript/play/wiki%20images/c-db.png" width="200" />

The stem is the position of both notes.
___

### rhythm

At this point you are ready to see your first PianoScript example bar:

<img src="https://raw.githubusercontent.com/Floepke/PianoScript/play/wiki%20images/first%20bars.png" width="700" />

rhythm is expressed in distances. think of it as a piano-roll editor view. To help reading the rhythm PianoScript uses a grid. There are two layers:
* Layer one is displaying the beats of the time signature. It consists of grey(#e3e3e3) and white rectangles which are 'behind' the staff.
* Layer two is a subdivision of layer one and is displayed as grey(#bcbcbb) and white lines. Inverted from layer one. They are only displayed if a note is off-grid in layer one(in the example in bar two is one 'layer 2' grid-line).
If we were drawing piano-roll-editor-style we wouldn't be able to read the music when there were 'clusters' of notes or overlapping notes.

There is more to tackle about rhythm. In the 'pitch' section we told you already about the direction of the stem. This means there can only be two voices if we compare it to traditional music notation. take a look at this picture:

![pianola roll](https://www.pianola.co.nz/public/assets/img/aeolian_roll.jpg)

This is an old piano-roll for a pianola and we took a lot of inspiration by looking at these rolls. The holes are there to let the mechanic know the key is still pressed. In PianoScript we draw a big dot to let you know the key is still pressed. In bar one there are two of those dots. They are displayed when a note of the same hand is still sounding. We have to mention that the already existing klavarskribo notation shares the same principle. Therefore we know this system is working very well.

### time signature
These are four bars of music written in 4/4 but we guess you already knew that. The time-signature is written using roman-numerals so we can't get confused by the bar numbers. They point out the beats and we can write '4/4' if we want to clarify the time signature.

### key signature
There is not a graphical way(right now) to express the key the music is in. But it can be displayed as text.
# Welcome to the PianoScript wiki!
PianoScript is a 100% one-way music notation. What we mean by that is that there is only one way to display a piece of music. Because of that, it is totally possible to convert a midi-file to PianoScript notation. And that is the goal of this project: to create a program that converts any midi-file(for piano) into PianoScript notation. Like the name already says, PianoScript is meant for piano players.

In this wiki, we will explain every detail about PianoScript and how it works. PianoScript is still in development which means that we can still improve the musical language. If you like(after reading this wiki of course) to puzzle with us you are more than welcome to do so!

___

### pitch
We display pitch like this:

<img src="https://raw.githubusercontent.com/Floepke/PianoScript/master/wiki%20images/wiki%20staff.png" width="200" /> [figure 1]

The lines are the black keys, it is groups of two and three lines. On and in between the lines are the piano notes written as circles. The fill of the note is the same as the color of the piano key. 

A note consists of a notehead and a stem that points in the direction of the hand you have to use to play the note and is in this case, the right hand. The stem is always the starting point of the connected notes.

### intervals

If a black and white key next to each other is played at the same time we draw them like this:

<img src="https://raw.githubusercontent.com/Floepke/PianoScript/work-in-progress/wiki%20images/minor%20second.png" width="300" /> [figure 2]

Although it looks like the black note is starting earlier than the white, all notes in the chord are starting at the stem-line position. So only in case of a minor second(like f-gb) we display the black key before the stem.

___

### clef

<img src="https://raw.githubusercontent.com/Floepke/PianoScript/master/wiki%20images/wiki%20cleff.png" width="400" /> [figure 3]

A PianoScript staff has always a clef. That's the dashed c#-d# lines, where the central c is positioned on the staff and where octave 4 starts. De clef is always in the staff so you can refer to it as the 'central c-lines'.

___

### rhythm
rhythm is expressed in distances. think of it as a piano-roll editor view. We always write the time-signature in text. To help reading the rhythm PianoScript uses a grid. There are two layers:
1. is displaying the beats of the time signature. It consists of grey(#e3e3e3) and white rectangles which are 'behind' the staff.
2. is a subdivision of layer one and is displayed as grey(#bcbcbb) and white lines. Inverted from layer one. They are only displayed if a note is off-grid in layer one(in the example in bar two is one 'layer 2' grid-line).

<img src="https://raw.githubusercontent.com/Floepke/PianoScript/master/wiki%20images/wiki%20first%20bars.png" width="700" /> [figure 4]

Like you see in the above example, we can manually group notes/chords by using beams just like in traditional notation. That said, a lot of elements are similar to traditional notation. we can have:
* repeat signs
* double barlines
* beams
* slurs
* PP/FF
* lyrics
* fingering

**First goal**

But the first goal of this project is to create an automated system that only displays rhythm and pitch with default beaming depending on the time signature. All other elements require human editing.

**More rhythm**

There is more to tackle about rhythm. In the 'pitch' section we told you already about the direction of the stem. This means there can only be two voices if we compare it to traditional music notation. take a look at this picture:

![pianola roll](https://www.pianola.co.nz/public/assets/img/aeolian_roll.jpg) [figure 5]

This is an old piano-roll for a pianola and we took a lot of inspiration by looking at these rolls. The holes are there to let the mechanic know the key is still pressed. In PianoScript we draw a big dot to let you know the key is still pressed. They are displayed when a note of the same hand is still sounding. We have to mention that the already existing klavarskribo notation shares the same principle.

### rests
Because PianoScripts rhythm is in distances rests are too. If there is a rest we write a '>' to give the notes endpoint.

[figure]

This example shows a few bars of music with rests in it.

### time signature

<img src="https://raw.githubusercontent.com/Floepke/PianoScript/master/wiki%20images/wiki%20time%20signature.png" width="600" /> [figure 6]

These are three possible options in displaying a group of three beats in PianoScript. 

The four bars of music(figure 4) is written in 4/4 but we guess you already knew that. The time-signature is written using roman-numerals so we can't get confused by the bar numbering. They point out the beats and we can write '4/4' if we want to clarify the time signature. The common time signatures like 2/4, 4/4, 3/4, 6/8, do have their own identity. 2/4, for example, has a ['ta' ta] or [ta 'ta'] pattern and 4/4 has [Ta ta 'ta' ta]. 6/8 can be divided into groups of three and in groups of two.

___

### key signature
Although it is not necessary to be able to play, we can express the key-signature/scale in text. Like 'e-major' for example. But because some pieces don't have a clear scale it's written in, by default there is no key signature.
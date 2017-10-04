Congratulations on your interest in the Earfuck programming language. You have excellent taste.
This page is a primer on how to write programs that are both functional and aestheticically appealing. By choosing Earfuck, you've taken the first step.

## What's with the name?

Earfuck is inspired by [[Brainfuck|https://en.wikipedia.org/wiki/Brainfuck]], an esoteric programming language developed by Urban Müller.

## Getting started

If you haven't already picked up a copy of [[VIBE|VIBE-–-Visualizing-virtuosity]], the graphical interface to Earfuck, you can grab a runnable JAR from our Downloads page [TODO - add link]. This is the easiest way to get started with writing Earfuck.
Just double-click it to start up VIBE and begin your Earfuck journey.

## A brief note on notation

As you've probably gathered, Earfuck programs are simply single-voice pieces of music. For convenience, we use a simple-text based notation for pieces:
* Notes are written as a letter name followed by an octave number: **C4  D2  G3**.
* Earfuck follows the convention that **C** is the lowest white note in an octave – so **G4** is lower than **A4**. Thus **C4 D4 E4 F4 G4 A4 B4 C5** is an ascending scale.
* Use **R** to indicate a rest.

Earfuck code is case-insensitive.

Put a section of notes in **(** parenthesis **)** to indicate that it is played faster than the surrounding notes. Earfuck only cares about relative changes in speed, so there's no need to be more precise than this.
The Earfuck note performer plays parenthesis as a halving in note length, to make for more natural-sounding pieces.
Parentheses should have spaces on either side.

For an example, let's have a snippet from the delightful *Ode to Joy*:

**D4 D4 E4 C4 D4 ( E4 F4 ) E4 C4 D4 ( E4 F4 ) E4 D4 C4 D4 G3 R**

![Ode to Joy Score](http://i.imgur.com/hg9EjAT.png)

That's the boring bit out of the way – now on to the fun stuff!

## Earfuck syntax

Earfuck can be understood in one of two ways. If you are an enlightened renaissance man (or woman) with poetry in your soul, you will appreciate the elegant symbolism of the following subsection.

If you are an embittered and cynical heathen with no appreciation for art or beauty, [click here](https://github.com/StefanKopieczek/Earfuck/wiki/Coding-in-Earfuck#wiki-soulless-and-boring-mechanical-details) to skip to the terse, brutalist, mechanical explanation.

### Elegant, artistic interpretation ###

Imagine a vast concert hall: the conductor striking a pose, the musicians poised to play, and the audience waiting in breathless anticipation of a masterful performance.

The emotional state of an audience, as every performer knows, is a complex and multifaceted thing. The skill of the musician lies in manipulating the mood of the audience – from triumphal joy one moment to the depths of despair in the next – in order to create the desired impression.

It is a matter of simple logic that whatever effect a single note might have can be intensified by repeating it multiple times, the better to drive home the emotional content of the note. It stands to reason then, that to produce an emotion to a particular degree, one must simply repeat the appropriate note the requisite number of times.

The musically-aware reader will already know, of course, that an individual note has no emotional content of itself. Rather, it is in relation to the pitch of previous notes that the effect of a single sound is realised.

These two key facts give us all we need to shape the atmosphere of our (virtual) concert hall in whichever way we choose. 

Playing a notes of successively increasing pitch will prepare the audience for changes in successively more positive emotions; and similarly, runs of decreasing pitch will prepare the audience for changes in a more negative emotion.
For example, **C4 D4 E4** will prepare the audience to have their 2nd emotional state influenced (if you'll forgive the crude nomenclature), and **F4 E4 D4 C4** will ready them to have their -3rd state altered.

Repetition of a note will produce a change in the current emotional state. Repetition of a note higher than the previous (e.g. **C4 D4 D4 D4**) will increase the intensity of the current emotional state; repetition of notes lower than the previous will deaden the intensity (e.g. **D4 C4 C4 C4**).

The diligent student might study these examples in order to appreciate the wisdom of these instructions:
* **C4 D4 E4 E4 E4 E4** will cause an intensity of the 3rd degree in the 2nd emotional state.
* **C4 E4 G4 G4 G4 G4** has exactly the same effect.
* **G4 F4 E4 D4 D4 D4** will cause an intensity of -2 in the -3rd emotional state.
* **C4 D4 E4 D4 C4 C4** will produce an intensity of -1 in the 2nd emotional state (for it prepares the audience for the 3rd state, then for the 2nd by means of a decreasing note, and then repeats the note to produce the change in mood).
* Similarly to the above, **C4 F4 E4 D4 C4 C4** will result in the 1st degree of intensity in the -2nd emotional state. 

The canny musician knows that silence is as important as sound for a successful composition. The effect of silence is to evoke a response from the audience. The nature of this response depends on whether the audience has just been enlivened by an increasing note, or made more pensive by a decreasing one.

In a pause following an increasing note, the audience will excitedly announce the intensity of their current emotional state. A pause following a decreasing note evokes a meditative feel, allowing the conductor (you) to suggest an intensity for the current emotional state during the performance of the piece – the susceptible audience will accept the intensity so provided. As per the 'notation' section above, rests are denoted by **R**.

"But!" I hear you say, "pitch and silence are all very well, but doesn't rhythm play an important part in any piece?"  
Absolutely. In fact, the audience love increases in speed so much that the performers are obliged to repeat blocks of increased speed over and over again, until the intensity of the audience's emotional state at the end of the block is reduced to 0 – that is, they get bored. If an audience seems bored when an increased-rhythm block is reached, the performers will wisely choose to omit it altogether to avoid wearying the audience. Blocks like this are called 'encores'.
For example, the following composition will excite the audience so much that the performers will be forced to play it indefinitely:
* **C4 D4 D4 ( D4 )**

The following composition will play the faster note twice:
* **C4 D4 D4 D4 E4 D4 ( D4 )**

And the following composition will skip the fast block altogether (which is probably for the best):
* **C4 ( D#4 F1 F#1 F7 G#1 Bb1 B1 )**

###Soulless and boring mechanical details

If the above artistic explanation was a little too refined for your taste, here are the simple facts.

* Memory is a linear tape of cells, extending infinitely in both directions.
* Each cell is initially zero, but can hold any IEEE integer value.
* The program has a tape head pointing to a single cell of memory. This can move left or right on the tape.
* When the parser plays a note, it acts as follows:
    * If the note is higher than the previous one (discounting rests), the tape head moves right.
    * If the note is lower than the previous one (discounting rests), the tape head moves left.
    * If the note is the same as the previous one (discounting rests), we either increment or decrement the value of the current cell according to whether the last change of pitch went higher or lower.
    * If there was no previous note (i.e. we are parsing the first note) we take no immediate action.
* A rest **R** will have one of two effects:
    * If the last change of pitch was upwards, we output the numerical value of the current cell.
    * If it was downwards, we prompt for an integer to store in the current cell.
* Sections in **(** parenthesis **)** indicate faster sections, called 'encores'. These are played only if the current cell has a nonzero value. When the end of an encore section is reached, if the current cell is nonzero, it will be played again. This process repeats until the current cell is zero when the end of the encore section is reached. Encore sections can be nested to arbitrary depth.

## Worked examples

### Sum
This program repeatedly prompts for integers until a 'zero' is entered. It then adds together all its inputs and then prints out the result.    
**C4 E4 D4 R ( E4 F4 D4 R ) C4 B4 ( C4 D4 C4 C4 G3 ( G4 E4 C4 ) D4 D4 ( E4 G4 C4 B3 A3 ) C4**

**C4 E4 D4 R ( E4 F4 D4 R )**  
    Take input until user enters 0  

**C4 B3 (**  
    WHILE cell to the left is not 0  

**C4 D4 C4 C4**  
    Subtract one  

**G3 ( G4 E4 C4 )**  
    Move left until you find a 0  

**D4 D4**  
    Move right & add one (to answer cell)  

**( E4 G4 C4 ) B3 A3**  
    Move right until you find a 0, then back one  

**) C4 R**  
    ENDWHILE, then output answer 
Do you find yourself frustrated with the limitations of modern programming languages? Do you long for a language with aesthetical considerations built in as a core language feature? Do you feel that language designers place too much emphasis on readable syntax? Do you find Brainfuck too easy to work with?

If so, you're going to *love* Earfuck. [Click here](https://github.com/StefanKopieczek/Earfuck/wiki/Coding-in-Earfuck) for the details, or read on for a higher-level picture.

### You still haven't told me what it is.

It's a very simplistic programming language based around musical notes. Any single-voice melody is a valid Earfuck program – and the Earfuck parser will play back the notes as it reads them, so you can enjoy the aesthetic qualities of your code aurally as well as intellectually.

For example, this program prompts for a sequence of numbers, terminated by '0', and sums them.
![Program for adding a sequence of numbers](http://imgur.com/y5Ellb5.png)

The idea behind it is based on the better-known [Brainfuck](http://en.wikipedia.org/wiki/Brainfuck) – you have an array of memory cells which can hold any integer value, and a pointer head that can move along the tape, increment and decrement cells, and input and output cell values. 

### What does that have to do with musical notes?

Unlike Brainfuck, Earfuck commands are just sequences of musical notes. The Earfuck interpreter steps through the notes in order, and performs instructions based in the changes in pitch and length relative to the previous note. See [Coding in Earfuck](https://github.com/StefanKopieczek/Earfuck/wiki/Coding-in-Earfuck) for more details!

### I love music, but I hate pointers! Can I still enjoy Earfuck?

We're glad you asked that. In response to popular demand, we've created two higher-level languages – [EAR](https://github.com/StefanKopieczek/Earfuck/wiki/EAR-%E2%80%93-orchestrating-opcodes) and [LOBE](https://github.com/StefanKopieczek/Earfuck/wiki/LOBE-%E2%80%93-bach-to-basics) – which are similar to Assembly and BASIC respectively. These compile down to Earfuck, so you can appreciate the beautiful melodies that your code produces, without having to go to the trouble of writing in Earfuck.

### That sounds great, but I hate working on the command line!

We think Earfuck should be easy to enjoy for everybody, even the command-line phobic. We wrote [VIBE](https://github.com/StefanKopieczek/Earfuck/wiki/VIBE-%E2%80%93-Visualizing-virtuosity) just for you – it's a fully-featured IDE (for some definition of 'fully', 'featured' and 'IDE') which incorporates LOBE, EAR and Earfuck into one accessible package. Give it a try!

### Your ear-based puns are excellent

Thank you! It's nice to be appreciated!
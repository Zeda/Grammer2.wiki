# Grammer 2

Hey! You! This app is still in development! If you have issues, please send me an email, post in the forums, or open an issue on GitHub! Thanks, you're the best :)

To follow the progress of Grammer, check out [Omnimaga](https://www.omnimaga.org/grammer/), [Cemetech](http://www.cemetech.net/forum/viewforum.php?f=71) or [GitHub](https://github.com/Zeda/Grammer2), where development is most active.

If you have questions or suggestions, feel free to email me, post in the forums, or open an issue on GitHub!

***

## What Is Grammer 2?
Grammer is a powerful programming language for the TI-83+/84+/SE calculators.
It started out as an assembly program (Grammer 1) and then it started to be too large
and became an App instead (Grammer 2). While Grammer 1 programs should be compatible
with Grammer 2, Grammer 2 offers far more features.

Whereas TI-BASIC is meant for math and analysis and stats, Grammer is meant for games.

* Downside: Grammer math is faaast compared to BASIC, but it is very limited.
(You have numbers from 0 to 65535, and only integers. Fast, but limited.)
* Upside: Grammer has way more to offer for fast graphics and data storage (ex. : You can create an appvar to store save data.)

If you are going to learn how to effectively use Grammer, you will first need the Grammer interpreter on your calculator (this document assumes you have the latest version of the Grammer App). After that, you should become familiar with Grammer's:
* [Number system](#number-system)
* [Math](#math)
* [Pointers](#pointers)
* [Drawing](#drawing)
* [Data structures](#data-structures) (sprites, arrays)


## Getting Started
First, send Grammer 2 to your calculator. If you have this document, I assume you have the App (in the `bin` folder `grammer.8xk`).
Next, run the app on your calc. Grammer is now installed until your next RAM clear.
The app's menu controls are as follows:

* [Clear] exits
* [Up/Down] scroll through the filtered list of programs and appvars
* [Enter] selects a program or appvar to run as a Grammer program
* [*] toggles archived/unarchived
* [Y=] toggles the `Gram` filter. This shows only files with a Grammer header.
* [Window] toggles the `AppV` filter. Toggled on, this will only show appvars, off will show progams and appvars.
* [Zoom] toggles the `Asm` filter. Toggled on, this will only show assembly programs.
* [Trace] exits the app, like [Clear].
* [Graph] shows more options. At the moment, enable/disable the lowercase and the token hook.

![Grammer Main Menu-- (Default) Grammer programs only](https://github.com/Zeda/Grammer2/blob/master/docs/img/img000.png)
![Grammer Main Menu-- All Programs and Appvars](https://github.com/Zeda/Grammer2/raw/master/docs/img/img001.png)
![Grammer Main Menu-- Appvars Only](https://github.com/Zeda/Grammer2/raw/master/docs/img/img002.png)
![Grammer Main Menu-- Assembly Programs Only](https://github.com/Zeda/Grammer2/raw/master/docs/img/img003.png)
![Grammer Main Menu-- More options menu](https://github.com/Zeda/Grammer2/raw/master/docs/img/img004.png)

## Your First Program
Grammer programs start with `.0:`. I like to make my header like this, and you'll see this throughout the documentation:
```
:.0:Return
```
This way, if Grammer isn't installed, the BASIC interpreter just exits. You could also do something like:
```
:.0:Pause "GRAMMER 2 NOT INSTALLED":Return
```

In Grammer, lines that start with a `.` are treated as comments/labels. So when the Grammer interpreter is installed, the line is ignored. When it isn't installed, the line is run as valid TI-BASIC.

Grammer programs only stop when `Stop` is reached, or there is an error. **Your code must have a `Stop`, otherwise it *can* crash your calculator!**

With that out of the way, try out your first program:
```
:.0:Return
:ClrDraw
:Text(0,0,"YUM
:DispGraph
:Stop
```

It should look like this:

!["Yum" example.](https://github.com/Zeda/Grammer2/raw/master/docs/img/img006.png)

As you might expect from TI-BASIC, `ClrDraw` clears the graph screen, `Text(0,0,"YUM` draws `YUM` to the upper-left corner of the graph screen, and `DispGraph` just displays the graph screen. This last piece is redundant in BASIC, but necessary in Grammer. This is fantastic
for when you want to do a lot of drawing, *then* show the contents. In TI-BASIC, the user
sees everything as it is being drawn. Aside from smoother graphics, this also helps with
speed since the LCD on these calculators is a bottleneck-- the LCD is pretty slow, so LCD
updates have a lot of code to wait for the LCD to be ready. 

## Pointers
To understand pointers, you have to understand how memory works. First, every byte of memory has what is called an address. An address, is a pointer to that byte. For example, the first byte of memory is at address 0, the second byte is at address 1, et cetera. On these calcs, there are 65536 bytes of memory addressed at a time. The last 32768 bytes are RAM. This is where your program and everything in it is stored. This has some powerful implications. If you have a pointer to a section of code and you tell Grammer to start executing there, it can jump there immediately. If you have a pointer to a string, you can use that pointer to draw the string or use it. This means you don't have to create any external variables for your strings or sprites. If you want to create an appvar for save data, having the pointer to that lets you edit the data, save to it, or read from it. Pointers are powerful. As such, you will probably be using them frequently. It is not coincidence that Grammer vars hold 16 bits and pointers are 16-bit.

Vars are two byte values. These can hold a 16-bit number, so these are well suited to holding pointers. These are all the letters `A` to `Z` and `θ` and `A'` to `Z'` and `θ'`. For readability, you can use the lowercase letters instead of `A'`, for example.

How do you store to these? Like all BASIC programmers know, use `→`. For example: `3→A`  
Likewise, for a string: ```"Hello World→A```  
Don't be fooled, that does not store the string anywhere. It just stores where the string is located in A.
So if you change the byte at A, you will change the "H" in your program. If you want to try it, run this program and then check the source again.
```
:.0:
:"HELLO WORLD→A
:int(A,47
:Stop
```
You will see that after running the program, it now says `"QuartReg ELLO WORLD"` ! That is because we changed the first byte of the string to the value `47`, which corresponds to the token `QuartReg `. Be careful! Not all tokens are one byte-- lowercase letters are a notorious example of two-byte tokens.

Pointers are also useful with labels or finding programs. Anything that requires searching, actually. For example, to goto a label, you would do something like `Goto Lbl "HI` and that would jump to the label named `.HI`. You can also get a pointer to this label. If you need to jump to that label often, this saves lots of time by not having to search for the label every time. Remember, everything is math in Grammer:
```
:.0:Return
:Lbl "HI→A          ;Locates the label .HI and stores its pointer to A.
:Repeat getKey(15   ;`getKey(15` returns 1 if clear is being pressed
:prgmA              ;This calls the subroutine pointed to by A
:End
:Stop
:.HI
:B+1→B
:Text('0,0,B        ;Displays the number B at (0,0)
:DispGraph
:End                ;End the subroutine
```
Remember to always `End` your subroutines! Now I want to take time to finally start explaining some code. Labels can be a bit more descriptive than in BASIC. You can use up to 42 bytes for a name, technically, but try to maintain readability. You can also use pretty much whatever tokens you want in a label name. For example, I had a label named `ICircle(` that I had draw inverted filled circles. `Lbl ` takes a string argument where the string is the name of a label. It returns the pointer to the line *after* the label.


`Goto ` and `prgm` let you redirect your program. `Goto ` jumps to the code and `prgm` will execute the code and return once it gets to `End`. Both of these take a pointer to figure out where to go.

`Repeat` works like it does in TI-BASIC. It first executes the code between `Repeat`...`End` and then it tests the condition. If the result is 0, it repeats the procedure. If it is anything else, it stops looping and continues after the `End`.

`getKey` gives you two ways to read keys. Key codes are different in Grammer from TI-BASIC. The first way is to use it like you would in TI-BASIC. For example, `getKey→A` stores the current keypress in A. You can also use something like `getKey(15` to quickly test a specific key. This is great if you want to use multiple key presses. I shamelessly stole this wonderful idea from Axe, I think. Or maybe somebody suggested it to me? I can't remember.

## Math
See the [Math](math.md) documentation.

### Number System

## Drawing
See the [Drawing](drawing.md) documentation and the [Drawing Commands](tutorials/drawing.md).

## Data Structures

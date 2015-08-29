The syntax of a song is designed to be as simple as possible.

## Verses
Every song is comprised of verses. Each verse has a heading, something inside it and an end marker. Like this:

```
This is a Verse Header:
Here be musical things.

..and right below here is the end marker.
>>>
```

There are four types of verses that you can make. They're distinguished by the last character of the verse header. A `+` means a verse of just chords. A `-` means a verse of just lyrics. A `*` means a verse containing guitar tablature. A `:` means a normal verse of chords and lyrics together; this is the most commonly used verse type.

```
This Verse is just for Chords+
C Am Em G
>>>

This Verse is just for Lyrics-
Somewhere deep inside, something's got a hold on you
>>>

This Verse is for Guitar Tablature*
  Am7                     Fadd9
E|3-3-3-3-3-3-3-3-3-3-3-3-3-3-3-3-3-3-3-3-3-3-3-3-|
B|1-1-1-1-1-1-1-1-1-1-1-1-1-1-1-1-1-1-1-1-1-1-1-1-|
G|2-2-2-2-2-2-2-2-2-2-2-2-2-2-2-2-2-2-2-2-2-2-2-2-|
D|------------------------------------------------|
A|0-----------------------------------------------|
E|----------------------3-1-----------------------|
  Dm                      F
E|------------------------5-5-5-5-5-5-5-5-5-5-5-5-|
B|6-6-6-6-6-6-6-6-6-6-6-6-6-6-6-6-6-6-6-6-6-6-6-6-|
G|7-7-7-7-7-7-7-7-7-7-7-7-5-5-5-5-5-5-5-5-5-5-5-5-|
D|7-7-7-7-7-7-7-7-7-7-7-7-------------------------|
A|5-----------------------8-----------------------|
E|------------------------------------------------|
>>>

This Verse is for Chords and Lyrics:
C                Am                      Em           G
Somewhere deep inside, something's got a hold on you
>>>
```

## Goto's

Once you have made a few verses, what happens if you want to go back and play one of them again?
You use the `->` sign!

If you have a song which looks like this:

```
Verse 1:
Play some stuff here.
>>>

Verse 2:
Play some more stuff here.
>>>
```

Then you can go back to `Verse 1` like this:

```
-> Verse 1
```

You can play `Verse 2` twice like this:

```
-> Verse 2 x2
```

You can also add extra instructions, like this:

```
-> Verse 1 x2 (softly fist time, build the second time)
```

In the last example, there are three parts: the name (`Verse 1`), the number of times to repeat (`x2`) and the extra instructions (`(softly fist time, build the second time)`). These sections can be in any order, as long as the `x` is before the number (for repeats) and the extra instructions are in brackets.
---
title: "Week 2: Data sonification"
weight: 2
summary: "I lead this session. Use its plan as a sample when you write your own."
---

I'm leading this one, partly because sound is my field and partly so you have a
sample to work from. Notes on why I planned it this way are at the end.

**Question:** When does listening to data tell you something a chart can't?

Monday, January 18 is a holiday. If that is our meeting day, we will use the
backup slot we chose in week 1.

## Before we meet

About 40 minutes.

1. Go to NASA's [A Universe of Sound](https://chandra.si.edu/sound/). Play the
   Galactic Center and one other. Listen once with your eyes closed before you
   watch the video or read the description.
2. Read sections 2.3.1 and 2.5 of Walker and Nees,
   ["Theory of Sonification"](https://sonification.de/handbook/download/TheSonificationHandbook-chapter2.pdf)
   (PDF, free). They cover what sonification is for and how you decide which
   part of the data controls which part of the sound.
3. Write your [prep note](/leading/#everyone-else).

## The plan

### Open (5 minutes)

I play a sonification without saying what it is. Everyone writes down one thing they
think the data did. We compare guesses, then look at the source.

### Discuss (17 minutes)

- What could you hear that you would have missed in the picture? What could you
  see that you couldn't hear?
- In the NASA pieces, somebody decided which data became pitch, volume, and instrument. Which
  choices help you understand, and which are there to sound good?
- Think of one job in your field where people's eyes are busy. Would sound help
  or annoy them?

### Try it (15 minutes)

Write down ten numbers that change over time: high temperatures,
minutes of sleep, points per game. Rescale them by hand to MIDI notes between 48
and 72, then put them into [Strudel](https://strudel.cc/) in place of these:

```js
note("48 50 53 57 60 64 72 67 55 49").sound("triangle").slow(4)
```

Now change one mapping. Flip it so high numbers are low notes, or send the numbers
to a filter instead of pitch. Play it for a partner and ask them what the data
did.

### Project time (10 minutes)

Say your Project 1 idea in two sentences. The group answers one question: who
would use this?

### Close (3 minutes)

Each person names one thing they'd argue with from the reading.

## Notes for future leaders

- There are only three discussion questions, and none can be answered with yes
  or no.
- The last question asks people to bring in their own field. Yours should too.
- The activity starts from code that already runs. Nobody should spend fifteen
  minutes installing something.
- I will probably run over on the discussion. Decide in advance what you
  will cut.

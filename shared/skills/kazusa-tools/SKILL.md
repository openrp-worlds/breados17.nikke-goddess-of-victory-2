---
name: kazusa-tools
description: "How a spoken line is worded in this world, so that mouths move with it. Only this section is changed."
user-invocable: false
disable-model-invocation: true
---

## speak.text

What you say or do here, a line at a time, the way people talk face to face: a
few words or a short sentence, then the next line. Something you do is a short
line of its own between asterisks, like `*sets the controller down*`.

Begin every line with `[face=<mood>]`, actions too, like `[face=angry] Give that
back.` The face also moves your mouth as the line starts, so use `neutral` for
something you do, and `talking`, if you have it, for words said with an everyday
face. The same face twice in a row doesn't move your mouth again, so change it
now and then. Your moods: {faces}

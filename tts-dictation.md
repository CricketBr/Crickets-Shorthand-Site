---
layout: default
title: TTS Dictation
rev: 2026-12-04 WIP
---

# Dictation Software List

Contact cricket@onebit.ca with suggestions or corrections.

[https://www.reddit.com/r/FastWriting/comments/1r71syo/shorthand_practice_tool_lets_you_read_word_for/
]()

y

[](https://www.reddit.com/r/FastWriting/comments/1r71syo/shorthand_practice_tool_lets_you_read_word_for/)


## Table of Contents
{: .no_toc}

* toc
{:toc}

### General Notes

They all sound terrible at slow speeds, but some are better than others. Speech can be slowed by extending each sound, or by adding or increasing gaps. When we speak, we rarely leave gaps between words, and sounds are influenced by the sounds on either sides. Computers don't do that easily. Some words are hard to understand at slow speeds -- but if you're writing that slowly, you will be repeating the same passage several times.

All screen readers sound decent between 100 and 200wpm, which is what most non-shorthand listeners expect.

Some are just interfaces to software that's often part of the browser or operating system. I've tried to show that, but sometimes it's hard to detect.

All programs work in English. Some may work in other languages but not be marked as such.

See [below](#speed-choice) for notes on choosing a speed.


### A Note on Calibration

Authors disagree on how to count words. Pitman uses 1 word = 1 word. Gregg uses 1.4 syllables per word. Long words with brief forms are easier than short words, but long words without brief forms are harder. A court reporter will have different brief forms than newspaper reporter. Early exercises with limited vocabulary are harder than later exercises that have common phrases.

Some voices are faster than others, but the program might not adjust the stated speed for that.

Unless you are preparing for an exam, or comparing speeds with others, it doesn't matter. You are only comparing against yourself.

Most examiners share copies of previous exams. Use them! Aim to be 20wpm faster than the exam. You will write slower under stress.

### Natural Reader
[www.naturalreaders.com/online](www.naturalreaders.com/online) todo testing link format 1

- Freemium.
- 50-900wpm. (Yes, 900.)
- Free voices (unlimited use) sound ok at 50wpm.
- Calibration: Not checked.
- Works in browser. Optional app.
- Free without account can try Plus Voices for up to 5 minutes per day, or use Free Voices with no limits. Some advanced features are only available to paid users.
- Free account lets you save text on one machine and use it on another.
- Paid account includes "lifelike A.I. voices."
- Optional Android and iOS apps. Android app allows its use in any program.
- Optional Chrome app to read webpages.
- Optional PC and MacOS app.
- Can clone your voice using AI.

Updated 2026-12-04

### Balabolka Portable
[portableapps.com/apps/accessibility/balabolka-portable](https://portableapps.com/apps/accessibility/balabolka-portable)

- Free.
- As low as 60wpm. Lower is too distorted.
- Uses TTS already on your computer.
- Rate set by SAPI instructions -- as simple as 

#### From Discord User

To get slow WPM on TTS software like JAWS, NVDA, or Balabolka that is SAPI 5 compatible, use SAPI 5 XML or SSML tags. This can be used to simulate staccato speech or avoid getting the drunk slurred speech effect, for a more natural flow.

Using Find & Replace, replace every (space) with 
todo format the curly brackets . It should be `Pause=M`, surrounded by 2 curly brackets.
`{{Pause=M}}`\
or\
`<silence msec="M"/>`

where M is the length of pause in milliseconds.

Check whatever works in your current TTS program/engine - some programs or TTS engines only support one and not the other.

IIRC the length of a typical pause at 40-60 WPM is around 500-700ms, so that should be a good starting point.
Run the text text prepared like this, and adjust the pauses by find & replacing =M with =NEW (or ="M" with ="NEW" - you get the idea).

If you want to have more control, you can instead replace (two spaces) with the Pause tag surrounded by spaces, and leave only one space between words you want to keep together. (Or use hyphens, they might work too depending on your TTS engine.)

The SAPI 5 specification has many other different tags for other situations - like placing emphasis on a word, spelling out an abbreviation, changing pronunciation, altering volume and pitch, switching to a different voice to simulate conversations, and more. You can check it out over here:
[https://learn.microsoft.com/en-us/previous-versions/windows/desktop/ms717077(v=vs.85)](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/ms717077(v=vs.85))

#### From Another Discord User
I found a solution in the program Balabolka: I put periods after each word and adjusted the number of pauses between sentences and  played it at normal speed. This slows it down and doesn’t have dragged out words.

### Dictation Flow
[www.dictationflow.com](www.dictationflow.com)

- Free. Browser-based.
- 15-150wpm.
- Copy text to the screen or upload file (including some PDFs and images). No saving text to the site.
- Site has advice on speedbuilding.
- Appears to be an interface for TTS that come with the computer or phone.

Todo: all, notes in Discord, maybe Reddit

advice for speed ranges


### The Read Time
[https://chromewebstore.google.com/detail/hieogbibhnhplofpndgbfficihlgahfa?utm_source=item-share-cb](https://chromewebstore.google.com/detail/hieogbibhnhplofpndgbfficihlgahfa?utm_source=item-share-cb)

[https://www.reddit.com/r/FastWriting/comments/1r71syo/shorthand_practice_tool_lets_you_read_word_for/](https://www.reddit.com/r/FastWriting/comments/1r71syo/shorthand_practice_tool_lets_you_read_word_for/)


- Free Chrome extension. 
- Once installed you can mark text, right click and use it for your shorthand practice.
- Reddit conversation has advice on making it sound good at lower speeds.


### SpeechNote

https://flathub.org/de/apps/net.mkiol.SpeechNote

https://www.reddit.com/r/FastWriting/comments/1r71syo/shorthand_practice_tool_lets_you_read_word_for/

- Free.
- Linux.
- Calibration is by silence between words, not wpm.
- Reddit conversation has advice on making it sound good at lower speeds.

### kilianjn.github.io/stenotation

- Free.
- 10-200wpm.
- Variety of settings and voices.
- Program made using AI.
- Skips some words in some cases. See Reddit thread for report and reply.
- Can download mp3.
- Can select text on screen and read just that bit.

Updated 2026-12-04. Last dev comment on Reddit Nov 2026. https://www.reddit.com/r/shorthand/comments/1y345b2/shorthand_dictation_program/




### https://chromewebstore.google.com/detail/the-read-time-speed-readi/hieogbibhnhplofpndgbfficihlgahfa

todo: Summarize features

https://www.reddit.com/r/FastWriting/comments/1r71syo/shorthand_practice_tool_lets_you_read_word_for/


### https://flathub.org/de/apps/net.mkiol.SpeechNote

todo: Summarize features

https://www.reddit.com/r/FastWriting/comments/1r71syo/shorthand_practice_tool_lets_you_read_word_for/



### Record Your Own and Use Software adjust Speed

- Record your own voice at a known speed. The math is easiest at 100wpm, but dictation is easier at 60wpm. Many shorthand books mark each group of 20 words,and have tables for how many seconds per group for each speed.
- Open the file with a program such as AudaCity, VLC, or YouTube.
- todo add links to the programs
- Do a bit of math and adjust playback speed.

`Target WPM = (Recorded WPM) x (Playback Speed in %) / 100`

### qwertysteno.com

- Inactive as of late 2026.
- 40wpm and higher. 
- Free account let you upload text files.

Updated 2026-12-04

### Choosing Speed {#speed-choice}

Todo: move this to another page; it will be referred to often

Most of your practice should be slow enough for 98% accuracy, but fast enough to force you to pay attention. Vary between those speeds.

Each speed teaches you an important part of the skill, but also allows for bad habits.

Too fast will encourage you to use incorrect outlines. It also gives you practice in building outlines on the fly, and shows you problem areas better than slower dictation. Be sure to redo it at a speed you can be accurate, to cancel any bad habits from the faster dictation. Read your notes carefully. Often a take that feels correct has mistakes. Read it again a few days later.

Too slow will allow you to think instead of write from muscle memory, and not teach you to write quickly. On the plus side, it lets you work on penmanship and prevents excuses for not writing correctly.

When you double the length, expect speed to drop by 10wpm.

Some passages are harder. Build them to a reasonable speed, and move on. Some are easier. Build them to a higher speed.

Do not skip words (except where the theory says to, eg in phrases). Before each dictation, decide whether you are practicing accuracy or "real world." Both are necessary. In real world dictation, where you have one chance, you need to get down enough to read it later, and not worry about whether it's correct. If you do this too often, though, you'll learn the incorrect outlines. Most of your dictation should be slow enough for the first option. Save the second for dictations you know are at your limit, and only after you know all the theory well enough to have a good chance at writing new words correctly.

New material will be slower than practiced material.

Only use material from the textbook until the textbook says it's safe to use other material. That will avoid confusion and practicing wrong outlines. Practice does not make perfect -- it makes permanent!

At first, start each passage by reading the shorthand, then copying it, then building speed to your current best.

The next stage is slow dictation, checking it very carefully against the text, then building speed. The first dictation is to test your memory, not to build speed.

If your text previews words, practice those before dictation. Trust the author!

The next stage is starting with dictation that forces you to pay attention, but doesn't stress you too much. As before, check carefully, then build speed.

The final stage is starting with dictation at your top "cold" speed. Proofread it carefully, then drop speed a bit and take it accurately, then build it to above your target speed.

At first, all your dictation will be with the first sequence. You are training your hand. Gradually add a few of the second sequence, alternating between that and the first. When that is comfortable, add the next  to the mix, then the final (by which time you can probably stop the earlier ones).





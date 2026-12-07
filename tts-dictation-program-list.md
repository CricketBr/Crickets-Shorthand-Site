---
layout: default
title: CSW Dictation Program List
rev: 2026-12-06, WIP, formal tracking not started
---

# Dictation Program List

Send all comments and additions to the Contacts listed in the menu or site map.

### Table of Contents
{: .no_toc}

* toc
{:toc}

### General Notes

They all sound terrible at slow speeds, but some are better than others. Speech can be slowed by extending each sound, or by adding or increasing gaps. When we speak, we rarely leave gaps between words, and sounds are influenced by the sounds on either sides. Computers don't do that easily. Some words are hard to understand at slow speeds -- but if you're writing slowly enough for that to be a problem, you will be repeating the same passage several times.

All screen readers sound decent between 100 and 200wpm, which is what most non-shorthand listeners expect.

Some are just interfaces to software that's often part of the browser or operating system. I've tried to show that, but sometimes it's hard to detect.

All programs work in English. Some may work in other languages but not be marked as such.

See [below](#speed-choice) for notes on choosing a speed.

Todo : can it work fully offline? for privacy reasons


### A Note on Calibration

Authors disagree on how to count words. Pitman uses 1 word = 1 word. Gregg uses 1.4 syllables per word. Long words with brief forms are easier than short words, but long words without brief forms are harder. A court reporter will have different brief forms than newspaper reporter. Early exercises with limited vocabulary are harder than later exercises that have common phrases.

Some voices are faster than others, but the program might not adjust the stated speed for that.

Unless you are preparing for an exam, or comparing speeds with others, it doesn't matter. You are only comparing against yourself.

Most examiners share copies of previous exams. Use them! Aim to be 20wpm faster than the exam. You will write slower under stress.

### Natural Reader
[www.naturalreaders.com/online]()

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
[portableapps.com/apps/accessibility/balabolka-portable]()

- Free.
- As low as 60wpm. Lower is too distorted.
- Uses TTS already on your computer.
- Rate set by SAPI instructions (vaguely similar to xml) 

#### From Discord User

To get slow WPM on TTS software like JAWS, NVDA, or Balabolka that is SAPI 5 compatible, use SAPI 5 XML or SSML tags. This can be used to simulate staccato speech or avoid getting the drunk slurred speech effect, for a more natural flow.

Using Find & Replace, replace every (space) with {% raw %} <code> {{Pause=M}} </code> {% endraw %} or `<silence msec="M"/>` where M is the length of pause in milliseconds.

Check whatever works in your current TTS program/engine - some programs or TTS engines only support one and not the other.

IIRC the length of a typical pause at 40-60 WPM is around 500-700ms, so that should be a good starting point.
Run the text text prepared like this, and adjust the pauses by find & replacing =M with =NEW (or ="M" with ="NEW" - you get the idea).

If you want to have more control, you can instead replace (two spaces) with the Pause tag surrounded by spaces, and leave only one space between words you want to keep together. (Or use hyphens, they might work too depending on your TTS engine.)

The SAPI 5 specification has many other different tags for other situations - like placing emphasis on a word, spelling out an abbreviation, changing pronunciation, altering volume and pitch, switching to a different voice to simulate conversations, and more. You can check it out over here:
[https://learn.microsoft.com/en-us/previous-versions/windows/desktop/ms717077(v=vs.85)]()

#### From Another Discord User
I found a solution in the program Balabolka: I put periods after each word and adjusted the number of pauses between sentences and played it at normal speed. This slows it down and doesn’t have dragged out words.

### Dictation Flow
[www.dictationflow.com]()

- Free. Browser-based.
- 15-150wpm claimed.
- Copy text to the screen or upload file (including some PDFs and images). No saving text to the site.
- Site has advice on speedbuilding.
- Appears to be an interface for TTS that come with the computer or phone.

Todo: all, notes in Discord, maybe Reddit

advice for speed ranges


### The Read Time
[https://chromewebstore.google.com/detail/hieogbibhnhplofpndgbfficihlgahfa?utm_source=item-share-cb]()

[https://www.reddit.com/r/FastWriting/comments/1r71syo/shorthand_practice_tool_lets_you_read_word_for/]()

- Free Chrome extension. 
- Once installed you can mark text, right click and use it for your shorthand practice.
- Reddit conversation has advice on making it sound good at lower speeds.


### SpeechNote

[https://flathub.org/de/apps/net.mkiol.SpeechNote]()

[https://www.reddit.com/r/FastWriting/comments/1r71syo/shorthand_practice_tool_lets_you_read_word_for/]()

- Free.
- Linux.
- Calibration is by silence between words, not wpm.
- Reddit conversation has advice on making it sound good at lower speeds.

### Stenotation

[kilianjn.github.io/stenotation]()
[https://apps.apple.com/app/stenotation/id6449030118]()

[https://www.reddit.com/r/shorthand/comments/1y345b2/shorthand_dictation_program/]()
[https://www.reddit.com/r/shorthand/comments/13exuye/my_shorthand_dictation_app_stenotation_now/]()

- Free.
- 10-200wpm claimed.
- Variety of settings and voices.
- Skips some words in some cases. May sound a bit "jumpy." See Reddit threads for report and reply. Dev is working on it.
- Can download mp3.
- Can select text on screen and read just that bit.

Updated 2026-12-04.

### The Read Time
[https://chromewebstore.google.com/detail/the-read-time-speed-readi/hieogbibhnhplofpndgbfficihlgahfa]()\
[https://www.reddit.com/r/FastWriting/comments/1r71syo/shorthand_practice_tool_lets_you_read_word_for/]()

todo: Summarize features



### SpeechNote
[https://flathub.org/de/apps/net.mkiol.SpeechNote]()\
[https://www.reddit.com/r/FastWriting/comments/1r71syo/shorthand_practice_tool_lets_you_read_word_for/]()

todo: Summarize features

### Record Your Own and Use Software To Adjust Speed

- Record your own voice at a known speed and save as an MP3. The math is easiest at 100wpm, but dictation is easier at 60wpm. Many shorthand books mark each group of 20 words, and have tables for how many seconds per group for each speed.
- Open the file with a program such as [Audacity](https://www.audacityteam.org/), [VLC - website](https://www.videolan.org/vlc/download-windows.html), [VLC - Windows store](https://apps.microsoft.com/detail/xpdm1zw6815mqm), or [YouTube](youtube.com).
    - Audacity lets you record and play back, saving in its internal format or as MP3.
- Do a bit of math and adjust playback speed.

`Target WPM = (Recorded WPM) x (Playback Speed in %) / 100%`
Rearranged:
`Playback Speed in % = (Target WPM) / (Recorded WPM) x 100%`

### Cepstral

- Last checked many, many years ago.
- It had an option to download the speech engine and be entirely offline.
- Low speeds were only achievable by adding code to the text, as for Balabolka.
- It had the option of saving the results as mp3 files.
- It may have changed a lot since then.

### Qwertysteno

[qwertysteno.com]()

- Inactive as of late 2026.
- 40wpm and higher. Slowest sounded decent.
- Free account let you upload text files.

Updated 2026-12-04

### Choosing Speed {#speed-choice}

Todo: move this to another page; it will be referred to often.

Write as neatly as you can at the current speed. Do not be careless at any speed.

The goal is legible. Does it follow the theory? Can someone else read it? Many systems are fairly flexible, as long as you know the points that aren't flexible. Eg Gregg lines don't have to be exactly 2,4,6mm, but it has to be clear if a line is short, medium or long.

Always proof-read. Often you will find mistakes you did not see during dictation.

Most modern textbooks have recordings of the early passages at 40, 50, and 60wpm. Copy it once from the text, then take at 40 until you can do it almost perfectly, then at 50, and maybe even 60. Some stay at those speeds for all the theory. Others do half the theory at those speeds, then increase to 50,60,70, and finish the theory at 60,70,80.

You will be a few words behind the speaker. This distance will change, as some words are faster to write than others. If you get more than 5-10 words behind, the bad outline was probably several words before you noticed the problem.

If 40 is too fast, then you don't know the material well enough for dictation. Copy the passage and practice problem words, then try dictation again. If you cannot build it to at least 50wpm, or the middle recording, try it again slowly, but also try the faster speed. Often the faster speed highlights problems, and "kicks your hand into a higher gear."

Very important: If you attempt a faster dictation, follow it with a speed you can manage.

Most of your practice should be slow enough for 98% accuracy, but fast enough to force you to pay attention. Vary between those speeds.

Each speed teaches you an important part of the skill, but also allows for bad habits.

Too fast will encourage you to use incorrect outlines. It also gives you practice in building outlines on the fly, and shows you problem areas better than slower dictation. Be sure to redo it at a speed you can be accurate, to cancel any bad habits from the faster dictation. Read your notes carefully. Often a take that feels correct has mistakes. Read it again a few days later.

Too slow will allow you to think instead of write from muscle memory, and not teach you to write quickly. On the plus side, it lets you work on penmanship and prevents excuses for not writing correctly.

When you double the length, expect speed to drop by 10wpm.

Some passages are harder. Build them to a reasonable speed, and move on. Some are easier. Build them to a higher speed.

Do not skip words (except where the theory says to, eg in phrases). Before each dictation, decide whether you are practicing accuracy or "real world." Both are necessary. In real world dictation, where you have one chance, you need to get down enough to read it later, and not worry about whether it's correct. If you do this too often, though, you'll learn the incorrect outlines. Most of your dictation should be slow enough for the first option. Save the second for dictations you know are at your limit, and only after you know all the theory well enough to have a good chance at writing new words correctly.

New material will be slower than practiced material.

Only use material from the textbook until the textbook says it's safe to use other material. That will avoid confusion and practicing wrong outlines. Practice does not make perfect -- it makes permanent!

At first, start each passage by reading the shorthand, then copying it, then building speed to your current best, or the textbook's recommendation, or the second-fastest recording from the textbook.

The next stage is slow dictation, checking it very carefully against the text, then building speed. The first dictation is to test your memory, not to build speed.

If your text previews words, practice those before dictation. Trust the author!

The next stage is starting with dictation that forces you to pay attention, but doesn't stress you too much. As before, check carefully, then build speed.

The final stage is starting with dictation at your top "cold" speed. Proofread it carefully, then drop speed a bit and take it accurately, then build it to above your target speed.

At first, all your dictation will be with the first sequence. You are training your hand. Gradually add a few of the second sequence, alternating between that and the first. When that is comfortable, add the next  to the mix, then the final (by which time you can probably stop the earlier ones).





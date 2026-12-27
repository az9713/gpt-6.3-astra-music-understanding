# What GPT-6.3 Astra can do with music

A plain-language guide to Sihun Lee's video **[Did GPT-6.3 Astra just make music AI research obsolete?](https://www.youtube.com/watch?v=A5dqJqYgR70)** ([@sstepoutside](https://www.youtube.com/@sstepoutside), 25 December 2026, 17 minutes).

**Read it as a web page: https://az9713.github.io/gpt-6.3-astra-music-understanding/**

You need no knowledge of music. The page starts from the first line of "Twinkle, Twinkle, Little Star" and builds up from there.

## The video

Sihun Lee is a PhD student in Seoul who builds AI that works with music. When OpenAI released GPT-6.3 Astra, which can take in sound directly, Lee's team gave it seven music jobs:

| Job | What Astra had to do |
|---|---|
| 1. Classical | Write out what each of six players does in a live concert |
| 2. Electronic | Rebuild a finished song, including its invented sounds |
| 3. Jazz | Write out a five-piece band, including the parts made up on the spot |
| 4. Korean traditional | Capture the slides and wobbles of a bamboo flute |
| 5. Rock | Boil a full song down to one page of tune, words and chords |
| 6. Composing | Rewrite the Korean national anthem in the style of Schubert |
| 7. Performing | Turn sheet music into playing that sounds human |

![Astra's written-out version of the six-player piece](https://az9713.github.io/gpt-6.3-astra-music-understanding/images/fugue-score.jpg)

## How Astra does it

1. **Get a rough first guess** from three free AI models that it downloaded by itself:
   - [YourMT3](https://github.com/mimbres/YourMT3) listens to a recording and lists the notes each instrument played.
   - [Demucs](https://github.com/adefossez/demucs) un-mixes a recording into separate tracks, such as drums, bass and singing.
   - [CREPE](https://github.com/marl/crepe) follows one voice or instrument and measures how high or low it is.
2. **Turn the guess back into sound.**
3. **Listen to both** and look for differences.
4. **Fix and repeat** until the two sound close enough.

![The three models as named in the video](https://az9713.github.io/gpt-6.3-astra-music-understanding/images/helper-models.jpg)

## Also on the page

- What each job tests, what came out, Lee's verdict, and what the video leaves out
- A key to the signs in the Korean flute music
- Astra's own work notes, word for word, with a plain version beside them
- Accuracy tests by others, and a fact check of the video's claims
- A starter prompt and a small Python script to test a result yourself

The page is one self-contained file, `index.html`. Notes and highlights you add to it stay in your own browser.

## Credit

The video, its results and the screenshots belong to Sihun Lee and the musicians and rights holders shown. Please [watch the original](https://www.youtube.com/watch?v=A5dqJqYgR70). This guide is an independent summary, written with the help of Claude (Anthropic), and is not affiliated with Sihun Lee or OpenAI. It works from the video's captions and frames; judgements of how the music sounds are Lee's.

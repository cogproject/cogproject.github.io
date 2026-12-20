---
title: Experiments
ref: experiments
permalink: /en/experiments/
---
# Experiments

Experiments, newest first. Not limited to voice AI.

## Idobata Kaigi (Chit-chat) {#idobata}
A series in which three voice AIs — Haru, GPT-Live and Gemini Live — talk for five minutes on a topic given by a host. Overlaps and silences are visible in the waveform videos.

**Result:** Some episodes reach a conclusion in five minutes; others run out of time undecided (#1), or wrap up and say goodbye far too early (the special episode).

→ [Episodes on cogproject.jp (Japanese, some with English subtitles)](https://cogproject.jp/category/idobata/) · [YouTube](https://www.youtube.com/@kazu-cogproject)

## Backchannels and timing (Dec 2026) {#backchannel}
We spoke to the three AIs with a synthetic voice and measured how often and how quickly they gave backchannel responses.

**Result:** Haru gave about 12 backchannels per minute and GPT-Live about 10. Gemini Live, measured for reference (a model optimized mainly for English, tried in Japanese), gave about 4.

## Separating speakers (Dec 2026) {#separation}
Using the Sortformer diarization model to find out who spoke when in overlapping conversation.

**Result:** "Who spoke when" was mostly recovered (about 19% error on average), but 70% of backchannels that overlapped someone else's speech were assigned to the wrong speaker.

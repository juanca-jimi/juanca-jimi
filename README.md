## Hi, I'm Juanca

Software engineer at AWS by day. Evenings and weekends I build my own mobile apps — the old-fashioned kind you pay for once and then own. USMC veteran. Seattle.

Most of that work happens in private repos, so instead of pointing at a contribution graph, here's the thing itself:

<img align="right" src="https://juanca-jimi.github.io/metronome/assets/screenshot.png" width="200" alt="Metronome on iPhone, showing the tempo dial, time signature, and beat indicators">

### Metronome: Rhythm Practice

**[App Store](https://apps.apple.com/app/id6762501243)** · [Website](https://juanca-jimi.github.io/metronome/)

A metronome sounds like a weekend project, until you try to build one that doesn't drift. This one schedules every beat against the audio hardware's sample clock instead of timers, and the UI talks to the audio thread through a lock-free queue — nothing blocks, nothing allocates on the render path. The click lands exactly where it should.

Around that engine is the practice partner I actually wanted:

- Tempo ramps that raise the speed gradually while you play
- Mute training: the click drops out for a stretch, and you find out whether you were keeping time or just following along
- Subdivision training, setlists, and a practice log
- An Apple Watch app, widgets, Siri shortcuts, and Ableton Link sync
- Translated into 40+ languages

$3.99 once. No subscription, no account, no ads, no analytics. It's a metronome — it has no business knowing anything about you.

An Android version (Kotlin and Compose, C++ audio engine, same timing rules) is well underway.

<br clear="right">

### Say hello

Happy to talk mobile, audio, or going indie: [LinkedIn](https://www.linkedin.com/in/juanca-jimi) · jimenez37jc@gmail.com

Title:  Pitch Helix
date: 2026-11-26
Slug: pitch-helix
Category: Blog
Tags:  music, visualization
Authors: Kyle Cranmer
Summary: A browser-based music visualizer that wraps a song's spectrogram around a pitch helix.

Recently I was listening to some music and thinking about how to visualize it. I had an idea for the Pitch Helix. It takes a song's spectrogram and wraps it around a cylinder. Going once around the cylinder is one octave, so every C lines up with every other C. Height is the octave, and loudness pushes the surface outward. I learned along the way that this representation is called [Shepard pitch helix](https://en.wikipedia.org/wiki/Pitch_class#Pitch_helix). This way of thinking is related to the [Shepard tone](https://en.wikipedia.org/wiki/Shepard_tone), which gained some popularity from the movie Dunkirk and was used again in Christopher Nolan's 2026 film The Odyssey. Apparently, it's also underlying the tradmark [THX](https://en.wikipedia.org/wiki/Deep_Note) "Deep Note" sound. 

I asked claude to create the music visualizer that runs in your browser. Drop an audio file onto the frame below, or open the panel to use your microphone, another browser tab's audio, or one of the reference signals. Everything runs on your machine, and nothing is uploaded. The code is on [GitHub](https://github.com/cranmer/music-visualization), and the full-page version is [here](https://theoryandpractice.org/music-visualization/).

<iframe
  src="https://theoryandpractice.org/music-visualization/"
  title="Pitch Helix music visualizer"
  allow="microphone; display-capture; autoplay; fullscreen"
  allowfullscreen
  style="width: 100%; aspect-ratio: 16 / 10; min-height: 420px; border: 1px solid #ccc; border-radius: 8px; background: #0b0d12; display: block;"
></iframe>

---
title: "Synchronizing music with UI"
date: 2026-12-05
draft: false
categories: []
banner: "/images/shualz8324.png"
---

In this project, chords play on the background. The game reads an arpeggio from a .midi file synchronized with music. Each star represents a note within that arpeggio. The stars can change color, which plays different notes. That way, music changes dynamically along with the stars. The idea was that stars represent the state of the world, like a "world constellation". Based on player's actions, the constellation changes. 

<video width="100%" controls>
  <source src="/videos/gj9fXcrlCd.webm" type="video/webm">
  Your browser does not support the video tag.
</video>

Here's a small peek at how the function that processes the notes (written in Godot 4.6 GDScript):

![](/images/sheywapa734s.png)
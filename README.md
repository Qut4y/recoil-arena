<p align="center"><img src="images/banner.png" width="820" alt="Recoil Arena: coming to Steam on Windows and Mac"></p>

<p align="center"><b>A 2D arena shooter where shooting is the only way to move.</b><br>
A solo project by Mehmet Kutay Tekoğlu. Coming soon to Steam for Windows and Mac.</p>

<p align="center"><a href="README.tr.md">Türkçe</a> &nbsp; <a href="docs/design-notes.md">Design notes</a> &nbsp; <a href="docs/versions.md">Versions</a> &nbsp; <a href="https://youtu.be/Z64uXii8OE8">60-second video</a></p>

<p align="center"><img src="images/gameplay.webp" width="720" alt="Gameplay: an orange ball flies around the arena, pushed by its own shots"></p>

## The idea

You cannot walk. Every shot pushes Rico, the orange ball, the other way. You attack, escape and stay in the air with the same button, so before every shot you have to ask: if I shoot there, where will I go?

- **A miss costs nothing.** In this game an empty shot is how you jump, so there is no ammo and no penalty for missing.
- **The gun has a temper.** Shoot too much and the barrel locks. Kill something just before it locks and you score more.
- **Stay up, score up.** The longer you fly without resting on a wall, the bigger your multiplier.

## The arenas

The arena changes every few waves. Each zone has its own look, sound and life in the background.

| | |
|---|---|
| ![Deep Sea](images/arenas/deep-sea.jpg)<br>Deep Sea | ![Dusk](images/arenas/dusk.jpg)<br>Dusk |
| ![Ember](images/arenas/ember.jpg)<br>Ember | ![Forest](images/arenas/forest.jpg)<br>Forest |
| ![Glacier](images/arenas/glacier.jpg)<br>Glacier | ![Desert](images/arenas/desert.jpg)<br>Desert |

## What went wrong, and what I changed

Most of the good decisions in this game came after a bad one. Three of them:

<img src="images/aim-line.jpg" width="560" alt="A dashed aim line from Rico to an enemy with a ring around it">

**Players could not tell where the bullet would go.** First I added an arrow that showed where Rico would be pushed. It did not work. They wanted to see the path of the bullet, so the arrow became an aim line that fades after wave 5.

<img src="images/clear-path.jpg" width="560" alt="The area around Rico and along his flight path is kept free of new enemies">

**Enemies seemed to appear right next to you.** The game was choosing a place far from the player, but you fly backwards when you shoot and arrive there yourself. Now it also keeps the path you are about to fly clear.

<img src="images/moment-of-death.jpg" width="560" alt="The arena is dark. Only Rico and the enemy that hit him are bright, with its name above">

**I died and did not know why.** Now the arena goes dark for a moment and only Rico and the enemy that hit him stay bright.

The full stories, four more, and the plan of the first five waves are in the [design notes](docs/design-notes.md).

## Working on it

<img src="docs/calendar.svg" width="640" alt="Calendar of days with saved changes, August to December 2026">

The project started on 1 August 2026 as a single bouncing ball. Each square is a day, a stronger colour means more saved changes. The work itself is in a private repository until release: every change is saved with what changed and why, and each test version gets its own list of [what is new](docs/versions.md).

## Status

- Version 0.9, in testing. The Steam page is next.
- Turkish and English are ready. More languages are coming soon.
- Mouse or controller, colour-blind modes.

**Want to try it?** Write to tekgames.destek@gmail.com and tell me if you use Windows or Mac. I will send you the latest test version.

## About me

I am **Mehmet Kutay Tekoğlu**, a game designer in Istanbul and a final-year Digital Game Design student at Doğuş University. On this project I do all of the design: rules, balance, enemies, arenas, interface and playtests. I am looking for an internship at a game studio.

[LinkedIn](https://www.linkedin.com/in/kutaytekoglu/)

<sub>© 2026 Mehmet Kutay Tekoğlu. All rights reserved. This page presents the game; its name, art, sounds and texts may not be reused without permission. Source code and unreleased content stay private.</sub>

# Recoil Arena: design notes

By Mehmet Kutay Tekoğlu. [Türkçe](tasarim-notlari.md)

## Six questions for every new idea

They are written in the second section of my design document. If an idea fails one of them, I change it or drop it.

| Rule | What it means | The question I ask |
|---|---|---|
| Shooting = moving | No WASD, arrow keys, jump or dash. On a gamepad the sticks only aim. | Can the player change position without shooting? If yes, it is wrong. |
| Missing costs nothing | No ammo count. A miss does not lower the score, break the combo or add extra heat. | Would the player be harmed if they shot only to move? If yes, it is wrong. |
| No unfair deaths | No attack from off screen, without warning or without a way out. | Can the player say why they died? |
| Unwanted behaviour is not pushed away with punishment | Waiting on the floor does no damage; staying in the air gives a multiplier. | Does the rule push the player or pull them? |
| Do not show what has not been seen | An enemy, boss or event the player has not met does not appear in menus or text. | Does this screen give away a surprise? |
| Colour and sound never carry information alone | Every piece of information can also be read from shape, movement or text. | Would someone with the sound off, who cannot see the colours, understand it? |

## Where it went wrong, and what I changed

### Players could not tell where the bullet would go

People who tried the game for the first time shot at random. They did not believe the bullet would reach the enemy.

First I added an arrow that showed where Rico would be pushed. I tried it for a day and it did not work. What they wanted to see was the path of the bullet.

I removed the arrow and tried four kinds of aim line side by side. The one I kept stops at the first enemy it meets and puts a ring around it. It fades after wave 5, so nobody learns to depend on it. You can turn it back on in the settings.

In the next test one player wrote that they missed the line after wave 5, but that their hands had got used to it.

<img src="../images/aim-line.jpg" width="640" alt="The aim line in wave 3.">

*The aim line in wave 3.*

What I learned: before I add help, I ask what exactly the player cannot see.

### Enemies seemed to appear right next to you

A tester told me that some deaths felt unfair, because the enemy showed up beside them.

The game was already choosing a place far from the player. But in this game you never stand still. You shoot, you fly backwards, and you arrive at that place yourself.

Now the game also looks at where Rico will fly in the next moment and keeps that path clear. I did not make the enemies weaker. I only changed where they come from.

<img src="../images/clear-path.jpg" width="640" alt="The bright area is where no enemy can appear: around Rico and along the path ahead.">

*The bright area is where no enemy can appear: around Rico and along the path ahead.*

What I learned: in this game I have to test every rule on a player who is moving, not on one who stands still.

### I died and did not know why

This one I found myself. Sometimes I died and could not say what had touched me. If the designer cannot see it, a new player has no chance.

First I put a thin ring around the enemy that hit me. It did not explain anything.

Now the arena goes dark for a moment. Only Rico and the enemy that hit you stay bright, with its name above it. The score table waits, so you can look before you press retry.

<img src="../images/moment-of-death.jpg" width="640" alt="The moment of death. The name is the only text on the screen.">

*The moment of death. The name is the only text on the screen.*

What I learned: when a small mark is not enough, turning everything else down works better than making the mark bigger.

### The start was slow, and adding enemies did not help

The first waves felt empty. I put four enemies in wave 1 instead of one. A day later I looked at it again and it was too much for a new player.

The problem was the waiting between waves. I put the numbers back and made the breaks shorter. Since then, one more enemy per wave has been a rule I do not touch.

### Late waves hurt my ears

After long runs I was tired of the sound. Before touching the volume, I measured it. A late wave was almost as loud as an early one. The hit sound was playing twice as often.

What tired me was the repetition. In crowded waves the repeated sounds now get softer and the important ones stay clear.

### A hundred things in five minutes

As the game grew, so did the hints. In one of my own test runs I saw that a new player gets far too many messages in the first minutes, some of them in the middle of a fight. So I spread them out over the waves.

My rule now: a wave teaches one new thing at most, and the rest waits for the next wave. The rule is in the next test version, and that is when I will try it with new players.

### "The flow is always the same"

I presented the game at university. My instructor liked the core loop but said it always felt the same. I played it again and I was bored too.

So I added zones that change every few waves, characters with eyes, and special waves that bend one rule for a short time. A strong mechanic was not enough for a long run. Something around it had to change.

## The first five waves, in order

A wave teaches one new thing at most. This is what arrives in the first five waves of the game, and why it is there.

| | What arrives | Why there |
|---|---|---|
| Before wave 1 | The how-to-play card: move by shooting, stay in the air, watch the heat. | On the first launch the player goes straight into the game. |
| Wave 1 | The first enemy, the Seeker, and the aim line. | The Seeker only asks you to aim and to move. The line shows where the bullet will go. |
| Wave 2 | One hint: the longer you stay in the air, the bigger the wave bonus. No new enemy. | I kept it out of wave 1 so that it does not clash with the first messages. |
| Wave 3 | Nothing new. | You play with what you have learned. |
| Wave 4 | Same rules, a new formation: the enemies come from one wall, the one far from Rico. | A wave that teaches nothing should still feel different. From the far wall you can see them coming. |
| Wave 5 | When the wave ends, the aim line turns off and the game says you are ready. | The line is there for learning. It should not stay. |

This is the game as it is today. It ships with the next test version.

## What I will test next

New players and the first five minutes. The one-new-thing-per-wave rule ships with the next test version, and I will watch new players play with it.

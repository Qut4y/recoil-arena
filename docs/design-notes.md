# Recoil Arena: design notes

By Mehmet Kutay Tekoğlu. [Türkçe](tasarim-notlari.md)

## Five rules

Every new idea has to fit these. If it does not, I change it or drop it.

| Rule | What it means | Why |
|---|---|---|
| Shooting is movement | There is no walk, jump or dash key. | If you could move without shooting, the main question of the game would disappear. |
| A miss costs nothing | A miss does not lower the score or break the combo. | An empty shot is a jump. Punishing it would punish moving. |
| No unfair death | Nothing hits you from off screen or without a warning. | You should be able to say why you died. |
| One more run | The end of a run shows what you were close to. | Losing should make you want the next try. |
| Nothing arrives untaught | A new enemy comes alone first, with a short card. | Learning in the middle of a crowd is not learning. |

## Where it went wrong, and what I changed

### Players could not tell where the bullet would go

People who tried the game for the first time shot at random. They did not believe the bullet would reach the enemy.

I thought the recoil was the confusing part, so I drew an arrow that showed where Rico would be pushed. It was the wrong answer to the wrong question. They wanted to see the path of the bullet.

I removed the arrow and tried four kinds of aim line side by side. The one I kept stops at the first enemy it meets and puts a ring around it. It turns off after wave 5, so nobody learns to depend on it.

<img src="../images/aim-line.jpg" width="640" alt="The aim line in wave 3.">

*The aim line in wave 3.*

### Enemies seemed to appear right next to you

A tester told me that some deaths felt unfair, because the enemy showed up beside them.

The game was already choosing a place far from the player. But in this game you never stand still. You shoot, you fly backwards, and you arrive at that place yourself.

Now the game also looks at where Rico will fly in the next moment and keeps that path clear. I did not make the enemies weaker. I only changed where they come from.

<img src="../images/clear-path.jpg" width="640" alt="The bright area is where no enemy can appear: around Rico and along the path ahead.">

*The bright area is where no enemy can appear: around Rico and along the path ahead.*

### I died and did not know why

This one I found myself. Sometimes I died and could not say what had touched me. If the designer cannot see it, a new player has no chance.

First I put a thin ring around the enemy that hit me. It did not explain anything.

Now the arena goes dark for a moment. Only Rico and the enemy that hit you stay bright, with its name above it. The score table waits, so you can look before you press retry.

<img src="../images/moment-of-death.jpg" width="640" alt="The moment of death. The name is the only text on the screen.">

*The moment of death. The name is the only text on the screen.*

### The start was slow, so I added enemies

The first waves felt empty. I put four enemies in wave 1 instead of one. A day later I looked at it again and it was too much for a new player.

The problem was the waiting between waves. I put the numbers back and made the breaks shorter. Since then, one more enemy per wave is a rule I do not touch.

### Late waves hurt my ears

After long runs I was tired of the sound. Before touching the volume, I measured it. A late wave was almost as loud as an early one. The hit sound was playing twice as often.

So loudness was not the problem, repetition was. In crowded waves the repeated sounds now get softer and the important ones stay clear.

### A hundred things in five minutes

As the game grew, so did the hints. In one of my own test runs I saw that a new player gets far too many messages in the first minutes, some of them in the middle of a fight.

Now a wave can teach one new thing at most, and the rest waits. I have not tested this with new players yet. That is my next test.

### "The flow is always the same"

I presented the game at university. My teacher liked the main loop but said it always felt the same. I played it again and I was bored too.

So I added zones that change every few waves, characters with eyes, and special waves that bend one rule for a short time. A strong mechanic was not enough for a long run. Something around it had to change.

## What I will test next

New players and the first five minutes. I changed how much the game teaches at once, but so far I have only tested it myself.

# PicoOrb

An arcade game of one-on-one boss duels, coming soon to iOS and Android. I built it with Flutter, Flame and Supabase.

<p>
<img src="images/picoorb-duel.jpg" width="270" alt="A duel in PicoOrb: orbs to tap, a bomb to avoid, and the boss at the top of the screen">
<img src="images/picoorb-bosses.jpg" width="270" alt="The list of season 1 bosses, each with three levels of difficulty">
<img src="images/picoorb-golden.jpg" width="270" alt="A golden orb, which heals Pico, with bombs around it">
</p>

## How I built it

- **The difficulty adapts to each player.** The rules are plain Dart and do not depend on the game engine, so they can be tested without opening a screen.
- **One test plays 500 full duels.** Four types of simulated players face the seven bosses. The test fails if the duels run too short or too long, or if they are unfair.
- **The server checks the scores.** It rejects a score that could not have happened in the time played.

[Back to my profile](https://github.com/gitcarlosandrade)

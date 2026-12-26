# Lantern Solitaire

A card puzzle about relighting villages, in development. In Portuguese it is called Paciência das Lanternas. I am building it with Flutter and Flame.

<p>
<img src="images/lantern-level.jpg" width="270" alt="A level of Lantern Solitaire: cards stacked over a village at night, with one card on the lantern">
<img src="images/lantern-mist.jpg" width="270" alt="A level with a card hidden by mist">
<img src="images/lantern-stars.jpg" width="270" alt="A level with star cards, which match any other card">
</p>

## How I built it

- **Every level can be won.** A solver finds a winning solution for each of the 120 levels, and that solution ships with the level.
- **The tests replay every solution.** The solver is written in Python and the game in Dart. A test plays the 120 solutions in the game and compares the results of the two.
- **The difficulty is measured.** A simulated casual player plays each level 150 times, and the share of wins shows how hard the level is.

[Back to my profile](https://github.com/gitcarlosandrade)

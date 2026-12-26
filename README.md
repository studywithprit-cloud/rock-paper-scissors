# Rock Paper Scissors

Play a multi-round match against random computer choices and review how each round affected the score.

**HTML · CSS · JavaScript**

## How it works

The page records the player and computer choices, updates the score and checks whether a player has reached a majority.

## Run locally

Run this command from the project folder, then open [rockpaperscissors.html](http://127.0.0.1:8080/rockpaperscissors.html).

```powershell
python -m http.server 8080 --bind 127.0.0.1
```

## What to check

Play a full match. Compare the history with the score, including tied rounds, and start another match to check the reset.

## Scope and limitations

The computer selects moves locally. This is a single-player browser exercise.

## Usage notes

Draws count as attempts and leave both scores unchanged. In a best-of-three match the first player to win twice wins. The history shows the latest 50 attempts. Press R, P or S to play.

## Try the new behavior

Choose a match length and follow the remaining wins for each player. Draws count as rounds but leave the targets unchanged. Reset starts a fresh match.

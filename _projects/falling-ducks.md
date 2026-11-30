---
title: "Falling Ducks Game"
date: 2025-12-05
description: "A click-based arcade game built in Python and Pygame by a team of three for Binghamton's CS 110. It's organized around the Model-View-Controller pattern, with a state machine driving the menu, gameplay, and game-over screens."
tags: [Python, Pygame, MVC, Team Project]
featured: false
repo: https://github.com/acasapulla/falling-ducks
---

## Overview

Falling Ducks was the final project for CS 110 at Binghamton University (Fall 2025). Ducks fall from the sky and the player clicks them to score. Clicking a bomb, or letting a duck hit the ground, costs a life, and the game runs until all three lives are gone.

![Falling Ducks gameplay](/assets/img/falling-ducks-gameplay.png)

## What I Did

Working in a team of three, we:

- **Organized the code with Model-View-Controller.** A single controller owns the game loop. Each sprite type (ducks, bombs, clouds, ground, buttons) lives in its own module.
- **Built a state machine** that moves the game between menu, gameplay, game-over, and exit, with a separate screen loop for each state.
- **Handled clicks and collisions** using Pygame sprite groups. Clicked ducks add to the score, clicked bombs cost a life, and anything that reaches the ground is removed.
- **Randomized spawn position, fall speed, and bomb timing** so no two runs play the same.
- **Sketched the screens on paper first**, then wrote an acceptance test plan covering scoring, lives, buttons, restart, and randomness.

## Results & Takeaways

The result is a complete, replayable game with a working menu, scoring, lives, and restart. The project showed me how much a clear structure helps a team. Splitting responsibilities into separate modules behind one controller made the code easier to divide up, test, and reason about.

<div align="center">

# 🦖 Dino Game NEAT

**Fifteen dinosaurs, fifteen little neural networks, and a lot of cacti.**

A Python clone of the Chrome Dino game where the players are AI agents evolved with NEAT (NeuroEvolution of Augmenting Topologies).

![A dinosaur with a line pointing at the next cacti, above the alive count, generation and game speed](Assets/screenshots/banner_1.png)

</div>

The goal is to evolve agents that jump over cacti on their own, generation after generation.

## Features

- **Watch every attempt live.** Each dinosaur has its own colored box and a line to the cactus, with the number alive, generation, speed and score on screen.
- **A brain with two senses.** Each network reads the dinosaur's height and its distance to the next cactus, then decides whether to jump.
- **The pace picks up.** The game speed goes up every 100 points.
- **Tune the evolution.** Population size and mutation rates live in `config.txt`.

## Install

You need Git and Python 3.10 or later.

```sh
git clone https://github.com/jonathan-is-working/dino-game-neat.git
cd dino-game-neat
python3 -m venv .venv
source .venv/bin/activate
pip install pygame neat-python==0.92
```

Keep NEAT-Python at 0.92: version 2.0 rejects the `config.txt` of this project.

## Run

From the project folder:

```sh
python main.py
```

A window opens and training starts right away, for up to 50 generations. Close the window to stop. Nothing is saved between runs.

## Limits

The fitness score only penalizes a collision and does not reward distance, so a later generation is not guaranteed to play better than an earlier one.

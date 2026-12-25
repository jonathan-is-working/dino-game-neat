<div align="center">

# 🦖 Dino Game NEAT

**Fifteen dinosaurs, fifteen little neural networks, and a lot of cacti.**

A Python clone of the Chrome Dino game where the players are AI agents evolved with NEAT (NeuroEvolution of Augmenting Topologies).

<img src="Assets/demo.gif" width="720" alt="Fifteen dinosaurs of generation 1 jump over cacti, each with its own colored line to the next one; the alive count drops from 15 to 2">

</div>

## Features

- **Watch every attempt live** - each dino has its own color and a line to the cactus.
- **Two senses, one decision** - height and distance to the cactus: jump or not?
- **The pace picks up** - the game gets faster every 100 points.
- **Play with evolution** - change the population size and mutation rates in `config.txt`.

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

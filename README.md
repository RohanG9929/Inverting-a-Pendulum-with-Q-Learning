# Inverting a Pendulum with Q-Learning

Teaches a simulated pendulum to swing up and balance upside down. The motor is too weak to lift it in one push, so it has to learn to swing. It learns by trial and error, without being given the equations of motion.

### [Project page](https://rohang9929.github.io/q-learning-pendulum/)

## Results

**Weaker motor**, control $u \in \{-4,0,4\}$: swings back and forth once, then lifts and balances.

https://user-images.githubusercontent.com/103215628/211213688-8f4e8968-ff2b-4a1c-97df-1cbd8688c732.mp4

**Stronger motor**, control $u \in \{-5,0,5\}$: gets there faster, in a single swing.

https://user-images.githubusercontent.com/103215628/211213710-167d5bf0-6a40-408e-b888-01766fe2215b.mp4

## How it works

- The angle and speed are split into a 50 × 50 grid, with three possible motor commands in each cell.
- The Q-table stores the expected cost of each command. Cost is mostly the distance from upright, plus small penalties for speed and effort.
- It trains for 6,000 episodes, trying a random command 10% of the time.

## Run it

```bash
pip install numpy matplotlib jupyter
jupyter notebook Q_Learning.ipynb
```

The animations also need [ffmpeg](https://ffmpeg.org/). `pendulum.py` is the simulator and `Q_Learning.ipynb` has the training and plots.

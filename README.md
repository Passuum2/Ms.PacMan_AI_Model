# Ms. Pac-Man Reinforcement Learning Agent

## TL;DR
I rebuilt a course baseline into a Deep Q-Network (DQN) agent that learns to play Atari Ms. Pac-Man, then added a reward wrapper to encourage better strategy. After 800 episodes, averaged over 5 runs, the agent with the wrapper scored **1013**, compared with **886** without it and **467** for the course baseline.

Average game score across 5 runs (± standard deviation):

| Episodes | Course baseline (DCQN) | DQN | Rewarded DQN |
|---|---|---|---|
| 200 | 383 ± 106 | 514 ± 27 | 523 ± 44 |
| 400 | 453 ± 105 | 715 ± 94 | 758 ± 35 |
| 600 | 467 ± 43 | 807 ± 65 | 990 ± 101 |
| 800 | 467 ± 74 | 886 ± 83 | 1013 ± 86 |

![Scores over training for DQN, Rewarded DQN and DCQN](results/Graph.png)

*A separate, longer run than the 5-run averages in the table (DCQN stops at 800 episodes).*

## Abstract
This project tests whether changing the feedback an agent receives can help it learn Ms. Pac-Man. I compare three versions: the course baseline (DCQN), my rebuilt DQN, and the same DQN with a custom reward wrapper (Rewarded DQN). Built with PyTorch and Gymnasium.

## My Experience
I started from a course DCQN baseline and rewrote it. Watching the agent play was how I found problems that scores alone did not explain, mainly stalling and running into ghosts.

[Add 2-3 sentences: what was hardest, what surprised you, and what you learned.]

## Design Decisions
| Decision | Why |
|---|---|
| Replay buffer | Lets the agent learn from a mix of past moments, not only the latest ones |
| Target network | Gives the agent a steadier goal to learn toward |
| Huber loss | Limits how strongly one very surprising result can change the agent |
| Gymnasium preprocessing | Simplifies the game screen into a more manageable input |
| Reward wrapper | Responds to the stalling and ghost collisions seen during gameplay |

### The reward wrapper
The game's score tells the agent what earns points, but not much about *how* to play well. The wrapper adjusts the feedback during training.

- [What it rewards, and why]
- [What it penalizes, and why]
- [Anything you tried that did not work]

## Results
- At 800 episodes, Rewarded DQN averaged about 14% higher than DQN, and was ahead in 4 of the 5 runs.
- DQN was slightly ahead at 100 episodes (354 vs. 326).
- Five runs is a small sample, so treat the size of the gap with caution.

### Longer training
![Longer training run](results/Graph.png)


This chart extends DQN and Rewarded DQN to 2000 episodes. It is separate from the 5-run averages above. The two DQN versions trade the lead along the way and finish close: 1324 (Rewarded) vs. 1252 (DQN).

## What I Suspect Needs Improvement
- **More long runs:** repeat the 2000-episode test several times to see whether the wrapper's advantage lasts.
- **Test each reward change separately:** find out which parts of the wrapper actually help.
- **Ghost avoidance and stalling:** measure these directly, such as lives lost and time without progress.
- **Consistency:** scores still vary noticeably between runs.

## Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/Passuum2/REPO_NAME.git
   cd REPO_NAME
   ```
2. Create and activate a virtual environment (Python 3.10 or later):
   ```bash
   python -m venv .venv
   source .venv/bin/activate        # Windows: .venv\Scripts\activate
   ```
3. Install PyTorch (required):
   ```bash
   pip install torch
   ```
   For GPU support, use the command for your system from [pytorch.org](https://pytorch.org/get-started/locally/).
4. Install the remaining dependencies:
   ```bash
   pip install -r requirements.txt
   ```
5. Open the notebook in Jupyter or Google Colab and run all cells.

## License
MIT License. See `LICENSE`.

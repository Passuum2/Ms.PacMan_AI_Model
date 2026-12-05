# Ms. Pac-Man Reinforcement Learning Agent

## What I Suspect Needs Improvement
- **Reward-Wrapper Strategy:** The agent may be exploiting the pellet streak bonus by learning a fixed high-scoring route instead of reacting to the ghosts.
- **More long runs:** repeat the 2000-episode test several times to see whether the wrapper's advantage lasts.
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

## TL;DR
Rebuilt a DCQN baseline from a Udemy course into a DQN agent that learns to play Atari Ms. Pac-Man, then added a reward wrapper to encourage better strategy. After 800 episodes, averaged over 5 seeds, the Rewarded DQN scored 1013, compared with 886 for DQN and 467 for DCQN. That is roughly 11% human-normalized, so there is still plenty of room to improve.

Average game score across 5 runs (± standard deviation):

| Episodes | Course baseline (DCQN) | DQN | Rewarded DQN |
|---|---|---|---|
| 200 | 383 ± 106 | 514 ± 27 | 523 ± 44 |
| 400 | 453 ± 105 | 715 ± 94 | 758 ± 35 |
| 600 | 467 ± 43 | 807 ± 65 | 990 ± 101 |
| 800 | 467 ± 74 | 886 ± 83 | 1013 ± 86 |

![Scores over training for DQN, Rewarded DQN and DCQN](results/Graph.png)

*(DCQN stops at 800 episodes)*

## Abstract
This project tests whether changing the feedback an agent receives can help it learn Ms. Pac-Man. I compare three versions: the course baseline (DCQN), my rebuilt DQN, and the same DQN with a custom reward wrapper (Rewarded DQN). Built with PyTorch and Gymnasium.

## My Experience
I started from a DCQN baseline from a Udemy course and rewrote it as a DQN agent. Watching it play revealed problems that scores alone didn't explain, mainly stalling and running into ghosts. That led me to add a reward wrapper. On a Colab GPU, my DQN ran 2000 episodes in about 10 minutes, while the DCQN baseline took about 30 minutes for 800. I then recorded my findings in an Excel spreadsheet, calculating means and standard deviations for all three models across 5 seeds of 800 episodes each. Comparing my results with the human benchmark put them in perspective: even my best 800-episode agent reached only about 11% human-normalized, which showed me how far it still has to go.

One challenge was restructuring the code to work with a different learning algorithm. Another was learning to think like an agent and anticipate where it might fall short. The biggest surprise was how creative agents can be within a set of rules, often finding strategies I never intended, along with how much better the DQN performed than the baseline.

## Design Decisions
| Decision | Why |
|---|---|
| Replay buffer | Lets the agent learn from a mix of past moments, not only the latest ones |
| Target network | Gives the agent a steadier goal to learn toward |
| Huber loss | Limits how strongly one very surprising result can change the agent |
| Gymnasium preprocessing | Simplifies the game screen into a more manageable input |
| Reward wrapper | Responds to the stalling and ghost collisions seen during gameplay |

### The reward wrapper
**Rewards**
- Pellet streaks, encourages the agent to find and clear connected stretches of pellets
- pellets
- power pellets
- Eating Ghosts
**Penelties**
- Deaths
- Dithers, jittering back and forth without making progress
- Noops, standing by without choosing a move

**What did not work**
- Penalizing reverses, turning around is the agent's main way to escape ghosts, so punishing it worked against survival

## Results
- At 800 episodes, Rewarded DQN averaged about 14% higher than DQN, and was ahead in 4 of the 5 runs.
- DQN was slightly ahead at 100 episodes (354 vs. 326).
- Human benchmark: roughly 11% human-normalized, a rough comparison since my setup differs from published benchmarks.

### Longer training
![Longer training run](results/Graph.png)

This chart extends DQN and Rewarded DQN to 2000 episodes. It is separate from the 5-run averages above. The two DQN versions trade the lead along the way and finish close: 1324 (Rewarded) vs. 1252 (DQN).

## Credit
- [Machine Learning A-Z [2026]: ML, DL, AI with AWS, Python & R](https://www.udemy.com/course/machinelearning/) (Udemy)
- **Human and random benchmark scores:** Badia et al., [Agent57: Outperforming the Atari Human Benchmark](https://arxiv.org/abs/2003.13350) (2020)

## License
MIT License. See `LICENSE`.

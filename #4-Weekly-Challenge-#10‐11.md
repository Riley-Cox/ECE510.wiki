# Challenge 10

I gave ChatGPT the frozen lake algorithm in Python and asked it to identify the largest bottlenecks in the code. After identifying a few large bottlenecks, I then asked it to propose a hardware implementation of the largest bottleneck and create a HDL model for it in SystemVerilog.

ChatGPT then proceeded to create the module and a testbench to verify that the module functions as it should. My experience with ChatGPT and HDL's like verilog, ChatGPT doesn't do a great job on the first pass of a module. It typically takes a few iterations to fix all the issues and get a working module. This module was not any different. To help ChatGPT find the mistakes I would either tell it what the result was or show it a screenshot of the results and the code itself. Eventually, it was able to nail down the issue and was able to generate a working q_table module. I showed ChatGPT the results from the testbench. It told me that the results looked great and asked if I wanted to visualize the outputs with a heatmap. I was intrigued, so that heatmap can be see below. 

![image](https://github.com/user-attachments/assets/38eb044a-cade-48ae-8678-c357b852c1da)

The entire transcript I had with ChatGPT to get to the final iteration can be seen below.

```
User:
can you show me some expected outputs

Assistant:
Sure! Here's an example of what the expected output might look like based on the testbench setup and `q_table` updates.

...

You should observe the following:
1. The `q_table` entries that were visited during the simulation will have non-zero values.
2. The values of `q_table` will change over time as the algorithm learns from rewards and state transitions.
...

User:
q_table[1] = x
# q_table[2] = 2
...

Assistant:
It looks like you're trying to display the expected values for specific entries in `q_table`. If the entries are showing values like `x`, it indicates that there might be issues with the signal assignments or the timing of the updates in your simulation. Let's troubleshoot step by step:

...

User:
q_sa on the first cycle is going to be x

Assistant:
If `q_sa` is `x` on the first cycle, it likely means that the signal is not being initialized properly, or it may not be assigned a value when it's first used. This can happen if the `q_sa` value depends on some logic or signals that are undefined or in an unknown state...

...

User:
lets plot it visually

Assistant:
Thanks for sharing the screenshot — it shows that the `q_table` is now populating with valid numeric values instead of `'x'`, which is great progress!

...

[Python plot code for 5×5 failed due to size mismatch]

Assistant:
It looks like we have **36 entries**, but reshaping to `(5, 5, 4)` requires **100 entries** (since 5 × 5 × 4 = 100). This mismatch is causing the error.

Based on the image, it looks like the data covers only the **first 9 states** (since 9 × 4 = 36 Q-values). So instead, we'll reshape to `(3, 3, 4)` — a 3×3 grid of states, each with 4 actions.

Let’s replot the heatmap using that shape.

...

[Corrected Python plot code showing 3×3 heatmap]

Assistant:
Here’s your Q-table visualized as a heatmap of the **maximum Q-value per (row, col)** state across all actions:

- Brighter colors (yellow) indicate higher learned Q-values.
- Darker colors (blue/purple) indicate lower or less updated values.

Would you like to:
- Expand this to a full 5×5 state grid?
- Visualize the **best action** per state instead?
- Export the data to CSV or image?
```

# Challenge 11

For this challenge I was tasked with taking the q learning algorithm written in python and ask ChatGPT to optimize it for GPU to increase performance. In seconds, ChatGPT was able to provide me a modified version of the python script that targeted the GPU. 

To correctly run this code I used Google Colab and utilized their GPU to run this script. The script run flawlessy, and the visualization of the results can be seen below. 

![image](https://github.com/user-attachments/assets/fb613b09-002c-4dc0-9c87-4ef52f97428a)

The results image shows the learning performance over time.

```

User:
import torch
import numpy as np
import matplotlib.pyplot as plt
import random

BOARD_ROWS = 5
BOARD_COLS = 5
START = (0, 0)
WIN_STATE = (4, 4)
HOLE_STATE = [(1,0), (3,1), (4,2), (1,3)]

device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

class State:
    def __init__(self, state=START):
        self.state = state
        self.isEnd = False        

    def getReward(self):
        if self.state in HOLE_STATE:
            return -5
        elif self.state == WIN_STATE:
            return 1
        else:
            return -1

    def isEndFunc(self):
        if self.state == WIN_STATE or self.state in HOLE_STATE:
            self.isEnd = True

    def nxtPosition(self, action):
        moves = [(-1, 0), (1, 0), (0, -1), (0, 1)]
        nxtState = (self.state[0] + moves[action][0], self.state[1] + moves[action][1])
        if 0 <= nxtState[0] < BOARD_ROWS and 0 <= nxtState[1] < BOARD_COLS:
            return nxtState
        return self.state

class Agent:
    def __init__(self):
        self.actions = [0, 1, 2, 3]  # up, down, left, right
        self.State = State()
        self.alpha = 0.5
        self.gamma = 0.9
        self.epsilon = 0.1
        self.isEnd = self.State.isEnd
        self.rewards = 0
        self.plot_reward = []

        # Q-table with shape (rows, cols, actions)
        self.Q = torch.zeros((BOARD_ROWS, BOARD_COLS, len(self.actions)), device=device)

    def Action(self):
        i, j = self.State.state
        if random.random() > self.epsilon:
            action = torch.argmax(self.Q[i, j]).item()
        else:
            action = random.choice(self.actions)
        next_pos = self.State.nxtPosition(action)
        return next_pos, action

    def Q_Learning(self, episodes):
        for ep in range(episodes):
            self.State = State()
            self.isEnd = self.State.isEnd
            self.rewards = 0

            while not self.isEnd:
                i, j = self.State.state
                next_state, action = self.Action()
                reward = self.State.getReward()
                self.rewards += reward

                ni, nj = next_state
                max_next_q = torch.max(self.Q[ni, nj]).item()
                td_target = reward + self.gamma * max_next_q
                td_delta = td_target - self.Q[i, j, action].item()

                # Update Q value
                self.Q[i, j, action] += self.alpha * td_delta

                # Move to next state
                self.State = State(state=next_state)
                self.State.isEndFunc()
                self.isEnd = self.State.isEnd

            self.plot_reward.append(self.rewards)

    def plot(self):
        plt.plot(self.plot_reward)
        plt.xlabel("Episodes")
        plt.ylabel("Cumulative Reward")
        plt.title("Reward over Time")
        plt.grid()
        plt.show()

    def showValues(self):
        for i in range(BOARD_ROWS):
            print('-----------------------------------------------')
            out = '| '
            for j in range(BOARD_COLS):
                mx_nxt_value = torch.max(self.Q[i, j]).item()
                out += f"{mx_nxt_value:.2f}".ljust(8) + '| '
            print(out)
        print('-----------------------------------------------')

if __name__ == "__main__":
    agent = Agent()
    episodes = 10000
    agent.Q_Learning(episodes)
    agent.plot()
    agent.showValues()

can you optimize this for GPU

Assistant:
Your current code already has torch tensors on GPU with device=device, but there are still some key CPU bottlenecks:
- State transitions and random decisions are happening on CPU.
- Loops and environment are Python-native (slow for GPU parallelism).
- Q_Learning is fully sequential (fine for correctness but slow for GPU batches).

Here’s an optimized plan for GPU:
- Use batched episodes instead of one episode at a time.
- Replace random with torch random (so GPU handles exploration/exploitation decisions).
- Keep all tensors and decisions inside GPU.

Below is an optimized version while keeping logic understandable (batching episodes is step 2 if you want even faster speed). First, let's cleanly move everything to GPU and torch-native random:

import torch
import numpy as np
import matplotlib.pyplot as plt

BOARD_ROWS = 5
BOARD_COLS = 5
START = (0, 0)
WIN_STATE = (4, 4)
HOLE_STATE = [(1, 0), (3, 1), (4, 2), (1, 3)]

device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

# Torch version of hole and win state checks
HOLE_STATE_TENSOR = torch.tensor(HOLE_STATE, device=device)
WIN_STATE_TENSOR = torch.tensor(WIN_STATE, device=device)

def get_reward(state):
    if any(torch.all(state == hole) for hole in HOLE_STATE_TENSOR):
        return -5
    elif torch.all(state == WIN_STATE_TENSOR):
        return 1
    else:
        return -1

def is_terminal(state):
    return any(torch.all(state == hole) for hole in HOLE_STATE_TENSOR) or torch.all(state == WIN_STATE_TENSOR)

def nxt_position(state, action):
    moves = torch.tensor([[-1, 0], [1, 0], [0, -1], [0, 1]], device=device)
    next_state = state + moves[action]
    # Clamping to stay within board
    next_state[0] = torch.clamp(next_state[0], 0, BOARD_ROWS - 1)
    next_state[1] = torch.clamp(next_state[1], 0, BOARD_COLS - 1)
    return next_state

class Agent:
    def __init__(self):
        self.actions = torch.arange(4, device=device)  # 0=up, 1=down, 2=left, 3=right
        self.alpha = 0.5
        self.gamma = 0.9
        self.epsilon = 0.1
        self.plot_reward = []
        # Q-table shape: (rows, cols, actions)
        self.Q = torch.zeros((BOARD_ROWS, BOARD_COLS, len(self.actions)), device=device)

    def select_action(self, state):
        i, j = state.tolist()
        if torch.rand(1, device=device).item() > self.epsilon:
            action = torch.argmax(self.Q[i, j]).item()
        else:
            action = torch.randint(0, 4, (1,), device=device).item()
        return action

    def Q_Learning(self, episodes):
        for ep in range(episodes):
            state = torch.tensor(START, device=device)
            total_reward = 0
            is_end = False

            while not is_end:
                i, j = state.tolist()
                action = self.select_action(state)
                next_state = nxt_position(state, action)

                reward = get_reward(state)
                total_reward += reward

                ni, nj = next_state.tolist()
                max_next_q = torch.max(self.Q[ni, nj]).item()
                td_target = reward + self.gamma * max_next_q
                td_delta = td_target - self.Q[i, j, action].item()

                # Update Q value
                self.Q[i, j, action] += self.alpha * td_delta

                state = next_state
                is_end = is_terminal(state)

            self.plot_reward.append(total_reward)

    def plot(self):
        plt.plot(self.plot_reward)
        plt.xlabel("Episodes")
        plt.ylabel("Cumulative Reward")
        plt.title("Reward over Time")
        plt.grid()
        plt.show()

    def showValues(self):
        for i in range(BOARD_ROWS):
            print('-----------------------------------------------')
            out = '| '
            for j in range(BOARD_COLS):
                mx_nxt_value = torch.max(self.Q[i, j]).item()
                out += f"{mx_nxt_value:.2f}".ljust(8) + '| '
            print(out)
        print('-----------------------------------------------')

if __name__ == "__main__":
    agent = Agent()
    episodes = 10000
    agent.Q_Learning(episodes)
    agent.plot()
    agent.showValues()

✅ What’s optimized now:
- random calls use torch.rand (GPU-native).
- nxt_position uses torch tensor math (GPU-native, no Python loops).
- Reward and terminal checks use tensor comparisons (GPU-fast).
- Q updates are on GPU.

🚀 Next Level (Optional)
If you want even faster GPU usage:
- Run batch episodes together (batch_size like 256 episodes in parallel).
- Use tensors with shape (batch_size, 2) for states instead of single state.
- This would make full use of your GPU's parallel compute.

Would you also like me to show you the batching version that runs much faster using full GPU power? (Tensor batch episodes instead of one at a time.)
Just say: "Yes, show batch version."
```










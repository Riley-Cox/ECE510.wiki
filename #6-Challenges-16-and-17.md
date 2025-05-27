# Challenge 16

For this challenge I am trying to compare a CUDA accelerated neural network and a neural network running on pytorch.

I used ChatGPT to create the CUDA accelerated network and ran it on Google Colab. The results of this CUDA code can be seen below.

![image](https://github.com/user-attachments/assets/eb357ad1-97bf-460e-9535-49a4d6207c78)

I then asked a different ChatGPT chat to create the same neural network but using PyTorch instead. I also ran this script on Google Colab. The results can be seen below.

![image](https://github.com/user-attachments/assets/e29e05a9-cd14-4a09-b7e3-34838e04aab6)

As seen with the results from both the CUDA network and the PyTorch network, both of which were ran on Google Colab using their T4 GPU, I got very similar results with the CUDA program just barely beating out the PyTorch script.

Both of the transcripts for each program can be seen below.

CUDA:
```
User:
Can you design a CUDA-accelerated version of a simple multi-layer feedforward (4 inputs, 5 hidden neurons, 1 output, fully connected)

Assistant:
Sure! Below is a CUDA-accelerated implementation of a simple fully connected feedforward neural network with the following structure:

- Input layer: 4 inputs  
- Hidden layer: 5 neurons with sigmoid activation  
- Output layer: 1 neuron with sigmoid activation  

This version supports:
- Forward pass with CUDA kernel
- Single inference (not batch-based)
- Fully connected layers

[...Full CUDA C++ code provided...]

User:
I am getting all zeros

Assistant:
Got it — you're seeing all zeros in the output, which suggests the forward pass isn't computing correctly. Let's go through the most likely causes and how to fix them.

[...Diagnosis steps provided including debug print, error checks, and possible indexing issue...]

User:
yes

Assistant:
Great! Below is a fixed and debug-enabled version of your CUDA code for a 4–5–1 feedforward neural network.

[...Full updated CUDA C++ code with debug prints and error checking...]

User:
I am trying to run this on google colab

Assistant:
Great — running this CUDA code on Google Colab is possible, but you need to take a few setup steps.

[...Full step-by-step guide on how to run CUDA C++ on Google Colab including enabling GPU, using %%writefile, compiling with nvcc, and running...]

User:
I get an error around line 84 saying the provided PTX was compiled with an unsupported toolchain

Assistant:
Thanks — that error means your Colab GPU runtime is trying to run CUDA binaries that were compiled with a newer or incompatible CUDA toolkit version.

[...Explanation, how to check GPU with !nvidia-smi, and how to compile with appropriate sm_xx flags using nvcc...]

User:
I would like to benchmark the CUDA program

Assistant:
Great — benchmarking your CUDA neural network is a smart move! Since you're on Google Colab, here's a clean and simple way to benchmark your CUDA program using:

[...Description of benchmarking using cudaEvent_t and optional loop for averaging...]

User:
yes

Assistant:
Here’s a Google Colab-ready CUDA neural network benchmark program that includes:

- Correct GPU compatibility
- Kernel execution timing using cudaEvent_t
- 1000-run loop for average inference time
- Full working build for Colab

[...Provided full code block for simple_nn_benchmark.cu using %%writefile...]

[...Provided compilation instructions with nvcc including sm_37 for Tesla K80...]

[...Provided execution instruction with !./simple_nn_benchmark...]

[...Sample output explanation...]
```

PyTorch:
```
## User:
Can you design a simple multi-layer feedforward network (4 inputs, 5 hidden neurons, 1 output, fully connected) using pytorch

---

## Assistant:
Certainly! Below is a simple **multi-layer feedforward neural network** in **PyTorch** with:

- 4 input features  
- 1 hidden layer with 5 neurons  
- 1 output neuron  
- Fully connected (dense) layers  
- ReLU activation in the hidden layer  
- No activation at the output (you can add e.g., `Sigmoid` or `Softmax` depending on the task)

python
import torch
import torch.nn as nn
import torch.nn.functional as F

class SimpleFeedforwardNN(nn.Module):
    def __init__(self):
        super(SimpleFeedforwardNN, self).__init__()
        self.fc1 = nn.Linear(4, 5)  # Input layer to hidden layer
        self.fc2 = nn.Linear(5, 1)  # Hidden layer to output layer

    def forward(self, x):
        x = F.relu(self.fc1(x))     # ReLU activation for hidden layer
        x = self.fc2(x)             # No activation for output layer
        return x

# Example usage:
model = SimpleFeedforwardNN()
sample_input = torch.randn(1, 4)   # Batch of 1, 4 features
output = model(sample_input)
print("Output:", output)




## User:
Can we benchmark it



## Assistant:
Yes, you can **benchmark** the model to measure **inference time** (forward pass) and even **training time** if needed. Here's a basic benchmark example for **inference time** using `torch` and `time`:

### 🔧 Inference Benchmark for Your 4–5–1 Network

python
import torch
import time

# Model definition (same as before)
class SimpleFeedforwardNN(torch.nn.Module):
    def __init__(self):
        super(SimpleFeedforwardNN, self).__init__()
        self.fc1 = torch.nn.Linear(4, 5)
        self.fc2 = torch.nn.Linear(5, 1)

    def forward(self, x):
        x = torch.relu(self.fc1(x))
        x = self.fc2(x)
        return x

# Initialize model
model = SimpleFeedforwardNN()
model.eval()  # Set model to eval mode for inference

# Optional: move to GPU if available
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
model.to(device)

# Create dummy input batch (e.g., 1000 samples, 4 features each)
input_batch = torch.randn(1000, 4).to(device)

# Warm-up (important for fair GPU timing)
for _ in range(10):
    _ = model(input_batch)

# Measure inference time
start = time.time()
with torch.no_grad():
    for _ in range(1000):  # Run multiple forward passes
        _ = model(input_batch)
end = time.time()

total_time = end - start
avg_time_per_pass = total_time / 1000

print(f"Total inference time for 1000 runs: {total_time:.6f} seconds")
print(f"Average time per inference: {avg_time_per_pass * 1e3:.6f} ms")




### 📌 Notes:
- The benchmark runs 1000 forward passes over a batch of 1000 inputs.
- Uses `.eval()` and `.no_grad()` to simulate real inference (no backprop).
- Moves model and input to **GPU** if available.
- Includes a **warm-up phase** to avoid measuring initial GPU setup overhead.

Let me know if you'd like to:
- Benchmark **training time** (forward + backward + optimizer step),
- Compare CPU vs GPU performance,
- Vary input size or batch size.
```




# Challenge 17

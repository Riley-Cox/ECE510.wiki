# Challenge 6
### Creating a simple neuron (perceptron) with two inputs and a sigmoid activation function and train for NAND

I used ChatGPT to create a perceptron that can handle NAND, a single neuron cannot handle XOR so a multilayer perceptron was created for that.


The training process of the single neuron is animated and saved as gif. 

Getting ChatGPT to produce usable code in python was surprisingly easy, there were no mistakes made in any step of the process.

The only mistake that was made was it initially wasn't using a sigmoid activation function, making the gif look very choppy. Asking it about the sigmoid function fixed that, as it was able to seemlessly add it in.



The full transcript of how I acheived this output can be seen below

# Challenge 8
### Implementing a multi-layer feed-forward perceptron network. 

For this challenge, I was tasked with creating a MLP with two input neurons, two hidden neurons, and one output neuron and train it to solve the XOR logical function.

There are two implementations of the XOR model, this is because the first was created in the same chat as the NAND model. I was curious how different the model would be if I asked ChatGPT in a fresh chat to create one. It was able to create the XOR model with ease, the only changes that needed to be done was the number of epochs. It intially only used 2000 epochs, this was not enough to to realize the XOR function. Increasing this number to 10000 was enough. 

The difference in the two models is mostly found in the animated learning process. The original model "mlp.py" uses a heatmap to show the networks training process, this can be seen below.

![](https://github.com/Riley-Cox/ECE510/blob/main/challenge8/mlp_xor_training.gif)

The GIF shows the training process, the white dots being "1" and black dots being "0". The heatmap of red and blue shows the network learning the XOR function.

The transcript of this model can be seen in the transcript below.

```

Transcript: XOR MLP Module Discussion

You:
> Can you implement a simple neuron with two inputs and a sigmoid activation function that can handle NAND and XOR

Assistant:
- Implemented a simple sigmoid neuron model.
- Noted that while it can handle NAND, a single neuron can't solve XOR due to linear inseparability.

You:
> Can you modify it to try to train it for XOR, keeping it as a simple neuron

Assistant:
- Implemented a single neuron for XOR for demonstration, but reiterated it won't converge well due to linear limitations.

You:
> Can we take snapshots every 50 epochs
> Can we make the animation more smooth
> Can we make it smoother
> yes

Assistant:
- Applied incremental smoothing to the training animation:
  - Increased resolution
  - Decreased snapshot interval
  - Adjusted frame rate

You:
> How many neurons are in the original mlp model

Assistant:
- Explained the MLP model has:
  - 2 input neurons
  - 2 hidden layer neurons
  - 1 output neuron
  - Total: 5 neurons

You:
> Can you show me the most recent iteration of the MLP XOR and NAND model you wrote
> This doesn't have the XOR
> 1

Assistant:
- Provided the most up-to-date version combining both the XOR MLP and the NAND sigmoid neuron model into one script.

You:
> Is the MLP model a feed-forward perceptron network

Assistant:
- Yes, it's a feed-forward network where information flows one-way: Input → Hidden → Output.

You:
> does it use the backpropagation algorithm

Assistant:
- Confirmed: Yes, it uses backpropagation with sigmoid derivatives to compute and propagate gradients.

You:
> How many neurons

Assistant:
- Repeated the structure:
  - Input: 2
  - Hidden: 2
  - Output: 1
  - Total: 5 neurons

You:
> Is it a feed-forward network

Assistant:
- Yes, it's a feed-forward neural network (no cycles or feedback loops).
```

The new model "newXOR.py" uses a much simpler animation, where red dots are "1" and blue dots are "0" and the number adjacent being the predicted output of the function. This animation can be seen below.

![](https://github.com/Riley-Cox/ECE510/blob/main/challenge8/xor_training.gif)

The full transcript of this model can be seen below 

```

NewXOR transcript

---

User: Can you create a feed-forward perceptron network with two input neurons, two hidden neurons, and one output neuron and use the backpropagation algorithm to solve the XOR function

Assistant: Absolutely! Let's walk through how to build a feed-forward neural network (perceptron) with:

- 2 input neurons
- 1 hidden layer with 2 neurons
- 1 output neuron

We'll use the backpropagation algorithm with gradient descent to learn the XOR function.

[Assistant provides XOR truth table, architecture, and Python implementation using NumPy.]

User: Can you animate the training process

Assistant: Sure! Animating the training process is a great way to visualize how the network learns over time. Here's a simple approach using Matplotlib to plot how the network's predictions evolve across training epochs.

[Assistant provides full Python code using `matplotlib.animation` to animate XOR training.]

User: It doesn't seem to correctly train the XOR

Assistant: You're absolutely right — the issue is likely due to weight initialization, learning rate, or insufficient training structure. XOR is non-linearly separable, so we need to ensure the network is well-configured to learn it. Let’s fix this.

[Assistant provides improved implementation with better weight initialization and architecture.]

User: I think it needs more epochs

Assistant: Yes, absolutely — XOR is a tough cookie for a small network, and it definitely benefits from more training epochs to fully converge.

[Assistant suggests increasing epoch count and shows how to monitor loss.]

User: Can you save it as a gif

Assistant: Absolutely! Here's how you can save the XOR training animation as a GIF using `matplotlib` and `Pillow`.

[Assistant provides full updated Python code with GIF-saving functionality.]

User: Can you save this transcript including my prompts as a transcript and title it "NewXOR transcript"

Assistant: (Creates this document)
```

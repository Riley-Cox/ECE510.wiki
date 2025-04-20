# Challenge 6
### Creating a simple neuron (perceptron) with two inputs and a sigmoid activation function and train for NAND

I used ChatGPT to create a perceptron that can handle NAND, a single neuron cannot handle XOR so a multilayer perceptron was created for that.
The single neuron is able to solve the NAND function, but because it is a simple neuron it cannot properly sovle XOR. The results are shown below.

![](https://github.com/Riley-Cox/ECE510/blob/main/challenge6/SimpleNeuronNANDXOR.png)

As the output shows, the neuron correctly solves NAND but even at 10000 epochs it still cannot solve XOR. 
The transcript for this can be seen below.

```
User:
Can you make a simple neuron with two inputs and a sigmoid activation function and use the perceptron learning rule to train the neuron to realize the NAND logical function and the XOR logical function?

Assistant:
Sure! I can guide you through implementing a simple neuron with two inputs and a sigmoid activation function, and then training it using the perceptron learning rule to realize both the NAND and XOR logical functions.
1. Neuron Definition:

The neuron will have:

    2 inputs, x1x1​ and x2x2​

    Weights, w1w1​ and w2w2​

    A bias term, bb

    A sigmoid activation function for output

The output of the neuron, yy, is calculated as:
y=σ(w1⋅x1+w2⋅x2+b)
y=σ(w1​⋅x1​+w2​⋅x2​+b)

where σσ is the sigmoid function:
σ(z)=11+e−z
σ(z)=1+e−z1​
2. Perceptron Learning Rule:

The perceptron learning rule is used to update the weights and bias based on the error in the prediction.

The update rule is:

    wi←wi+Δwiwi​←wi​+Δwi​

    Δwi=η⋅(t−y)⋅xiΔwi​=η⋅(t−y)⋅xi​, where:

        tt is the target output (truth table value)

        yy is the actual output

        ηη is the learning rate

        xixi​ are the inputs

    Bias bb is updated similarly: b←b+η⋅(t−y)b←b+η⋅(t−y)

We'll use the above rule to train the neuron on both the NAND and XOR logical functions.
3. Training for NAND Function:

The truth table for NAND is as follows:
x1	x2	Output (t)
0	0	1
0	1	1
1	0	1
1	1	0
4. Training for XOR Function:

The truth table for XOR is:
x1	x2	Output (t)
0	0	0
0	1	1
1	0	1
1	1	0
Steps:

    Initialize weights w1,w2w1​,w2​, and bias bb with small random values.

    For each training example:

        Compute the output of the neuron.

        Calculate the error as t−yt−y.

        Update weights and bias using the perceptron learning rule.

    Repeat until convergence (usually a set number of epochs or until the error is small enough).

Now, I'll simulate the training process for both the NAND and XOR logical functions using this approach. Let me know if you'd like me to run the code for this or further explain any part of it!

User:
Can you implement it in python?

Assistant:
Sure! Here's a Python implementation of the neuron with two inputs, using the sigmoid activation function and the perceptron learning rule to train the neuron for both the NAND and XOR logical functions.

Explanation:

    Sigmoid Activation Function: The sigmoid function maps input values to a range between 0 and 1, which is useful for binary classification tasks like NAND and XOR.

    Training the Perceptron: The function train_perceptron trains the neuron by:

        Initializing random weights and biases.

        Iterating through the training examples, computing the error, and updating the weights and bias using the perceptron learning rule.

    Testing: After training, the test_perceptron function is used to compute the output of the trained neuron on the given input.

    NAND and XOR Training: We train separate perceptrons for both NAND and XOR functions.

    Epochs: The training loop runs for a fixed number of epochs (10,000 in this case), and the error is printed every 1000 epochs for monitoring.

Expected Output:

    After running this code, you'll see the outputs of the trained neuron for both the NAND and XOR functions.

    The outputs should approximate the correct values (NAND: [1, 1, 1, 0], XOR: [0, 1, 1, 0]).

Let me know if you'd like further explanations or modifications!

User:
There are not enough epochs for xor

Assistant:
You're correct! The XOR function is more complex and cannot be learned by a simple perceptron (a single-layer neural network) because it is not linearly separable. A single-layer perceptron will not be able to correctly model XOR without more sophisticated methods, such as multi-layer networks (like a neural network with hidden layers).

However, if you still want to proceed with the current single-layer perceptron (for educational purposes or for experimenting with learning rates and epochs), I recommend increasing the number of epochs significantly, and tweaking the learning rate. A higher number of epochs might help, but for XOR to be learned correctly with a single-layer perceptron, it often needs to be extended into a multi-layer neural network.

To try to get better results with a single-layer perceptron for XOR, let's increase the number of epochs, but keep in mind that we may still not achieve perfect accuracy without a multi-layer approach.

User:
I'm not getting the correct outputs for xor

Assistant:
As mentioned earlier, a single-layer perceptron (SLP) is not capable of correctly solving the XOR problem because XOR is not linearly separable. A single-layer perceptron can only solve problems that are linearly separable, such as the NAND function.

To solve the XOR problem, we need to use a multi-layer perceptron (MLP) with at least one hidden layer. A multi-layer perceptron can learn non-linear decision boundaries and can successfully model the XOR function.

Here’s a step-by-step plan to modify your implementation and use a simple neural network with one hidden layer to solve the XOR problem.
Steps to implement an MLP for XOR:

    Add a hidden layer: Use at least one hidden layer between the input and output layers.

    Use the sigmoid activation function: Apply the sigmoid function in both the hidden layer and the output layer.

    Backpropagation for training: Instead of the perceptron learning rule, we'll use backpropagation to update the weights in the network.
```

I was curious of how different the implementations would be, so in a new chat I asked ChatGPT to again create a simple neuron and train it for NAND. This time I had it visualize the training process and save that animation as a gif. The training visualization can be seen below.

![](https://github.com/Riley-Cox/ECE510/blob/main/challenge6/sigmoid_nand.gif)

The animation shows the neuron being trained to realize the NAND function, the white dots are "1" and the black dot is "0" the heat map of red and blue shows the prediction of the value. The X and Y axis signify the two inputs.


Getting ChatGPT to produce usable code in python was surprisingly easy, there were no mistakes made in any step of the process.

The only mistake that was made was it initially wasn't using a sigmoid activation function, making the gif look very choppy. Asking it about the sigmoid function fixed that, as it was able to seemlessly add it in.

The full transcript of how I acheived this output can be seen below.
```

Transcript: Single Neuron NAND Discussion

You:
> Can you implement a simple neuron with two inputs and a sigmoid activation function that can handle NAND and XOR

Assistant:
- Implemented a simple neuron with sigmoid activation.
- Explained it can handle NAND but not XOR due to linear separability.

You:
> Can you modify this to also train NAND

Assistant:
- Updated the model to train a single sigmoid neuron for NAND using gradient descent.

You:
> Can you add an animated learning plot and save it as a .gif

Assistant:
- Added animation of the decision boundary over training epochs.
- Saved it as 'sigmoid_nand.gif' using PillowWriter.

You:
> Can you modify it to try to train it for XOR, keeping it as a simple neuron

Assistant:
- Clarified that XOR is not linearly separable.
- Implemented it for demonstration purposes.

You:
> Can we take snapshots every 50 epochs
> Can we make the animation more smooth
> Can we make it smoother
> yes

Assistant:
- Applied refinements: adjusted snapshot interval and frame rate.
- Enhanced resolution of contours for smoother animation.

You:
> How many neurons are in the original mlp model
> For the single neuron perceptron, can we use PillowWriter instead of imagemagick
> Can the single neuron model use the sigmoid function as activation
> Can you edit the single neuron NAND model to have a sigmoid activation function

Assistant:
- Confirmed and applied requested changes:
  - The model now uses sigmoid.
  - Outputs a .gif using PillowWriter.

You:
> Can you show me the most recent iteration of the MLP XOR and NAND model you wrote
> This doesn't have the XOR
> 1

Assistant:
- Integrated XOR MLP model into the NAND script.
- Now both train and animate side-by-side.

```
# Challenge 7
### Visualizing the learning process in a 2D plane

For this challenge, I took the existing simple neuron implementation of the NAND function and had ChatGPT visualize the learning process in a 2D plane. It took a little encouraging to output the code, it simply told me it was possible to visualize it at first.

The visualization can be seen below

![](https://github.com/Riley-Cox/ECE510/blob/main/challenge7/nand_learning.gif)

The transcript of how I got it to acheive this output can be seen below

```
Can we visualize the learning process in a 2D-plane by representing the neuron’s “line” that separates the space.
ChatGPT said:

Absolutely, we can visualize the learning process in a 2D plane by plotting the decision boundary of the neuron (a line) along with the data points. This is especially useful for functions like NAND where the data is linearly separable. For XOR, you’ll see that no straight line can perfectly separate the classes — which reinforces why a single-layer perceptron fails there.
Here's how the visualization works:

    The perceptron learns weights w1, w2, and a bias b.

    The decision boundary is given by the line:
    w1⋅x1+w2⋅x2+b=0
    w1​⋅x1​+w2​⋅x2​+b=0

    Solving for x2:
    x2=−w1w2x1−bw2
    x2​=−w2​w1​​x1​−w2​b​

    We can plot this line over the range of x1 values.

Would you like me to generate a Python script that:

    Trains the perceptron on a logical function (e.g., NAND),

    Plots the decision boundary during training (say every N epochs),

    Shows how the line evolves?

If yes, let me know if you're focusing on NAND or XOR or both, and whether you’d like to animate the learning or just show the final boundary.
You said:
yes
ChatGPT said:

Here's an animation that visualizes the learning process of a single-layer perceptron trained on the NAND function. It shows how the decision boundary (the blue dashed line) evolves over training epochs in a 2D space.

Would you like me to export this as a video (MP4/GIF), or generate a similar one for XOR (just to visually show the challenge in separating the points linearly)? ​

​
You said:
Can you edit the code to generate the visualization
ChatGPT said:

It looks like the animation couldn't be saved due to a connection issue, but no worries — here’s the full working Python code you can run locally to visualize the learning process of a perceptron on the NAND function: <Python code with added animation>

🎯 What It Does:

    Trains a perceptron on the NAND function.

    Visualizes how the decision boundary (line) updates over epochs.

    Saves it as a nand_learning.gif in the working directory.

Let me know if you want a version for XOR, or one that plots loss over time too!
```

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

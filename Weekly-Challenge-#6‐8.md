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

The new model "newXOR.py" uses a much simpler animation, where red dots are "1" and blue dots are "0" and the number adjacent being the predicted output of the function. This animation can be seen below.

![](https://github.com/Riley-Cox/ECE510/blob/main/challenge8/xor_training.gif)


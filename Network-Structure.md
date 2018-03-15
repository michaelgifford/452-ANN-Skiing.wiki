
(Inspired by: https://github.com/aleju/papers/blob/master/neural-nets/Playing_Atari_with_Deep_Reinforcement_Learning.md)

Deep Convolutional Neural Net


**Input**: Pixelspace (picture frame, possibly cropped/reduced)

**Hidden**:
Can interleave different types of layers, e.g.: 
![](https://adeshpande3.github.io/assets/Table.png)

Good explanation: https://adeshpande3.github.io/A-Beginner%27s-Guide-To-Understanding-Convolutional-Neural-Networks-Part-2/

Convolutional layers:
- filter/kernel -> set parameter to take some area of whole frame / "receptive field"
- filter "convolves", catching many sub-frames of input, can overlap)
- other parameters: stride & padding (increase stride & receptive fields will overlap less, padding puts a frame of 0s around output that has reduced dim now)
- weights are filter

ReLU layers (after each convolutional layer): 
- Rectified Linear Unit
- (activation) function f(x) = Max(0, x)
- Function is applied to all values in input volume, changing all negative activations to 0 (which increases nonlinear properties of model & whole network, but doesn't affect "receptive fields" of convolutional layer
- Node -> ReLU node

Pooling (WE DONT WANT THIS, IT MIGHT HIDE THE CRUCIAL DETAILS) 
- often use max pooling function, to progressively reduce space of representation (downsampling)

Fully Connected layer (at the end):
- decision making layer, e.g. using softmax
- probabilistic approach, looks at all possibilities and compares them

**Output**: one output neuron per possible action


What has been done (see link above):

* 84x84x4 (input)
* 16 convs, 8x8, stride 4, ReLU
* 32 convs, 4x4, stride 2, ReLU
* 256 fully connected neurons, ReLU
* <N_actions> fully connected neurons, linear

(They use a replay memory of 1 million frames)



Deep Mind used this Network Architecture: 
![](https://ai.intel.com/wp-content/uploads/sites/53/2017/11/deep-convolutional-neural-networks.png)


Decisions:
Input?
E.g. use last 4 frames as input & stack them? -> Input shape: frame-dim * frame#

Memory? 
store tuples of (pixels, chosen action, received reward) and use that during training (experience replay)
instead of learning live?


--- Training & making NN converge could take a week, experience replay helps.

Example (Deep Q-Learning Algorithm): 

![](https://ai.intel.com/wp-content/uploads/sites/53/2017/11/deep-Q-learning-algorithm.png)

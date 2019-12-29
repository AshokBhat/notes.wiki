## About

### Neuron 
* Fundamental unit of Neural Network
* Receives an input, processes it and generates an output
* Output is either sent to other neurons for further processing or it is the final output.
![](https://pathmind.com/images/wiki/perceptron_node.png)

### Weights 
* When input enters the neuron, it is multiplied by a weight.
* Initialized to random values and updated during the model training process
* Higher weight - More significant input

### Bias
* Linear component - `input*weight + bias`
* Added to change the range of the weight multiplied input

### [[Activation function ]]
* Non-linear function that translates the input signals to output signals
* `output = f(a*W1+b)` where `f()` is the activation function.
* Common functions - [[Sigmoid]], [[ReLU]] and [[softmax]]

### Neural network
* Many interconnected neurons
* They pass data between themselves
* They have associated weights which are tuned based upon the network’s "experience" 
* Activation thresholds which, if met by a combination of their associated weights and data passed to them, are fired
* Combinations of fired neurons result in "learning".

### Input / Output / Hidden Layer
* Input layer - Receives the input, first layer
* Output layer - Generates the output, final layer
* Hidden layers - Layers in between, who do processing and are hidden

### Forward propogation
* Movement of the input through the hidden layers to the output layers
* Information travels in a single direction FORWARD.

### Cost/Loss function
* Measures the accuracy of the network
* Goal of training - Minimize the cost function


### Gradient descent
* Optimization algorithm for minimizing the cost
* Move a little, recalculate cost function, continue till we reach the bottom - minimum cost point

### Learning Rate
* Amount of minimization in the cost function in each iteration

### Epoch


## See also

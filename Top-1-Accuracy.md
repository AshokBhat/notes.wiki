## About
Accuracy if the target label is the top prediction

### Example 
Let's say you're applying a machine learning algorithm for object recognition using a neural network. 
A picture of a cat is shown, and these are the outputs of your neural network:

| Picture | Probability |
|---------|-------------|
| Tiger| 0.40|
| Dog| 0.30|
| Cat| 0.10|
| Lynx| 0.09|
| Lion| 0.08|
| Bird| 0.02|
| Bear| 0.01|

In the above-mentioned probabilities:
* Using top-1 accuracy, you will count this output as wrong, because it predicted a tiger.
* Using top-5 accuracy, you count this output as correct, because the cat is among the top-5 guesses.

## Image classification
|Network | Top-1 Accuracy|
|--------|---------------|
|[[AlexNet]]| 57.0% |
|[[VGG]]16|70.5%|
|[[ResNet-50]]|75.8%|
|[[ResNeXt]]50_32x4d|  77.62%|

## See also 
* [[Top-5 Accuracy]]


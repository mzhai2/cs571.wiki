Negative sampling is online learning optimization that increases the weight of the positive instances and reduces the weights of the negative instances.

The negative sampling optimizer initiates an array representing the vocabulary count distribution with their counts being vocab count^DIST_POWER/(vocab size * sample size * 10); The final line of initDistributionTable(...) truncates the array when all the words are added.

Continuous Bag of Words calls learnBagOfWords(...) in NegativeSample, which in turn increases the weights of the passed in word and decreases the weight of a sample of words drawn from a distribution table that does not include the passed in word.
In the Skip-Gram architecture, the same thing happens but learnSkipGram is called instead of learnBagOfWords.

To adjust the weights in learnBagOfWords(...) in Optimizer, the alpha * gradient of the output layer is calculated by finding the difference between the true label and alpha * sigmoid(sum(hidden activation * hidden weights)) of the hidden layer. The output to hidden weight gradient * alpha is stored in neu1e and the weight the hidden output connections for the word are adjusted by the gradient. Finally the context window input to hidden weights then adjusted by neu1e.

To adjust the weights in learnSkipGram the alpha * gradient of the output layer is calculated by finding the difference between the true label and alpha * sigmoid(sum(word weights * context weights)). The neuron errors is saved in neu1e and the context weights are adjusted by word weight * gradient. Finally the word weights are adjusted by neu1e.
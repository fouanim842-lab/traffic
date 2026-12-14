# Traffic - CS50 AI

## Experimentation

### Experiment 1 - Initial Model

Changes made: Normalized the pixel values

Architecture:
- Convolutional layers: 1
- Filters: 32
- Pooling size: 2 by 2 matrix
- Hidden layers: 1
- Dropout rate: 0.5
- Activation functions: relu, softmax

Results:
- Training accuracy: Epoch 1: ~41.9% -> Epoch 10: ~89.5%
- Testing accuracy: ~97.3%
- Testing loss: ~0.13

Observations:
My model initalling performed worse with a testing accuracy of around 23%. I then normalized my pixel values to a range between 0 and 1 instead of between 0 and 255 to help my model learn more effectively. This led to a result in which there was a significant increase in testing accuracy as it was a little overr 97%.

### Experiment 2 - Modified Model

Changes made: Added another convolutional layer

Results:
- Training accuracy: Epoch 1: ~38.8% -> Epoch 10: ~90.6%
- Testing accuracy: ~98.1%
- Testing loss: ~0.07

Observations:
Adding another layer of convolution improved my performance by around 1%, leading to a overall testing performance of a little over 98%. To note, this is with the same changes applied in experiment 1 (normalization of pixel values).

### Experiment 3 - Final Model

Changes made: decreased the dropout value

Results:
- Training accuracy: Epoch 1: ~58.6% -> Epoch 10: ~98.3%
- Testing accuracy: ~98.8%
- Testing loss: ~0.061

Observations:
By decreasing the dropout value, I see that the testing accuracy has jumped by around 0.7%, giving a final testing accuracy of around 99%. This seemed to have worked by combatting the issue of underfitting as we decreased the dropout value, decreaseing the amount of neurons that are taken from the neural network in each iteration. Initially, I would have thought lowering it to 0.3 would have decreased performance due to overfitting, but that was not the case.

## Conclusion

It seemed that normalizing the pixel values, adding another layer of convolution, and lowering the dropout value led to an increase in the overall testing accuracy. With these manipulations in the neural network, I was able to get better results and ultimately a better performing model. Overall, I have saw that with neural networks, the capabilities are extensive, including the classification task of traffic signs.
# Example configurations to locally test DLP

## Classification problem

The website already populates a sample architecture (the one with `Linear(4, 10), ReLU(), Linear(10, 3), Softmax()`). Use that

Default Dataset: IRIS

Loss: `CELoss()`

Problem Type: Classification

Epochs: Any positive integer


## Regression problem
Default Dataset: California Housing

Loss: `MSELoss()`

Problem Type: Regression

Architecture: `Linear(8, 10), ReLU(), Linear(10, 1)` (note that there is no softmax)

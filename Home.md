# Artifical Intelligence

## Perceptron

## Solving XOR

## Solving Tic-Tac-Toe

### Introduction

Full game tree contains 549946 nodes but only 5478 unique nodes.

### Min-Max

### Monte Carlo

`using TicTacToeMCTS = AI.MonteCarlo.MCTreeSearch<Games.TicTacToe.TicTacToeGame, Games.TicTacToe.GameState, Games.TicTacToe.GameAction, Games.TicTacToe.Player>;`

Getting the best move for Cross player after 1000 simulations from root node:

`var rootState = new GameState();`<br/>
`var mcts = new TicTacToeMCTS(TicTacToeGame.Instance, Player.Cross, rootState, seed: 0);`<br/>
`mcts.Round(1000);`<br/>
`var bestAction = mcts.CurrentNode.Children.MaxItem(e => e.Value.Simulations).Key;`

Getting the best move in position after two moves:

`mcts.Move(new GameAction(1, 1));`<br/>
`mcts.Move(new GameAction(0, 1));`<br/>
`mcts.Round(1000);`<br/>
`var bestAction = mcts.CurrentNode.Children.MaxItem(e => e.Value.Simulations).Key;`

### Neural Networks

### Neural Networks (Keras)

**Generating Training Data**

`var trainingData = TicTacToeNeuralIOGenerator.Instance.GetAllUniqueStates(TicTacToeNeuralIOLoader.InputFunctions.Bipolar, new TicTacToeMinMaxSeparatedProbabilitiesEvaluation());`

_TicTacToeNeuralIOLoader.InputFunctions.Bipolar_ means every field will be converted to value from -1 to 1 (0 for empty field, -1 for nought, 1 for cross).

_TicTacToeMinMaxSeparatedProbabilitiesEvaluation_ means the value for a game state will be calculated with min-max algorithm and probability (between 0 and 1) for win, lose or draw will be given separately.

**Building Model**

**Training Model**

**Saving Model**

**Loading Model**

### Neural Networks (ML.NET)

**Training**

**Prediction**

# Physics

## Collisions

### Sphere-Sphere

***

### Neural Networks
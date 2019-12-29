# Artifical Intelligence

## Perceptron

## Solving XOR

## Solving Tic-Tac-Toe

### Introduction

Full game tree contains 549946 nodes but only 5478 unique nodes.

### Min-Max

### Monte Carlo

`using TicTacToeMCTS = AI.MonteCarlo.MCTreeSearch<Games.TicTacToe.TicTacToeGame, Games.TicTacToe.GameState, Games.TicTacToe.GameAction, Games.TicTacToe.Player>;`

`var currentState = new GameState();`<br/>
`var mcts = `<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`new TicTacToeMCTS(TicTacToeGame.Instance, Player.Cross, currentState, seed: 0);`<br/>
`mcts.Round(1000);`<br/>
`var bestActionInCurrentState = mcts.CurrentNode.Children.MaxItem(e => e.Value.Simulations).Key;`

### Neural Networks

### Neural Networks (Keras)

### Neural Networks (ML.NET)

# Physics

## Collisions

### Sphere-Sphere

***

### Neural Networks
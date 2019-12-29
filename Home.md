# Artifical Intelligence

## Perceptron

## Solving XOR

## Solving Tic-Tac-Toe

### Introduction

Full game tree contains 549946 nodes but only 5478 unique nodes.

### Min-Max

### Monte Carlo

`var currentState = new GameState();`<br/>
`MCTreeSearch<TicTacToeGame, GameState, GameAction, Player> mcts = `<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`new MCTreeSearch<TicTacToeGame, GameState, GameAction, Player>(TicTacToeGame.Instance, Player.Cross, currentState, 0);`<br/>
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
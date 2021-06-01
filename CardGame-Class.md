# Card game

The card game abstract class handles 

## What is handled by base class

### joinGame(player[, position])

adds player to to the game at specified position. 

Adds player to pois

## What needs to be implemented in Child Class

### gameData

protected object that extends CardGameData that includes all data needed to bring the game back into its current state. Games can be started by passing an object to the constructor that matches up to everything in gameData. The child class constructor must also take additional gameData 

### gameInfo

public getter that return all information from gameData that is known to every player in the game. 

### startGame()

protected method that starts the game. This method must update GameState to the Active state. It will be called when every player in the game is ready.

### game actions

each game action needs to be a public function.

## Usage


# Card game

The card game abstract class handles 

## Required Members

### gameData

protected object that extends CardGameData that includes all data needed to bring the game back into its current state. Games can be started by passing an object to the constructor that matches up to everything in gameData.

### gameInfo

public getter that return all information from gameData that is known to every player in the game. 

### startGame()

protected method that starts the game. This method must update GameState to the Active state

## Usage


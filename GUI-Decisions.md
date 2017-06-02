# GUI Decisions

## Choices

When choosing a way to display information to the user using java, their are generally 4 choices that are considered:

*  Console

The console is probably the most obvious choice, but for things that require to display of lots of information and interactivity, developing for the console can be both slow and messy. It lacks in ways to properly display things such as a game board in a way that the user can navigate easily and efficiently. 

*  Graphics library

The Java graphics library or alternatives such as OpenGL are great for games, but require a lot more effort on the developers part. Since the visuals of the game do not matter much, their is little upside to using a graphics library compared to the overhead of having to learn one and code using one.

*  Swing

Swing is probably the most used GUI library for java. However, it is extremely dated. Oracle, the maintainers of Java, consider Swing to be outdated. For this reason, it's not a good fit for a new project. 

*  JavaFX

JavaFX is a new standard GUI library meant to replace Swing in the future. It implements a more modern approach to GUI design and supports patterns such as MVC a lot better. It also provides better ways of creating and styling GUI components using FXML and CSS. 

## What we are using

Because of the reasons outlined previously and our limited time and resource, JavaFX is the GUI library used on this project. 

## How is the GUI structured?

The GUI is structured independently from the game logic. In other words, the GUI has no idea about what the game does in terms of logic and the game logic does not know of the GUI. It is simply meant to be a front end to the game and communicate things such as clicking on cards and buttons to the main game code. 

The general rule is that every game component is displayed by it's own gui component. For example, BoardView display a game board, [PlayerView](https://github.com/laihaotao/COMP354/blob/master/src/main/java/ui/PlayerView.java) displays information about a player, [CardView](https://github.com/laihaotao/COMP354/blob/master/src/main/java/ui/CardView.java) about cards and [AbilityView](https://github.com/laihaotao/COMP354/blob/master/src/main/java/ui/AbilityView.java) about abilities. 

Events are sent by registering [PlayerViewListener](https://github.com/laihaotao/COMP354/blob/master/src/main/java/ui/events/PlayerViewListener.java)'s and then GUI classes calling back to the listeners when an event such as a card click or a button click happen.

The supported events are 
* onHandCardClicked
* onBenchCardClicked
* onActiveCardClicked
* onActiveAbilityClicked
* onRetreatButtonClicked

The registered listeners are then responsible to transfer the event to the game code, where the logic can take place. 
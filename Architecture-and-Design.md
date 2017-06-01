# OverView

According to the requirement and rule, we can abstract them into the following figure:

<img src="https://github.com/laihaotao/COMP354/blob/master/img/overview.png" width="850" alt="overview">

The steps described above are simple and easy to understand except the "player turn" part. In this part, we need to follow the [rule](https://github.com/laihaotao/COMP354/wiki/Rule#parts-of-a-turn) specification executing the following processes:

<img src="https://github.com/laihaotao/COMP354/blob/master/img/playerturn.png" width="850" alt="playerturn">

In order to achieve the goal, we plan to split the whole game into several modules as follow:

<img src="https://github.com/laihaotao/COMP354/blob/master/img/classrelation.png" width="850" alt="classrelation">

As you see, each triangle represents a module. Each module can be a single class or a package contains more than one class. In the following section, we are going to discuss them one by one.

## Card

According to the project description, we have three kinds of card in the game, they are:

- Energy card;
- Pokemon card;
- Trainer card;

In order to represent those cards, we create a class for each type of card and all that card classes inherit from an abstract super class. The relation between them as the following figure shown:

<img src="https://github.com/laihaotao/COMP354/blob/master/img/card_uml.png" alt="card_uml">

As we saw, in the card class we have a bunch of setters using the result from the parser to represent the feature what the card is and what can the card do.

Here is a [link](https://github.com/laihaotao/COMP354/tree/master/src/main/java/card) to the code.

## Game Controller

Since it is a game, we need interaction between the player and the computer. The game controller will be the thing who responsible for communication between the user and the background logic. For each operable UI component, we have a listener related to it. A listener is a call back interface when the condition is met a specific method will be executed to perform the corresponding action and send the result back to the UI for rendering to let the user know what happened.

<img src="https://github.com/laihaotao/COMP354/blob/master/img/gamecontroller.png" alt="gamecontroller">

In our design, we named the core part of game controller as [`GameBoard.java`](https://github.com/laihaotao/COMP354/blob/master/src/main/java/game/GameBoard.java), its UML is following:

<img src="https://github.com/laihaotao/COMP354/blob/master/img/gameboard_uml.png" alt="gameboard_uml">

Get rid of the setters and getters, the methods begin with `on` are the listener and other methods do exactly what the method's name say.

## Description file

Since there is a card game, of course, we need cards to play. So there must a file to list all the available card in the game and what can that card do. The file used to give the card specification is referred as Cards Description File. According to the [rule](https://github.com/laihaotao/COMP354/wiki/Rule), there are three different types of card. Each of them with different abilities, it is the Abilities Description File's responsibility to detail each kind of ability. With the same logic, the Deck Description File lists an amount of cards in order.

In that 3 types of description file, each item in cards description file has an index to link an item in cards description file which has an index to link to an item of abilities description file. All these files can be found under directory [`./src/main/resources/`](https://github.com/laihaotao/COMP354/tree/master/src/main/resources).

## Parser

In order to get the useful information stored in the description files, we need a program to parse the files and create a data structure that stores the critical information for the further processing. The program can do that job is referred as the parser. Since we have 3 kinds of description file, so we need 3 parsers. The following diagram show the detail of the parser design:

<img src="https://github.com/laihaotao/COMP354/blob/master/img/parser.png" alt="parser_detail">

### Ability Parser

The first step is passing the [abilities.txt](https://github.com/laihaotao/COMP354/blob/master/src/main/resources/abilities.txt) file into the [LanguageTokenizer](https://github.com/laihaotao/COMP354/blob/master/src/main/java/parser/tokenizer/LanguageTokenizer.java). The language tokenizer goes through the file one line at a time and separates the lines into a series of tokens. 

For example, 

`Circle Circuit:dam:target:opponent-active:20,dam:target:opponent-active:20*count[target:your-bench]`

Will be parsed as 

![This series of tokens](https://github.com/laihaotao/COMP354/blob/master/img/TokenExample.png)

Once every line in abilities.txt has been parsed to a series of tokens, [AbilityParser.java](https://github.com/laihaotao/COMP354/blob/master/src/main/java/parser/abilities/AbilitiesParser.java) takes the tokens and creates an [AbilityTemplate](https://github.com/laihaotao/COMP354/blob/master/src/main/java/parser/abilities/AbilityTemplate.java) instance for each ability. The ability template contains a list of [AbilityPart](https://github.com/laihaotao/COMP354/blob/master/src/main/java/parser/abilities/AbilityPart.java) instances to represent each "sub" ability in the ability. For example, the Circle Circuit ability shown above will have two "dam" parts, one of them with value 20 and the other with a multiplication as it's value. 

![](https://github.com/laihaotao/COMP354/blob/master/img/AbilityPartExample.png)

Each Ability Part contains a series of [Property](https://github.com/laihaotao/COMP354/blob/master/src/main/java/parser/commons/Property.java) instances that contain information such as the target, the destionation or tokens. 

In the example above,  each "dam" part contains a property for Target and one for the Amount.

The AbilityTemplate instances are then attached to [Ability](https://github.com/laihaotao/COMP354/blob/master/src/main/java/card/Ability.java) instances when it's time to link them to the cards. 

### Card Parser

Before we go into the Card Parser, let's see what the cards description file looks like:

> `Pikachu:pokemon:cat:basic:cat:lightning:60:retreat:cat:colorless:1:attacks:cat:colorless:1:5,cat:colorless:2:6`

Here is the explanation of that line:

> Pikachu is a basic Pokemon with is a lightning type and has 60 HP. It retreats for the cost of 1 colorless energy. It has two attacks, the first taking 1 colorless energy and being described on line 5 of abilities.txt, and the second taking 2 colorless energy and being described on line 6 of abilities.txt.

The information we would like to get from that line is following:

```
Pikachu {
stage: basic;
type: lightning;
hp: 60;
Nuzzle: EnergyCost{colorless=1, water=0, lightning=0, psychic=0, fight=0}
Quick Attack: EnergyCost{colorless=2, water=0, lightning=0, psychic=0, fight=0}
;
retreat: EnergyCost{colorless=1, water=0, lightning=0, psychic=0, fight=0};
}
```

In order to achieve that, we design the [`CardParser.java`](https://github.com/laihaotao/COMP354/blob/master/src/main/java/parser/cards/CardParser.java) class as the following UML shown:

<img src="https://github.com/laihaotao/COMP354/blob/master/img/cardparser_unl.png" width="450" alt="cardparser">

There are three fields and three methods:

- `logger`. It is just used for log4j to output message only for debug purpose;
- `br`. It is the BufferedReader object that used to read the description file;
- `carMap`. It is a map that taking an integer as key and a card corresponding to that key as value. This map will be used by the `DeckParser.java` which will be explained later.
- `getCardMap()`. Only an accessor for the cardMap.
- `buildCard()`. When the CardParser created this method will be called in the constructor of CardParser. It is used to parse all cards in the cards description file.
- `createCard()`. The parse job is doing here, it is a private and a core method that used by the `buildCard(`) which will set the value reading from the file to the card object.

### Deck Parser

The [`DeckParser.java`](https://github.com/laihaotao/COMP354/blob/master/src/main/java/parser/cards/DeckParser.java) should be the easiest one among all the three parsers.

Since each line in the deck's description file is an index to a card. Basically, the job for the deck parser is to read the index and find the card. Finally, return a list of the cards following the exact order in the file. The UML of the [`DeckParser.java`](https://github.com/laihaotao/COMP354/blob/master/src/main/java/parser/cards/DeckParser.java) is shown following:

<img src="https://github.com/laihaotao/COMP354/blob/master/img/deckparser_uml.png" width="450" alt="deckparser_uml">

It contains three fields and two methods:

- `deck`. It is exactly the list of cards described by the deck file;
- `br`. It is the BufferedReader object that used to read the description file;
- `cardParser`. It is the parser we used to parse the card description file;
- `getDeck()`. An accessor of variable deck;
- `buildDeck()`. It uses to get a copy of the corresponding card specified by the key in deck file.

## UI Components

In this project, we are using `JavaFx` as the GUI framework. All components we used is provided by that framework. The idea of building the GUI is that we use a bunch of views to represent different objects, the hierarchical diagram of our project is shown following:

<img src="https://github.com/laihaotao/COMP354/blob/master/img/uiview.png" width="450" alt="ui_view">

Here is a [link](https://github.com/laihaotao/COMP354/tree/master/src/main/java/ui) to the code in the UI package.


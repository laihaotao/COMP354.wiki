# Architecture and Design

## OverView

According to the requirements and rules, we can abstract them into the following figure:

<img src="https://github.com/laihaotao/COMP354/blob/master/img/overview.png?raw=true" width="850" alt="overview">

The steps described above are simple and easy to understand except the "player turn" part. In this part, we need to follow the [rule](https://github.com/laihaotao/COMP354/wiki/Rule##parts-of-a-turn) specification executing the following processes:

<img src="https://github.com/laihaotao/COMP354/blob/master/img/playerturn.png?raw=true" width="850" alt="playerturn">

In order to achieve the goal, we plan to split the whole game into several modules as follow:

<img src="https://github.com/laihaotao/COMP354/blob/master/img/classrelation.png?raw=true" width="850" alt="classrelation">

As you see, each triangle represents a module. Each module can be a single class or a package contains more than one class. In the following section, we are going to discuss them one by one.

#### Card

According to the project description, we have three kinds of cards in the game, they are:

- Energy card;
- Pokemon card;
- Trainer card;

In order to represent those cards, we create a class for each type of card and all that card classes inherit from an abstract super class. The relation between them as the following figure shown:

<img src="https://github.com/laihaotao/COMP354/blob/master/img/card_uml.png?raw=true" alt="card_uml">

As we saw, in the card class we have a bunch of setters using the result from the parser to represent the feature what the card is and what can the card do.

Here is a [link](https://github.com/laihaotao/COMP354/tree/master/src/main/java/card) to the code.

#### Game Controller

Since it is a game, there is interaction between the player and the computer. The game controller will be responsible for the communication between the user and the computer with a background logic. For each operable UI component, there is a listener related to it. A listener is a call back interface when the conditions are met, a specific method will be executed to perform the corresponding action and it sends the result back to the UI for rendering to let the user know what happened.

<img src="https://github.com/laihaotao/COMP354/blob/master/img/gamecontroller.png?raw=true" alt="gamecontroller">

In our design, we named the core part of the game controller as [`GameBoard.java`](https://github.com/laihaotao/COMP354/blob/master/src/main/java/game/GameBoard.java), its UML is following:

<img src="https://github.com/laihaotao/COMP354/blob/master/img/gameboard_uml.png?raw=true" alt="gameboard_uml">

Get rid of the setters and getters, the methods begin with `on`  and they are the listeners and other methods do exactly what the method's name say.

#### Description file


According to the [rule](https://github.com/laihaotao/COMP354/wiki/Rule), there are only three types of card; Energy, Trainer and Pokémon card. However, you can have multiple different types of energy, trainer and Pokémon Cards. For example, you may some Trainer cards that may have different kinds of effects. Different Pokémon cards will have its own amount of Hit Points, and set of abilities. In order for the computer to know which Pokémon cards to create, what abilities a specific Pokémon card have, and what each of the abilities do, we use Description Files. We have three types of description files: cards, deck, and abilities.


Abilities Description File:

As the name suggests, the file will describe the abilities. Each line will contain a description of an ability. It usually has the name, the damage, and specifies if it a single, or multiple target.

Here is an important note: since each line gives a description of an ability, we store each of those lines in an array of Strings which allow us to access any of these lines faster and the index of this array will serve us as our ability primary key.

Cards Description File: 

This file contains the description of all cards used in game.

A Pokémon card is usually described by the following attributes: the name, Stage level (basic or stage-one), type, amount of hit points, retreat cost if there is any, and the list of abilities associated with the cost, and the ability primary key for each of them.
A Trainer card is described by the following attributes: the name, and the ability.
An Energy card is described by the following attribute: the energy Type.

Here is an important note: each line is stored in an array for the same reasons as the Abilities Description File. The index will serve us as the card primary key which will be useful for our deck description files.

Deck Description File:

This file will indicate which Pokémon cards to create in a specific order. Each line in this file contains a number. This number is our card primary key to our array created from our Cards Description File. This will allow to build a stack of cards which is essentially creating a deck of cards.

You may find all these files can be found under directory [`./src/main/resources/`](https://github.com/laihaotao/COMP354/tree/master/src/main/resources).


#### Parser

In order to get the computer to read the description files and create cards based on that information. Therefore, we need a program to read the files, store the data in a structural way to make it easy to process. Any program that shares this purpose is called a parser. Since we have 3 kinds of description files, we need 3 different parsers. The following diagram show the detail of the parser design:

<img src="https://github.com/laihaotao/COMP354/blob/master/img/parser.png?raw=true" alt="parser_detail">

![](https://github.com/laihaotao/COMP354/blob/master/img/Parser.png)

###### Ability Parser

The first step is passing the [abilities.txt](https://github.com/laihaotao/COMP354/blob/master/src/main/resources/abilities.txt) file into the [LanguageTokenizer](https://github.com/laihaotao/COMP354/blob/master/src/main/java/parser/tokenizer/LanguageTokenizer.java). The language tokenizer goes through the file one line at a time and separates the lines into a series of tokens. 

Note: Tokens are the various Java program elements which are identified by the compiler. A token is the smallest element of a program that is meaningful to the compiler. Tokens supported in Java include keywords, variables, constants, special characters, operations etc. Source: http://ecomputernotes.com/java/what-is-java-language/what-is-java-tokens

For example, 

`Circle Circuit:dam:target:opponent-active:20,dam:target:opponent-active:20*count[target:your-bench]`

Will be parsed as 

![This series of tokens](https://github.com/laihaotao/COMP354/blob/master/img/TokenExample.png?raw=true)

Once every line in abilities.txt has been parsed to a series of tokens, [AbilityParser.java](https://github.com/laihaotao/COMP354/blob/master/src/main/java/parser/abilities/AbilitiesParser.java) takes the tokens and creates an [AbilityTemplate](https://github.com/laihaotao/COMP354/blob/master/src/main/java/parser/abilities/AbilityTemplate.java) instance for each ability. The ability template contains a list of [AbilityPart](https://github.com/laihaotao/COMP354/blob/master/src/main/java/parser/abilities/AbilityPart.java) instances to represent each "sub" ability in the ability. For example, the Circle Circuit ability (shown above) will have an ability template containing two "sub" abilities as it has two "dam" parts, one of them has a value of 20 and the other has a multiplication of 20 and the number Pokémon in your bench.

![](https://github.com/laihaotao/COMP354/blob/master/img/AbilityPartExample.png?raw=true)

Each Ability Part contains a series of [Property](https://github.com/laihaotao/COMP354/blob/master/src/main/java/parser/commons/Property.java) instances that contains information such as the target, a destination and tokens.

In the example above,  each "dam" part contains a property for the Target and one for the Amount.

The AbilityTemplate instances are then attached to [Ability](https://github.com/laihaotao/COMP354/blob/master/src/main/java/card/Ability.java) instances when it's time to link them to the cards. 

Each ability that I load from file is a new AbilityTemplate instance (ex: new AbilityTemplate()). Those ability templates are then attached to Ability instances in the CardParser along with the cost


###### Card Parser

Before explaining how the Card Parser works, let's see what a line from the cards description file looks like:

> `Pikachu:pokemon:cat:basic:cat:lightning:60:retreat:cat:colorless:1:attacks:cat:colorless:1:5,cat:colorless:2:6`

Here is the explanation of that line:

> Pikachu is a basic Pokemon which is a lightning type and has 60 HP. It retreats for the cost of 1 colorless energy. It has two attacks. The first attack takes 1 colorless energy and the description is associated with 5th line of abilities.txt. The second attack takes 2 colorless energy which is described on line 6 of abilities.txt.

The information we would like to get from that line is following:

```
PokemonCard {
name: Pikachu
stage: basic;
type: lightning;
hp: 60;
retreat: EnergyCost{colorless=1, water=0, lightning=0, psychic=0, fight=0};
Nuzzle: EnergyCost{colorless=1, water=0, lightning=0, psychic=0, fight=0};
Quick Attack: EnergyCost{colorless=2, water=0, lightning=0, psychic=0, fight=0};
}
```

In order to achieve that, we designed the [`CardParser.java`](https://github.com/laihaotao/COMP354/blob/master/src/main/java/parser/cards/CardParser.java) class as the following UML shown:

<img src="https://github.com/laihaotao/COMP354/blob/master/img/cardparser_unl.png?raw=true" width="450" alt="cardparser">

There are three fields and three methods:

- `logger`. It is just used for log4j to output message only for debug purpose;
- `br`. It is the BufferedReader object that used to read the description file;
- `cardMap`. It is a map that takes an integer as key and a card corresponding to that key as value. This map will be used by the `DeckParser.java` which will be explained later.
- `getCardMap()`. Only an accessor for the cardMap.
- `buildCard()`. When the CardParser created this method will be called in the constructor of CardParser. It is used to parse all cards in the cards description file.
- `createCard()`. The parse job is doing here, it is a private and a core method that used by the `buildCard(`) which will set the value reading from the file to the card object.

###### Deck Parser

The [`DeckParser.java`](https://github.com/laihaotao/COMP354/blob/master/src/main/java/parser/cards/DeckParser.java) should be the easiest one among all the three parsers.

Since each line in the deck's description file is an index to a card. Basically, the job for the deck parser is to read the index and find the card. Finally, return a list of the cards following the exact order in the file. The UML of the [`DeckParser.java`](https://github.com/laihaotao/COMP354/blob/master/src/main/java/parser/cards/DeckParser.java) is shown following:

<img src="https://github.com/laihaotao/COMP354/blob/master/img/deckparser_uml.png?raw=true" width="450" alt="deckparser_uml">

It contains three fields and two methods:

- `deck`. It is exactly the list of cards described by the deck file;
- `br`. It is the BufferedReader object that used to read the description file;
- `cardParser`. It is the parser we used to parse the card description file;
- `getDeck()`. An accessor of variable deck;
- `buildDeck()`. It uses to get a copy of the corresponding card specified by the key in deck file.

#### UI Components

In this project, we are using `JavaFx` as the GUI framework. All components we used is provided by that framework. The idea of building the GUI is that we use a bunch of views to represent different objects, the hierarchical diagram of our project is shown following:

<img src="https://github.com/laihaotao/COMP354/blob/master/img/uiview.png?raw=true" width="450" alt="ui_view">

Here is a [link](https://github.com/laihaotao/COMP354/tree/master/src/main/java/ui) to the code in the UI package.


# OverView

According to the requirement and rule, we can abstract the them into the following figure:

<img src="https://github.com/laihaotao/COMP354/blob/master/img/overview.png" width="450" alt="overview">

The steps described above are simple and easy to understand except the "player turn" part. In this part, we need to follow the [rule](https://github.com/laihaotao/COMP354/wiki/Rule#parts-of-a-turn) specification executing the following processes:

<img src="https://github.com/laihaotao/COMP354/blob/master/img/playturn.png" width="450" alt="playerturn">

In order to achieve the goal, we plan to split the whole game into several modules as follow:

<img src="https://github.com/laihaotao/COMP354/blob/master/img/classrelation.png" width="450" alt="classrelation">

As you see, each triangle represents a module. Each module can be a single class or a package contains more than one class. In the following section, we are going to discuss them one by one.

## Card

## Game Controller

## Description file

Since there is a card game, of course, we need cards to play. So there must a file to list all the available card in the game and what can that card do. The file used to give the card specification is referred as Cards Description File. According to the [rule](https://github.com/laihaotao/COMP354/wiki/Rule), there are three different types of card. Each of them with different abilities, it is the Abilities Description File's responsibility to detail each kind of ability. With the same logic, the Deck Description File lists an amount of cards in order.

In that 3 types of description file, each item in cards description file has an index to link an item in cards description file which has an index to link to an item of abilities description file. All these files can be found under directory [`./src/main/resources/`](https://github.com/laihaotao/COMP354/tree/master/src/main/resources).

## Parser

In order to get the useful information stored in the description files, we need a program to parse the files and create a data structure that stores the critical information for the further processing. The program can do that job is referred as the parser. Since we have 3 kinds of description file, so we need 3 parsers.

### Ability Parser

### Card Parser

Before we go into the Card Parser, let's see what the cards description file looks like:

> Pikachu\:pokemon\:cat\:basic\:cat\:lightning\:60\:retreat\:cat\:colorless\:1\:attacks\:cat\:colorless\:1\:5,cat\:colorless\:2\:6

Here is the explanation of that line:

> Pikachu is a basic Pokemon with is a lightning type and has 60 HP. It retreats for the cost of 1 colorless energy. It has two attacks, the first taking 1 colorless energy and being described on line 5 of abilities.txt, and the second taking 2 colorless energy and being described on line 6 of abilities.txt.

<img src="https://github.com/laihaotao/COMP354/blob/master/img/cardparser_uml.png" width="450" alt="cardparser">

### Deck Parser

## UI Components


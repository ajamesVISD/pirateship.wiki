# The Minigame package

## Overview
Minigames are processes that can run independently. Once the Player activates a Minigame, now they are communicating with that Minigame. Sending the word "exit" takes them back out of it and back to moving around in the World.

Minigames give programmers the chance to create standalone programs that show off their skills and creativity.

## How Minigames work
Here is how the Player and the Minigame communicate:

Let's assume that the Player enters a Location and sees that several Minigames are available:

    20Q: I'll pick a number between 1 and 1,000. You have 20 questions to guess it.
    CrazyChess: Rules? Strategies? Who needs 'em!
    JotD: Joke of the Day.
    TopNews: The top headlines from Google News

The user types "20Q" to start 20 Questions. Now 20 Questions starts up:

    20Q> I am thinking of a number from 1 to 1,000. What number do you guess?
    500
    20Q> 500 is too low. Guess again.
    750
    20Q> 750 is too high. Guess again.

And so on. The user and 20Q talk back and forth, including winning or losing or playing again, until the user types:
    exit
    20Q> Thanks for playing, you mind reader you!

And we are back into our Location.

## How to create a Minigame in two classes
To make your Minigame available to the World, you need to create two files: the minigame itself, and the minigame factory.

Let's take the case of a hypothetical Minigame called CrazyChess. CrazyChess plays a game of chess against the human opponent, printing out the board at each turn. It also plays ridiculous moves and offers random commentary about its "strategy."

To make this masterpiece, we will want to create a class called CrazyChess. It implements the Minigame interface. By implementing this interface, you ensure that Pirateship can pass the user input on to CrazyChess and handle the responses that CrazyChess sends back.

*For now*, all of this happens through Strings. There may come a day in which the main routine and Minigame message each other with objects, so that more information can be piped in and out. But for now we will rely on Strings.

Once we've written CrazyChess, we need to create a CrazyChessFactory class. This class returns information about the Minigame, information that never changes from one instance to the other. It also has a method that can return an instance of CrazyChess so the game can interact with it.

### The MinigameFactory interface:

> public String getName();

> public String getFullName();

> public String getDescription();

> public Minigame newGame();

These methods never vary from one instance of the Minigame to another. This lets us retrieve information about the Minigame without having to make an instance of it. (Why not static methods? Interfaces cannot specify static methods, and we want to rely on interfaces.)

Let's look at some code for CrazyChessFactory:

    public class CrazyChessFactory implements MinigameFactory

    public String getName()  {
        return "CrazyChess";
    }

    public String getFullName() {
        return "Crazy Chess 2125: The Chess Game of the Future!";  
    }

    public String getDescription() {
        return "A game of almost random chess, with commentary and insults.";
    }
	
    public Minigame newGame() {
        return new CrazyChess();
    }

The CrazyChessFactory is useful in advertising the CrazyChess service and, on the user's invocation, returning an instance of CrazyChess.
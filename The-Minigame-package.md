# The Minigame package

## Overview
First of all, the name of this package is deceptive. What we're really talking about is a runtime within the main runtime. We could make something fairly serious with this framework: e.g., a bulletin board system. In that context, a "minigame" could be an update from a weather service.

But "minigame" is an easy metaphor to grasp. Let's say you sail over to a beach and you see a skeleton seated at a chessboard. The system offers that you could play a game of CrazyChess against the skeleton. If you type the accessor ("play chess"), now CrazyChess grabs the message stream with the player. Perhaps when you on the beach if you type "east" you could go to a cabin, for instance. This is not true any more. Now user input goes to CrazyChess, and CrazyChess gets to send its output to the user.

The magic word is always "exit;" that returns us to the main environment.

The intent is to give programmers who are not interested in the system architecture a chance to inject some of their programs into the environment.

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
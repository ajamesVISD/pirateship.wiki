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

So that is how the Minigame works from the user's perspective. Now let's make 20 Questions.

## How to create a Minigame in two classes
To make your Minigame available to the World, you need to create two files: the minigame itself, and the minigame factory. The minigame is the game; the factory is an object that can make an instance of the game. (We'll see why we need both shortly.)

We want to be able to keep a list of the Minigames available

First, we will make a class called TwentyQuestions.java.

Any Minigame has to implement the Minigame interface. Let's look at that interface:

```java
package org.vashonsd.pirateship.minigame;

/**
 * @author andy
 * The Minigame interface describes the behaviors of anything that can work as a Minigame in our world.
 * 
 * Minigames are like processes that run within the main process of the game. Once the Player decides to 
 * Run a minigame, the text commands are now piped into the Minigame and consumed there.
 * 
 * This means that Minigames need to be able to quit gracefully, returning an exit message. They cannot
 * grab control of the interface and never let it go.
 */


public interface Minigame {
  /*
   * Run starts up the Minigame. It should return a String to announce its starting up; this may
   * be displayed back to the user. This is the only responsibility of this method.
   * 
   * For the example of CrazyChess, the Minigame might return "Welcome to CrazyChess! Let's get started!",
   * then display the opening board and say "You go first! What's your move?"
   * 
   */
  public String Run();
  
  
  /*
   * The "prompt" in getPrompt is what will be displayed in the chat with the user. 
   * 
   * While playing CrazyChess, the user might want to see a response like:
   * 
   * CrazyChess: "I resign! Do you want to play again? (y/n)"
   * 
   * the "CrazyChess" part of that line is the prompt. The game engine will handle adding it to the
   * start of the line.
   */
  public String getPrompt();
  
  
  
  /*
   * This is the entry point for commands to reach the minigame. This of this as the user input; the return
   * value is the output.
   * 
   * For example, in CrazyChess, expect to receive something like "B>e4" (Bishop to the square at e4).
   * 
   * The return value might be a string representing the board, with CrazyChess' move and bizarre messages.
   */
  public String Handle(String s);
  
  
  
  /*
   * This sends control back to the main environment, along with one last message.
   * 
   * CrazyChess might return:
   * 
   * "Well, that was something! Thanks for playing!"
   */
  public String Exit();
}
```

So, four methods. Two of them, Run() and Exit(), return Strings at the start and the end of the Minigame. (They could also be used to set up the game and clean it up, but not necessarily.) GetPrompt() is even simpler: It just returns the characters to put at the beginning of each response from the Minigame.

It's Handle() that does all the work. It takes in a String and sends a String back. What happens in between is up to you: It can roll dice, query the internet, think up a bizarre chess move, whatever you want. The only constrain is: It has to be able to take in a String and return a String.

Let's look at the code for the real TwentyQuestions implementation:

```java
package org.vashonsd.pirateship.minigame;

import java.util.Random;

public class TwentyQuestions implements Minigame {
	private int theNumber;
	private int guessesLeft;
	
	public TwentyQuestions() {
		super();
		setUpGame();
	}
	
	private void setUpGame() {
		Random rnd = new Random();
		theNumber = rnd.nextInt(1000) + 1;
		guessesLeft = 20;
	}

	public String Run() {
		return "I am thinking of a number from 1 to 1,000. What number do you guess?";
	}

	public String Request(String s) {
		int g;
		try {
			g = Integer.parseInt(s);
		} catch (NumberFormatException err) {
			return "Sorry, you have to enter a number.";
		}

		if (!(g > 0 && g<1001)) {
			return "Your number has to be from 1 to 1,000.";
		} else if (g == theNumber) {
				setUpGame(); //With this game over, we reset the random in case the player wants to play again.
				return s + " is correct! I've already thought of another number...";
		}
		
		String response = "";
		//Now we know we have a valid number that is not the number. So:
		guessesLeft--;
		if (g < theNumber) {
			response = s + " is too low.";
		} else if (g > theNumber) {
			response = s + " is too high.";
		}
		
		//If we've run out of guesses, we announce the sad result and run the game again.
		//Otherwise, we tack on the number of guesses left.
		if (guessesLeft < 1) {
			setUpGame();
			response += "\nYou have run out of guesses! Let's play again.";
		} else {
			response += "\nYou have " + guessesLeft + " guesses left.";
		}
		return response;
	}

	public String Exit() {
	    return "Thanks for playing, you mind reader you.";
	}

	public String getPrompt() {
	    return "20Q";
	}
}
```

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
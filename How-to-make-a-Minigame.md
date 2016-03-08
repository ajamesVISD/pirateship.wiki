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

## A sample Minigame: 20 Questions
To make your Minigame available to the World, you need to create two files: the minigame itself, and the minigame factory. The minigame is the game; the factory is an object that can make an instance of the game. (We'll see why we need both shortly.)

We want to be able to keep a list of the Minigames available

First, we will make a class called `TwentyQuestions.java`.

### The Minigame interface
Any Minigame has to implement the Minigame interface. Let's look at that interface:

```java
package org.vashonsd.pirateship.minigame;

public interface Minigame {
  /*
   * Run starts up the Minigame. It should return a String to announce its starting up; this may
   * be displayed back to the user. This is the only responsibility of this method.
   */
  public String Run();
  
  /*
   * The "prompt" in getPrompt is what will be displayed in the chat with the user. 
   */
  public String getPrompt();
  
  /*
   * This is the entry point for commands to reach the minigame. This of this as the user input; the return
   * value is the output.
   */
  public String Handle(String s);
  
  /*
   * This sends control back to the main environment, along with one last message.
   */
  public String Exit();
}
```

So, four methods. Two of them, `Run()` and `Exit()`, return Strings at the start and the end of the Minigame. (They could also be used to set up the game and clean it up, but not necessarily.) `GetPrompt()` is even simpler: It just returns the characters to put at the beginning of each response from the Minigame.

It's `Handle()` that does all the work. It takes in a String and sends a String back. What happens in between is up to you: It can roll dice, query the internet, think up a bizarre chess move, whatever you want. The only constraint is: It has to be able to take in a String and return a String.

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

Try to spot the four methods (`Run()`, `GetPrompt()`, `Handle()` and `Exit()`) that are needed for TwentyQuestions to implement the Minigame interface. Because 20 Questions is a fairly simple game, we can get most of the game code into the Handle method. A more complex game would probably need `Handle()` to call another private method. 

### The MinigameFactory interface

When we go to put a Minigame into a location, we can't put an instance of the game. That instance would already be running and have its own state, which we don't want. When we get to the Location, we want to be able to call a class that *produces* a Minigame when we need it.

So each Minigame needs its own factory. To create one, make a class that implements the MinigameFactory interface. Here are the methods of that interface:

```java
public String getName();

public String getFullName();

public String getDescription();

public Minigame newGame();
```

That's four methods that all consume nothing and return Strings. Read the code for more details on what each one does.

Here is the factory for 20 Questions:

```java
package org.vashonsd.pirateship.minigame;

public class TwentyQuestionsFactory implements MinigameFactory {

	public String getName() {
		return "20Q";
	}

	public String getFullName() {
		return "Twenty Questions";
	}

	public String getDescription() {
		return "I'll pick a number between 1 and 1,000. You have 20 questions to guess it.";
	}

	public Minigame newGame() {
		return new TwentyQuestions();
	}
}
```

This advertises the Minigame to the player and has a method, `newGame()`, for producing an instance of it.

### Testing your minigame
There are a couple of other classes in the package that load up Minigames and run them (look at `MinigameRuntime.java` and `MinigameRunner.java` if you're curious). But to try out your Minigame, the one you should look at is in `Registry.java`.

`Registry` is a class that keeps the list of Minigames available and produces that list, in String format, when needed. Here is the chunk of code where the Minigames live:

```java
	private void enrollMinigames() {
		minigames.add(new TwentyQuestionsFactory());
	}
```

That's it, that one line.

To conduct the test, run the `MinigameRunner.java` file. It will take care of the rest.

## Quick Summary
To make a Minigame, you need to:
* Create a class that implements the Minigame interface;
* Create a class that implements the MinigameFactory interface;
* Add a line to the `enrollMinigame()` method in the `Registry.java` class;
* Run the `MinigameRunner.java` class.
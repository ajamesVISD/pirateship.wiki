We're going to make something that can be a part of our world, and we're going to make the methods (Commands) that can act on it. When we're done, we'll probably find we've made commands that other things can use or not use.

### Making the fabled baguette

Let's say we want to make a baguette. We want to be able to do the following:

    eat baguette

    admire baguette

    examine baguette

We'll get to the commands in a moment. First we create a Baguette class, which will extend the basic Actor class:

Here's a first draft:

```java
public class Baguette extends Actor {
	
	public Baguette() {
		super("baguette", "baguette", "This baguette looks delicious.", "You see a baguette.");
	}
}
```

`super()` calls on the constructor of the Actor class, which looks like this:

public Actor(String name, String typeName, String description, String splash) {
    commands = new HashMap<String, Command>();
    inventory = new Inventory();
    this.name = name;
    this.typeName = typeName;
    this.description = description;
    this.splashText = splash;
    this.id = name;
}

There's not much going on here, but what is there is important. The `commands` HashMap and `inventory` object are part of the engine. Every Actor in the world must have a name, typeName, description and splashText (the text you read when you first meet this Actor).

Very important: **Every subclass of Actor must call on this constructor by calling `super(name, typeName, description, splash)` right away.** Without this call, your subclass will not work and the game will throw errors.

Notice that our Baguette constructor calls the same four values for every baguette no matter what. This may be okay. On the other hand, we may want to decide on a different way to describe our baguette, or this particular baguette. So we overload the constructor. We can do this, as long as that overloaded version also calls on super():

```java
public Baguette(String name, String description, String splash) {
    super(name, "baguette", description, splash);
}
```

Why don't we ask for the typeName as a parameter? Because every baguette is a baguette; that's what this whole typeName business is about. That means that even if we have "Chester the Baguette" or the baguette changes its name to "half-eaten baguette," we can still rely on the typeName to simply type "examine baguette." **You should be very reluctant to let the typeName be passed as a parameter.**

Our Baguette class so far:

```java
public class Baguette extends Actor {

    public Baguette() {
        super("baguette", "baguette", "This baguette looks delicious.", "You see a baguette.");
    }
	
    public Baguette(String name, String description, String splash) {
        super(name, "baguette", description, splash);
    }

}
```

Now, we may decide to create new behaviors for a baguette than just sitting there providing descriptions. We may decide that we can eat a baguette, and that doing so lowers its health until it turns, first, into a half-eaten baguette, then into "baguette crumbs." So we may want to set the health of the baguette to a certain number, then let the Eat command lower the baguette's health (more on that in a moment). But if we have to set the health, let's not do it in two places. I recommend creating a common method that both can call on and have it set the basics there:

```java
protected void setUp() {
    this.maxHealth = 20;
    this.health = maxHealth;
}
```

Then have both constructors call on setUp(). This will be important when we start adding Commands to the baguette; we don't want one constructor enrolling commands, and another not, or enrolling different commands. So now we have our Baguette class built. Just for fun, let's include some methods that will be helpful when we want to eat our baguette:

```java
public class Baguette extends Actor {
	
    public Baguette() {
        super("baguette", "baguette", "This baguette looks delicious.", "You see a baguette.");
	    setUp();
    }
		
    public Baguette(String name, String description, String splash) {
        super(name, "baguette", description, splash);
        setUp();
    }
		
    protected void setUp() {
        this.maxHealth = 20;
        this.health = maxHealth;
    }

    @Override
    public void changeHealth(int n) {
        this.health += n;
        checkHealth();
    }

    protected void checkHealth() {
        if (health < 0) {
	    this.name = "baguette crumbs";
	    this.description = "What once was a delicious baguette.";
	}
	if (health < 20) {
	    this.name = "a half-eaten baguette";
	    this.description = "A baguette. It is half-eaten.";
	}
	if (health > maxHealth) {
	    health = maxHealth;
	}
    }
}
```

### You can examine your baguette and eat it, too

We want to examine this baguette. This method is already written for you, but just for kicks, let's pretend it isn't.

Commands live in the commands package. They extend the Command class. So let's do it this way:

```java
public class Examine extends Command {

	public Examine() {
		super();
	}

	@Override
	public Response execute(Actor i, Player from) {
	}
}
```

Not much going on here. Just as with the Actor sub-classes, we must call on super() in the constructor here if everything else is going to work.

In a moment we'll attach this command to the baguette so that all baguettes are examine-able. But first, we must do two important tasks: We must add some keywords for this command, and we must write what the command does.

First, to add keywords, use the addKeyword(String s) method and put these calls in the constructor. Let's add:

```java
	public Examine() {
		super();
		this.addKeyword("examine");
		this.addKeyword("look at");
	}
```

This means that "examine ____" and "look at ____" will get the same result.

Now we must set up the `execute()` method. When it is time to examine the baguette, this method will be handed two objects to act on: the Player who is doing the examining, and the Baguette instance which is being examined. This is how all Commands' `execute()` method will be called: With the player that issued the command, and the object being acted on.

`Execute()` is expected to return a Response, which is a type that is in the Interactions package. So make a new Response, then set its text to whatever you want. In this case, we'll set it to the description of the baguette in question:

```java
	public Response execute(Actor obj, Player player) {
		Response r = new Response();
		r.setText(obj.getDescription());
		return r;
	}
```

We didn't even need the Player that time. Other commands that heal the player, or give the player an object, or need the player's name, will have that object so it can call its public methods (example in a moment).

Now, we can `Examine`:

```java
public class Examine extends Command {

	public Examine() {
		super();
		this.addKeyword("examine");
		this.addKeyword("look at");
	}

	@Override
	public Response execute(Actor i, Player from) {
		Response r = new Response();
		r.setText(i.getDescription());
		return r;
	}
}
```

Just to beat this to death, now we have a Command object that, when we attach it to an Actor, will cause that Actor to answer to "examine [Actor]" or "look at [Actor]" by returning the Actor's description. 

So now let's put it on the baguette.

### The final wiring

Remember that we decided to have two ways to create a baguette. For that reason, we made a method they hold in common, `setUp()`. In that method we will enroll the Examine method:

```java
public class Baguette extends Actor {
	
    public Baguette() {
        super("baguette", "baguette", "This baguette looks delicious.", "You see a baguette.");
	    setUp();
    }
		
    public Baguette(String name, String description, String splash) {
        super(name, "baguette", description, splash);
        setUp();
    }
		
    protected void setUp() {
        this.maxHealth = 20;
        this.health = maxHealth;
        enrollCommand(new Examine());
    }

    @Override
    public void changeHealth(int n) {
        this.health += n;
        checkHealth();
    }

    protected void checkHealth() {
        if (health < 0) {
	    this.name = "baguette crumbs";
	    this.description = "What once was a delicious baguette.";
	}
	if (health < 20) {
	    this.name = "a half-eaten baguette";
	    this.description = "A baguette. It is half-eaten.";
	}
	if (health > maxHealth) {
	    health = maxHealth;
	}
    }
}
```

The `enrollCommand()` method ensures that "examine" and "look at" are in the baguette's dictionary, so the baguette will respond the them as the Command described.

How would we Eat a baguette?

For the moment, this is an exercise to be finished. Let's see.
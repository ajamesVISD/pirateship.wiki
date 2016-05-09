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
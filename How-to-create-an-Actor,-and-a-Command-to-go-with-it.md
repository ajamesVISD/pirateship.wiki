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
		super("baguette", "This baguette looks delicious.", "You see a baguette.");
	}
}
```

`super()` calls on the constructor of the Actor class, which looks like this:

public Actor(String name, String description, String splash) {
    commands = new HashMap<String, Command>();
    inventory = new Inventory();
    this.description = description;
    this.splashText = splash;
    this.name = name;
    this.id = name;
}

There's not much going on here, but what is there is important. The `commands` HashMap and `inventory` object are part of the engine. Every Actor in the world must have a name, description and splashText (the text you read when you first meet this Actor).

Very important: **Every subclass of Actor must call on this constructor by calling `super(name, decription, splash)` right away.** Without this call, your subclass will not work and the game will throw errors.

Notice that our Baguette constructor calls the same three values for every baguette no matter what. This may be okay. On the other hand, we may want to decide on a different way to describe our baguette, or this particular baguette. So we overload the constructor. We can do this, as long as that overloaded version also calls on super():

```java
public Baguette(String name, String description, String splash) {
    super(name, description, splash);
}
```

Our Baguette class so far:

```java
public class Baguette extends Actor {

    public Baguette() {
        super("baguette", "This baguette looks delicious.", "You see a baguette.");
        setUp();
    }
	
    public Baguette(String name, String description, String splash) {
        super(name, description, splash);
        setUp();
    }

}
```
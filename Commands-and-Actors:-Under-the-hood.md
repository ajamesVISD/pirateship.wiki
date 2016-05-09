Actors represent the nouns in this world. Commands represent the actions that can be performed on their nouns — the verbs.

In this model, the nouns carry with them the set of verbs that can be performed on them. This lets us reuse verbs, so that we don't have to write a simple _examine_ method 85 times for 85 different entities. Instead, we define what _examine_ does with any actor, then we let that actor keep that verb in its own toolkit, along with all the others it is willing to allow.

When we parse an incoming message, the parser looks through a list of the actors that may be able to handle that message. When it finds that actor, is snips off the rest of the sentence (the "verb"), then sends that rest to the actor's handle method:

```java
public Response handle(Request req) {
    String verb = req.getVerb();
    if (commands.containsKey(verb)) {
	return commands.get(verb).execute(this, req.getFrom());
	} else {
	    return new Response(handleOtherwise(verb));
    }
}
```

What is that `handleOtherwise()`? In the Actor class, it's simple:

```java
protected String handleOtherwise(String verb) {
    return "I don't know how to " + verb + " a " + this.name + ".";
```

You can override this to handle specific interactions that may not work well with reusable commands. The Minigame class does this quite a bit, for example. This doesn't mean you can't register common commands; you can. It does mean that when it falls through that list of common commands, it relies on handleOtherwise.

The Request object, at the moment, is merely a holder for the text response to be sent to the player. It also has the very important keepAlive attribute, which is `null` by default.
	
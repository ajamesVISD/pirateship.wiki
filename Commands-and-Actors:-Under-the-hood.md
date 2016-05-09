Actors represent the nouns in this world. Commands represent the actions that can be performed on their nouns — the verbs.

In this model, the nouns carry with them the set of verbs that can be performed on them. This lets us reuse verbs, so that we don't have to write a simple _examine_ method 85 times for 85 different entities. Instead, we define what _examine_ does with any actor, then we let that actor keep that verb in its own toolkit, along with all the others it is willing to allow.

When we parse an incoming message, the parser looks through a list of the actors that may be able to handle that message. When it finds that actor, is snips off the rest of the sentence (the "verb"), then sends that rest to the actor's handle method:

````java
public Response handle(Request req) {
    String verb = req.getVerb();
        if (commands.containsKey(verb)) {
	    return commands.get(verb).execute(this, req.getFrom());
	    } else {
		return new Response(defaultResponse(verb));
	    }
}
```



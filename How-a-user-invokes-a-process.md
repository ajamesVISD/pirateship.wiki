First of all, for every player there is a different list of commands available at any given time. Of course, this changes in context. Who can eat a baguette in a room without a baguette? But also we may want to change commands per player. A player with a portable microwave can microwave a baguette; a player without one cannot.

So the game engine expects the player to be able to return this list of available commands. We will talk in a moment about how to figure this list of commands per player in context. For now, just assume we magically possess the list we need.

What are these commands? How does the game engine invoke them? Let's think this through slowly, using `eat baguette` as an example.

Assume we have a way of delivering a command to the game engine, along with the id of the player who sent it. Here is what happens:

* The game engine fetches the list of available commands from the user.
* The game engine uses the list, first to find the direct object (`baguette`), or target of the 



The user types a command, with arguments trailing after it.

Every one of the user's commands needs a matching process that can handle it. Once the router matches the user's command to a process, it makes a Handler object which matches the user, the running process, and a direct object for the process.

Example:

    examine book

The router grabs the `examine` process and goes looking for a direct object. It scans through all the objects in the room and finds `book`. If the book includes `examine` among the processes it can take part in, then the router constructs this Handler:

* subject: player
* process: `examine`
* object: book

In fact, it's not quite so simple. We don't simply attach the user to the Handler; we attach a representation of the user's state. And a representation of the direct object's state. And a representation of the location's state. 

So now:

* subject: player
* subjectState: player.playerState
* process: `examine`
* object: book
* objectState: book.objectState

Why such an enormous construct, just to get the result of examining a book? Why not just tell the main process of the game engine that when the user types "examine [object]" just fetch the description of [object] and print it to the screen?

Well, we have to be able to handle much trickier commands, including those with side effects. For example:

    destroy book
    
Even supposing we succeed right away, what happens next? The book needs to change its representation, so that the next time we `examine` it, it says:

    The charred ruins of a book. It is impossible to tell what secrets it once held.

Now, can we encode the "destroy" command directly into the main Game object? Only if we're willing to hard-code the result of every possible outcome of the "destroy" command on every possible object in the game. If we want to introduce another object, we'll have to rewrite and recompile the main Game class. This is a classic example of unsustainable design.

The book has to be the keeper of the information about what happens to it when you `destroy` it. So perhaps on the `Book` class we add a method called `destroy()`, and the Game has to check for that method and invoke it as needed.

But this is still not sustainable. We have to hard-code that check into the Game class, and somehow check every object in the Location to see if it has a `destroy` method. Since Java does not allow us to examine the code representation of an object (at least not in an easy or safe way), this is either impossible or ugly. So do we have to go to every object and add a `destroy()` method, even if that object cannot be destroyed?

Also: Once we've destroyed the book, what is its `destroy` method now? It doesn't have one. You can't destroy it any more than you have already.

What if the book is inside a locked case? We can see it, but we can't `destroy` it. But what if we unlock the case? Now we can `destroy` it.

In other words, we need to be able to change the `destroy` behavior for the book _at runtime_.

The proposed architecture is: We give everything to the handler and let the handler figure it out. The handler makes all the manipulations to the state of the player and the state of the object. Then this gets handed back to their respective objects to be dealt with.

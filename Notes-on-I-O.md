Java has a huge library for dealing with I/O. Its basic structure is of interfaces that subclass other interfaces.

For pirateship, we want I/O to behave the same way no matter where the traffic is coming from or headed to. Let's talk about input first:

# Input
We want an object that can do the following:

Do the work of getting input from whatever source it is getting it from (console, XMPP, file).
Turn that input into an object in the format that pirateship will know how to deal with. Let's call it an InboundMessage. It has:

- The internal ID of the Player.
- The text of the input.
- The timestamp of the message (just in case we need to put the messages in order by when they were issued.)

We will use the ObjectInput interface. Anything that implements this interface behaves in predictable ways.

First, the ObjectInput interface implements the AutoCloseable interface, which has one method:

```java
void close() throws Exception
```

It also implements the `DataInput` interface, which implements a lot of methods, one for each kind of primitive it reads (double, int, boolean, char, etc). This is the basic engine of Java's input, and let's not worry about how it works for now.


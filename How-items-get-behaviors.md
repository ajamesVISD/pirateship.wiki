Think of a car. What can a car do?

* Spin its wheels
* Change the direction and intensity of spin
* Control the temperature inside its own cabin
* Clear water off its own windshield
* Carry a license plate with the identifier.

and hundreds of other things.

Now, not to become philosophical, but when do we start to have a car? If we heap up the wheel-spinner (the engine), the temperature controller, the water-clearer, the license plate, etc., we still don't have a car.

But if we have a chassis — just the metal frame for the car, and we put some wheels on it, people will say: "That's a car," even if it's a car without an engine, etc.

A chassis isn't much. It's just enough to bring a car to life. But if it isn't shaped right — if there's nowhere to attach the wheels onto an axle, if there's no engine block or passenger compartment — it isn't a car. It is its shape that makes it car-like.

In the same way, an Item in Pirateship is just a holder for a lot of behaviors. It has three things:

* An id.
* A list of behaviors.
* The ability to execute those behaviors on command.

So we should be able to say (in psuedocode):

    make new baquette b
    give b the 'delicious' edible behavior
    give b the 'turns to pile of ashes' burnable behavior
    give b the 'don't be silly' attackable behavior
    give b the description behavior with 'delicious baguette' as the description

These behaviors come complete. They keep their own state. This is important
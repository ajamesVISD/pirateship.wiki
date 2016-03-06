We are building this program on the overall pattern of [Dependency Inversion](https://en.wikipedia.org/wiki/Depende…). What does this mean? Let's try some simple language:

The programmers on this project should be able to make something — a component — for this project, and have it behave the way they want it to, *without knowing anything about how their component will be used*. This doesn't mean they don't have to make something that works; they do. But they don't have to know the details of the implementation.

Think about a kitchen with the following food providers: 
* a toaster
* a factory that makes prepared ingredients
* a delivery person who re-stocks food in the morning.

The toaster produces toast; that's all it does. The factory turns out cans of chopped tomatoes or packages of bow-tie pasta or any of a hundred ready-mades. The delivery person puts food in the refrigerators and shelves.\*



\* It is true that the delivery truck has a list of foods. In this sense the delivery person "knows" something about the kitchen. In software practice, though, this is essentially a different layer. More later.
# The Minigame package

## Overview
First of all, the name of this package is deceptive. What we're really talking about is a runtime within the main runtime. We could make something fairly serious with this framework: e.g., a bulletin board system. In that context, a "minigame" could be an update from a weather service.

But "minigame" is an easy metaphor to grasp. Let's say you sail over to a beach and you see a skeleton seated at a chessboard. The system offers that you could play a game of CrazyChess against the skeleton. If you type the accessor ("play chess"), now CrazyChess grabs the message stream with the player. Perhaps when you on the beach if you type "east" you could go to a cabin, for instance. This is not true any more. Now user input goes to CrazyChess, and CrazyChess gets to send its output to the user.

The magic word is always "exit;" that returns us to the main environment.

The intent is to give programmers who are not interested in the system architecture a chance to inject some of their programs into the environment.

## Classes
First, the Minigame interface:

> public String getName();

> public String getPublicName();

> public String getDescription();
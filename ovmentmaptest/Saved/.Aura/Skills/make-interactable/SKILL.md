---
description: "Make an actor do something when the player presses E near it, like toggling a light, showing a message or being picked up."
argument-hint: "<actor> <what should happen>"
disable-model-invocation: true
---
If no actor is named or selected, or it isn't clear what should happen, ask and stop.
Before changing anything, say what you'll change, including the player character and input mappings, and ask the user to confirm. Work on a copy of the actor unless the user says to change the original.

## 1. Input
- Find the actor's Blueprint, the player character and the project's Enhanced Input setup.
- Reuse an existing interact action if there is one. Otherwise create IA_Interact on E and add it to the mapping context the player already uses.

## 2. The interaction
- Create a Blueprint Interface BPI_Interactable with one function, Interact.
- Implement it on the actor to do what the user asked. Keep the logic simple; no timelines unless the user asked for animation.

## 3. The player side
- In the player character, on the interact input: find the nearest actor within about 2 m that implements BPI_Interactable and call Interact on it.
- Add to the character's graph; don't rewrite existing logic.

## 4. Finish
- Compile everything and fix any errors.
- Tell the user how to test it.

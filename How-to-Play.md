This single-page walkthrough shows how to use hotkeys during a game round. Many hotkeys can be considered optional for advanced or solo players, but using them helps create a readable game log and is useful for when multiple players are taking turns asynchronously.

* "Drawing an arrow" (hotkey `Shift-W`) is a handy way of indicating, in the game logs and visually in the game area, which cards are triggering the next gameplay step. For example, a player might draw an arrow (`Shift-W` to start the arrow) from [Daisy Walker: The Librarian](https://arkhamdb.com/card/01502) to [Old Book of Lore](https://arkhamdb.com/card/01531) (`Shift-W` to stop the arrow) to indicate they're using Daisy's additional action for that Tome's ability. They could then draw another arrow (`Shift-W` to start) from Old Book of Lore to another investigator (`Shift-W` to stop) to indicate which investigator will be the target of the ability. Once the action is complete, hotkey `Escape` will remove the visual arrows but keep their notation in the game log.

# Setup

RR: "Appendix III: Setting Up The Game"

1. **Choose investigators.**
    1. Set the player count with `Menu > Number of players`.
        1. If you're multi-handing, use the `Sit` button in the top bar to switch players.
    2. Placing investigator cards is automatically done by DragnCards after loading investigator decks (below).
2. **Take trauma damage/horror.**
    1. This is prompted by DragnCards after loading a scenario (below).
3. **Choose ... the lead investigator.**
    1. By default, DragnCards will set the first user in the game as the first player.
    2. In the top bar, click the `1st` dropdown next to the username to change the first player.
4. **Assemble and shuffle the investigator decks.**
    1. To load prebuilt starter decks, use `Menu > Load > Load prebuilt deck > Starter Decks`.
    2. To load custom decks from ArkhamDB or arkham.build, use `Menu > Load > Load via URL`.
    3. If you're multi-handing, `Sit` in each seat and load that player's investigator deck.
    4. DragnCards will automatically shuffle investigator decks before play begins.
    5. To shuffle manually, click the player deck's bar menu (<img src="https://upload.wikimedia.org/wikipedia/commons/1/1c/Octicons-three-bars.svg" width="10">) and choose `Shuffle`.
5. **Assemble token pool.**
    1. In DragnCards, these are handled with token hotkeys.
    2. To see a list of token hotkeys, and all other hotkeys, hold `Tab`.
6. **Assemble the chaos bag.**
    1. To load a scenario, use `Menu > Load > Load prebuilt deck`.
    2. DragnCards will prompt for starting physical and mental trauma for the current investigator.
        1. If you're multi-handing, `Sit` in each seat to set trauma for each investigator.
    3. DragnCards will prompt the lead investigator to set the scenario's difficulty.
    4. DragnCards will automatically assemble the chaos bag, viewable with hotkey `B`.
7. **Collect starting resources.**
    1. This is automatically done by DragnCards after loading the scenario (above).
8. **Draw opening hands.**
    1. This is automatically done by DragnCards after loading the scenario (above).
    2. The current player will be given the option to mulligan cards or not.
        1. If you're multi-handing, `Sit` in each seat to resolve mulligans.
9. **Read the scenario introduction...**
10. **Perform the scenario setup instructions...**
    1. This is automatically done by DragnCards during the [[scenario setup procedure|3.-Scenario-setup-procedure]].
11. **Set agenda deck.**
    1. This is automatically done by DragnCards during the scenario setup procedure.
    1. *Read the story text on agenda 1a.*
12. **Set act deck.**
    1. This is automatically done by DragnCards during the scenario setup procedure.
    1. *Read the story text on act 1a.*
13. **Place the scenario reference card next to the agenda deck.**
    1. This is automatically done by DragnCards during the scenario setup procedure.
    2. Save the game with hotkey `Ctrl + S`. Repeat this whenever you'd like, but often.
    3. To reveal a starting location, hover over the card and use hotkey `F` to flip it.
        1. DragnCards will automatically place the correct number of clues.

# Game Round

RR: "Appendix II: Timing and Gameplay"

1. **[1.0] Mythos phase**
    1. `TODO`
2. **[2.0] Investigation phase**
    1. **[2.1] Investigation phase begins.**
        1. Use hotkey `ArrowDown` to move to the next phase.
    2. **[PLAYER WINDOW]** *Players may use free triggered abilities.*
        1. Use hotkey `ArrowDown` to move to the next game step.
    3. **[2.2] Next investigator’s turn begins.** *The investigators may take their turns in any order.*
        1. If you're playing solo, your investigator's turn will automatically begin.
        2. If you're playing with multiple investigators, hover over an investigator and start their turn with hotkey `I`.
            1. The last investigator's turn will automatically start once the previous investigator's turn ends.
            2. Starting/ending turns is optional if you disable "Loop until investigators done" (hotkey `Shift + Tab`).
        3. Use hotkey `ArrowDown` to move to the next game step.
    4. **[PLAYER WINDOW]** *Players may use free triggered abilities.*
        1. Use hotkey `ArrowDown` to move to the next game step.
    5. **[2.2.1] Investigator takes an action, if able.** *During his or her turn, an investigator is permitted to take three
actions ... The three actions an investigator performs during his or her turn may be any of the [below], in any order, and may even be the same action three times in a row ... An investigator may end his or her turn early if there are no other actions he or she wishes to perform.*
        1. ***Important:** When an investigator is engaged with one or more enemies and takes an action other than to **fight**, to **evade**, or to activate a **parley** or **resign** ability, each of those enemies makes an attack of opportunity against the investigator, in the order of the investigator’s choosing.*
            1. `TODO`
        2. To indicate you're taking an action, use hotkey `.` or `>`. This will leave a note in the game log and increase the action counter in the top bar. *An action can be used to do one of the following:*
            1. ***Investigate** your location.*
                1. `TODO`
            2. ***Move** to a connecting location.*
                1. `TODO`
            3. ***Draw** (draw 1 card).*
                1. `TODO`
            4. ***Resource** (gain 1 resource).*
                1. To gain a resource, use hotkey `=` or `+`.
            5. ***Play** an asset or event card from your hand.*
                1. (RR: "Fast":) *A fast card does not cost an action to be played and is not played using the "Play" action ... Because fast cards do not cost actions to play, they do not provoke attacks of opportunity*.
                1. To play a card, hover over it and use hotkey `P`. The card's resource cost will automatically be paid from the investigator's resources. If there are not enough resources to pay in full, an "obliged to spend" reminder is added to the game log.
            6. ***Activate** an ⮕-costed ability on an in-play card you control, an in-play encounter card at your location, a card in your threat area, the current act card, or the current agenda card.*
                1. To exhaust a card, use hotkey `E`.
            7. ***Fight** an enemy at your location.*
                1. `TODO`
            8. ***Engage** an enemy at your location.*
                1. `TODO`
            9. *Attempt to **evade** an enemy engaged with you.*
                1. `TODO`
    6. **[2.2.2] Investigator's turn ends.** 
        1. If you're playing solo, hover over your investigator and end your turn with hotkey `I`.
        2. If you're playing with multiple investigators, hover over the active investigator and end their turn with hotkey `I`.
            1. DragnCards will automatically flip the investigator's mini-card to the colorless side.
        3. If there are investigators who have yet to take a turn, you'll return to **[2.2]**.
            4. Otherwise, use hotkey `ArrowDown` to move to the next phase.
    7. **[2.3] Investigation phase ends.**
3. **[3.0] Enemy phase**
    1. `TODO`
4. **[4.0] Upkeep phase**
    1. `TODO`

# Skill Test Timing

RR: "Appendix II: Timing and Gameplay"

`TODO`

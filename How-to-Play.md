This single-page walkthrough shows how to use hotkeys during a game round. Many hotkeys can be considered optional for advanced or solo players, but using them helps create a readable game log and is useful for when multiple players are taking turns asynchronously.

* "Drawing an arrow" (`Shift-W`) is a handy way of indicating, in the game logs and visually in the game area, which cards are triggering the next gameplay step. For example, a player might draw an arrow (`Shift-W` to start the arrow) from [Daisy Walker: The Librarian](https://arkhamdb.com/card/01502) to [Old Book of Lore](https://arkhamdb.com/card/01531) (`Shift-W` to stop the arrow) to indicate they're using Daisy's additional action for that Tome's ability. They could then draw another arrow (`Shift-W` to start) from Old Book of Lore to another investigator (`Shift-W` to stop) to indicate which investigator will be the target of the ability. Once the action is complete, `Escape` will remove the visual arrows but keep their notation in the game log.
* "Target card" (`T`) is another simple way of indicating which card's action you're performing.

# Setup

RR: "Appendix III: Setting Up The Game"

1. **Choose investigators.**
    1. Set the player count with `Menu > Number of players`.
        1. If multi-handing, use the `Sit` button in the top bar to switch players.
    2. DragnCards automatically places investigator cards after loading investigator decks (below).
2. **Take trauma damage/horror.**
    1. DragnCards will prompt for starting physical and mental trauma after loading a scenario (below).
3. **Choose ... the lead investigator.**
    1. DragnCards automatically sets the first user in the game as the first player.
    2. In the top bar, click the `1st` dropdown next to a username to change the first player.
4. **Assemble and shuffle the investigator decks.**
    1. To load prebuilt starter decks, use `Menu > Load > Load prebuilt deck > Starter Decks`.
    2. To load custom decks from ArkhamDB or arkham.build, use `Menu > Load > Load via URL`.
    3. If multi-handing, `Sit` in each seat and load that player's investigator deck.
    4. DragnCards automatically shuffles investigator decks during the scenario setup procedure (below).
    5. To shuffle manually, click the player deck's bar menu (<img src="https://upload.wikimedia.org/wikipedia/commons/1/1c/Octicons-three-bars.svg" width="10">) and choose `Shuffle`.
5. **Assemble token pool.**
    1. DragnCards implements the token pool as token hotkeys.
    2. To see a list of token hotkeys, and all other hotkeys, hold `Tab`.
6. **Assemble the chaos bag.**
    1. To load a scenario, use `Menu > Load > Load prebuilt deck`.
        1. If multi-handing, `Sit` in each seat to set trauma for each investigator.
    2. DragnCards will prompt the lead investigator to set the scenario's difficulty.
    3. DragnCards will prompt for starting physical and mental trauma for the current investigator.
    4. Use the default chaos bag or paste a custom one from [the Chaos Bag Editor](https://ahlcg.derwinski.pl).
    4. The chaos bag is viewable at any time with `B`.
7. **Collect starting resources.**
    1. DragnCards automatically sets starting resources after loading the scenario (above).
8. **Draw opening hands.**
    1. DragnCards automaticallys draws opening hands after loading the scenario (above).
    2. The current player will be given the option to mulligan cards or not.
        1. If multi-handing, `Sit` in each seat to resolve mulligans.
9. **Read the scenario introduction...**
10. **Perform the scenario setup instructions...**
    1. DragonCards automatically performs most [[scenario setup procedures|3.-Scenario-setup-procedure]].
11. **Set agenda deck.**
    1. DragonCards automatically sets the agenda deck during the scenario setup procedure.
    2. *Read the story text on agenda 1a.*
12. **Set act deck.**
    1. DragonCards automatically sets the act deck during the scenario setup procedure (above).
    2. *Read the story text on act 1a.*
13. **Place the scenario reference card next to the agenda deck.**
    1. DragonCards automatically does this during the during the scenario setup procedure (above).
    2. Save the game with `Ctrl + S`. Repeat this whenever you'd like, but often.
    3. To reveal a starting location, hover over the card and use `F` to flip it.
        1. DragnCards automatically places the correct number of clues.

# Game Round

RR: "Appendix II: Timing and Gameplay"

1. **[1.0] Mythos phase**
    1. ***During the first round of the game, skip the mythos phase.***
    2. **[1.1] Round begins. Mythos phase begins.**
        1. Use `ArrowDown` to move to the next game step.
    3. **[1.2] Place 1 doom on the current agenda.**
        1. DragnCards will prompt if it should automatically place 1 doom on the current agenda.
        2. To manually place 1 doom, use `3` on the top half of a card.
        3. Use `ArrowDown` to move to the next game step.
    4. **[1.3] Check doom threshold.** *Compare the total number of doom in play (on the current agenda and on each other card in play) with the doom threshold of the current agenda. If the value of doom in play equals or exceeds the doom threshold of the current agenda, the agenda deck advances. When the agenda deck advances, remove all doom from play, returning them to the token pool. Turn the current agenda over, read the story text, and follow any advancement instructions. Unless otherwise directed by the advancement instructions, the front side of the next sequential agenda card becomes the new current agenda, and the advancing agenda is simultaneously removed from the game.* 
        1. DragnCards will prompt if it should automatically advance the agenda deck.
        2. To manually remove 1 doom, use `3` on the bottom half of a card.
        3. To manually turn the current agenda over, use `F`.
        4. To manually advance the current agenda, use `G`.
        3. Use `ArrowDown` to move to the next game step.
    5. **[1.4] Each investigator draws 1 encounter card.** *In player order, each investigator draws the top card of the encounter deck, resolves any revelation abilities on the card, and follows the instructions below based on the card's type. Each time an investigator draws an encounter card, perform the following steps, in order:*
        1. *Draw the card from the encounter deck.*
            1. DragnCards will prompt, in player order, to draw an encounter card.
                1. If multi-handing, `Sit` in each seat to draw an encounter card for that investigator.
            2. To manually draw a card from the encounter deck, use `Q`.
        2. *Check for the peril keyword on the drawn card. (If the card has the peril keyword, the investigator who drew the card cannot confer with the other players. Those other players cannot play cards, trigger abilities, or commit cards to that investigator's skill test(s) while the peril encounter is resolving.)*
        3. *Resolve the revelation ability on the drawn card.*
            1. To put a card into play, use `P`.
            2. To make a skill test, see [Skill Tests](#skill-tests).
            3. To advance the current agenda, use `G`.
        4. *If the card is an **enemy**, spawn it following any spawn instruction the card bears. (A spawn instruction is any text bearing a "spawn" precursor.) If the encountered enemy has no spawn instruction, the enemy spawns engaged with the investigator encountering the
card and is placed in that investigator’s threat area. If the card is a **treachery**, place the card in the encounter discard pile unless otherwise instructed by the ability.*
            1. `TODO`
            2. To discard a card, use `X`.
        5. *If the drawn card has the surge keyword, the investigator must draw another card.* Return to **[1.4]**.a.
        6. Once all investigators are done, use `ArrowDown` to move to the next game step.
    6. **[PLAYER WINDOW]** *Players may use free triggered abilities.*
        1. Use `ArrowDown` to move to the next game step.
    7. **[1.5] Mythos phase ends.**
        1. Use `ArrowDown` to move to the next game step.
2. **[2.0] Investigation phase**
    1. **[2.1] Investigation phase begins.**
        1. Use `ArrowDown` to move to the next phase.
    2. **[PLAYER WINDOW]** *Players may use free triggered abilities.*
        1. Use `ArrowDown` to move to the next game step.
    3. **[2.2] Next investigator's turn begins.** *The investigators may take their turns in any order.*
        1. If playing solo, your investigator's turn will automatically begin.
        2. If playing with multiple investigators, hover over an investigator and start their turn with `I`.
            1. If multi-handing, `Sit` in the current investigator's seat to play their turn.
            2. The last investigator's turn will automatically start once the previous investigator's turn ends.
            3. Starting/ending turns is optional if you disable "Loop until investigators done" (`Shift + Tab`).
        3. Use `ArrowDown` to move to the next game step.
    4. **[PLAYER WINDOW]** *Players may use free triggered abilities.*
        1. Use `ArrowDown` to move to the next game step.
    5. **[2.2.1] Investigator takes an action, if able.** *During his or her turn, an investigator is permitted to take three
actions ... The three actions an investigator performs during his or her turn may be any of the [below], in any order, and may even be the same action three times in a row ... An investigator may end his or her turn early if there are no other actions he or she wishes to perform.*
        1. ***Important:** When an investigator is engaged with one or more enemies and takes an action other than to **fight**, to **evade**, or to activate a **parley** or **resign** ability, each of those enemies makes an attack of opportunity against the investigator, in the order of the investigator's choosing.*
            1. `TODO`
        2. To indicate you are taking an action, use `.` or `>`. This will leave a note in the game log and increase the action counter in the top bar. *An action can be used to do one of the following:*
            1. **Investigate** your location. *Each time an investigator takes this action, he or she makes an intellect test against the shroud value of that location. If the test is successful, the investigator has succeeded in investigating the location, he or she discovers one clue at the location. (This occurs during step ST.7 of the skill test.) Any time an investigator discovers a clue from a location, that player takes the clue from the location and places it on his or her investigator card, under his or her control.*
                1. Click the location and "Attempt to investigate".
                2. To make a skill test, see [Skill Tests](#skill-tests).
                3. To move a clue from a location to the investigator, use `'`.
            2. **Move** to a connecting location.
                1. Click the location and "Move to".
                2. To reveal a location, hover over it and use `F` to flip it.
            3. **Draw** (draw 1 card).
                1. To draw a card, use `W`.
            4. **Resource** (gain 1 resource).
                1. To gain a resource, use `=` or `+`.
            5. **Play** an asset or event card from your hand.
                1. To play a card, use `P`. The card's resource cost will automatically be paid from the investigator's resources. If there are not enough resources to pay in full, an "obliged to spend" reminder is added to the game log.
            6. **Activate** an ⮕-costed ability on an in-play card you control, an in-play encounter card at your location, a card in your threat area, the current act card, or the current agenda card.
                1. To exhaust a card, use `E`.
            7. **Fight** an enemy at your location.
                1. Click the enemy and "Attempt to fight".
                2. To make a skill test, see [Skill Tests](#skill-tests).
                4. To add/remove damage, hover over the top/bottom of the card and use `4`.
                5. To add/remove horror, hover over the top/bottom of the card and use `5`.
                3. To discard a card, use `X`.
            8. **Engage** an enemy at your location.
                1. `TODO`
            9. Attempt to **evade** an enemy engaged with you.
                1. `TODO`
    6. **[2.2.2] Investigator's turn ends.** 
        1. If playing solo, hover over your investigator and end your turn with `I`.
        2. If playing with multiple investigators, hover over the active investigator and end their turn with `I`.
        3. DragnCards automatically flips the investigator's mini card to the colorless side.
        4. If "Loop until investigators done" (Shift + Tab) is enabled, then:
            1. DragnCards will return to **[2.2]** if there are investigators who have yet to take a turn.
            2. Once all investigators are done, DragnCards automatically moves to **[2.3]**.
        5. Use `ArrowDown` to move to the next game step.
    7. **[2.3] Investigation phase ends.**
        1. Use `ArrowDown` to move to the next game step.
3. **[3.0] Enemy phase**
    1. **[3.1] Enemy phase begins.**
        1. Use `ArrowDown` to move to the next game step.
    2. **[3.2] Hunter enemies move.**
        1. `TODO`
    3. **[PLAYER WINDOW]** *Players may use free triggered abilities.*
        1. Use `ArrowDown` to move to the next game step.
    4. **[3.3] Next investigator resolves engaged enemy attacks.**
        1. `TODO`
    5. **[PLAYER WINDOW]** *Players may use free triggered abilities.*
        1. Use `ArrowDown` to move to the next game step.
    6. **[3.4] Enemy phase ends.**
        1. `TODO`
4. **[4.0] Upkeep phase**
    1. **[4.1] Upkeep phase begins.**
        1. Use `ArrowDown` to move to the next game step.
    2. **[PLAYER WINDOW]** *Players may use free triggered abilities.*
        1. Use `ArrowDown` to move to the next game step.
    3. **[4.2] Reset actions.**
        1. DragnCards automatically flips investigator mini cards and resets action counters.
        1. Use `ArrowDown` to move to the next game step.
    4. **[4.3] Ready exhausted cards.**
        1. DragnCards will prompt the lead investigator if it should automatically ready all exhausted cards.
        2. To manually ready exhausted cards, hover over each and use `R`.
        3. Use `ArrowDown` to move to the next game step.
    5. **[4.4] Each investigator draws 1 card and gains 1 resource.**
        1. DragnCards will prompt, in player order, if it should automatically draw 1 card for that investigator.
            1. If multi-handing, `Sit` in each seat to draw 1 card for that investigator.
        2. DragnCards will prompt, in player order, if it should automatically gain 1 resource for that investigator.
            1. If multi-handing, `Sit` in each seat to gain 1 resource for that investigator.
        3. To manually draw a card, use `W`.
        4. To manually gain a resource, use `=` or `+`.
        5. Once all investigators are done, use `ArrowDown` to move to the next game step.
    6. **[4.5] Each investigator checks hand size.**
        1. DragnCards will prompt, in player order, if an investigator needs to discard down to 8.
            1. If multi-handing, `Sit` in each seat to check hand size and discard down to 8.
        2. To manually discard a card, use `X`.
        3. Once all investigators are done, use `ArrowDown` to move to the next game step.
    7. **[4.6] Upkeep phase ends.**
        1. Use `ArrowDown` to move to the next game step.
        2. DragnCards will advance the round counter and return to **[1.0]**.

# Skill Tests

RR: "Appendix II: Timing and Gameplay"

1. **ST.1 Determine skill type of test. Skill test of that type begins.** *This step formalizes the beginning of a skill test. There are four types of skill tests: willpower tests, intellect tests, combat tests, and agility tests. The card ability or game rule determines which type of test is necessary, and thereby a test of that type begins.*
2. **[PLAYER WINDOW]** *Players may use free triggered abilities.*
3. **ST.2 Commit cards from hand to skill test.** *The investigator performing the skill test may commit any number of cards with an appropriate skill icon from his or her hand to this test. Each other investigator at the same location as the investigator performing the skill test may commit one card with an appropriate skill icon to this test. An appropriate skill icon is either one that matches the skill
being tested, or a wild icon. The investigator performing this test gets +1 to his or her skill value during this test for each appropriate skill icon that is committed to this test. Cards that lack an appropriate skill icon may not be committed to a skill test. Do not pay a card's resource cost when committing it.*
    1. To commit a card to a skill test, use `J`.
    2. If multi-handing, `Sit` in each other seat to optionally commit a card.
    3. Committed cards are placed in Limbo in the upper right, next to the scenario reference card.
    4. To calculate the current skill value, hover over the investigator and use `7`, `8`, `9`, or `0`.
4. **[PLAYER WINDOW]** *Players may use free triggered abilities.*
5. **ST.3 Reveal chaos token.** *The investigator performing the test reveals one chaos token at random from the chaos bag.*
    1. To reveal a chaos token, use `C`.
6. **ST.4 Apply chaos symbol effect(s).** *Apply any effects initiated by the symbol on the revealed chaos token. Each of the following symbols indicates that an ability on the scenario reference card must initiate: skull, cultist, tablet, or elder thing. The elder sign symbol indicates that the elder sign ability on the investigator card belonging to the player performing the test must initiate. If none of the above symbols are revealed, or if the icon has no corresponding ability, this step completes with no effect.*
7. **ST.5 Determine investigator's modified skill value.** *Start with the base skill (of the skill that matches the type of test that is resolving) of the investigator performing this test, and apply all active modifiers, including the appropriate icons that have been committed to this test, effects of the chaos token(s) revealed, and all active card abilities that are modifying the investigator's skill value.*
    1. To calculate the current skill value, hover over the investigator and use `7`, `8`, `9`, or `0`.
8. **ST.6 Determine success/failure of skill test.** *Compare the investigator's modified skill value to the difficulty of the skill test. If the investigator's skill value equals or exceeds the difficulty for this test (as indicated by the card or game mechanic invoking the test), the investigator succeeds at the test. If an investigator automatically succeeds at a test via a card ability, the total difficulty of that test is considered 0. If the investigator’s skill value is less than the difficulty for this test, the investigator fails at the test. If an investigator automatically fails at a test via a card ability or revealing the autofail symbol, his or her total skill value for that test is considered 0.*
9. **ST.7 Apply skill test results.** *The card ability or game rule that initiated a skill test usually indicates the consequences of success and/or failure for that test. (Additionally, some other card abilities may contribute additional consequences, or modify existing consequences, at this time.) Resolve the appropriate consequences (based on the success or failure established during step ST.6) at this time. If there are multiple results to be applied during this step, the investigator performing the test applies those results in the order of his or her choice.*
    1. To add/remove damage, hover over the top/bottom of the card and use `4`.
    2. To add/remove horror, hover over the top/bottom of the card and use `5`.
    3. To move a clue from a location to the investigator, use `'`.
    4. To draw a card, use `W`.
10. **ST.8 Skill test ends.** *This step formalizes the end of this skill test. Discard all cards that were committed to this skill test, and return all revealed chaos tokens to the chaos bag.*
    1. To discard committed cards and return the chaos token, use `Shift + X`.
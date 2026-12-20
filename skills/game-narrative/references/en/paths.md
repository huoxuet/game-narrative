# What survives a branch

Try playing a scene with a save file that has done the least the game allows. The dangerous word is often *again*.

## The song on the radio

At the end of a storm, a pilot whistles four bars. Your companion says, “That's what they played just before the evacuation order.”

The game lets you sell the radio. The companion has a night job in the signal tower. Who could know the tune?

| In this save | What the line does |
| --- | --- |
| You listened together. | Calls back to something you both heard. |
| You sold the radio. Your companion worked that night. | Could reveal something new. Check that the tower received the same broadcast. |
| You listened alone. Your companion missed work. | The player can recognize the tune. The speaker still needs a way to know it. |
| You sold the radio. Nobody worked the tower. | A good place to look for a missing source, or the first clue that someone lied. |

The same sentence can be a reminder in one run and news in another. The next sentence, “We were halfway across the field by then, remember?”, makes a much stronger claim.

## Trace the evidence

For a troublesome line, reconstruct the event, the speaker's access to it, and the player's experience. A world flag such as `order_sent` may tell you very little about who stayed to listen. Someone can hear the tune, leave before the warning, and tell a friend about it after the storm.

Change one condition and play forward to the next relevant choice. If the player can accuse the pilot of sending the order, what evidence do they have when the option appears? Can they still get there after missing the entire broadcast?

## Leave a useful note for implementation

> Sold radio, companion on duty. If the tower carried the broadcast, the tune works as news. Did the two of you ever cross the field together on this route? Check the accusation option too.

When the requested work is a script review, leave the script intact. A paper trace can expose an assumption. Confirming what actually fires after a skip, a retry or a save reload takes a run in the game.

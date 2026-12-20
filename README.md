# Game Narrative

**English** · [简体中文](README.zh-CN.md)

An [Agent Skill](https://agentskills.io/specification) for writing game dialogue, directing a cast, and finding the line that only makes sense if you played the other route.

[Read the skill](skills/game-narrative/SKILL.md) · [Use it in a project](#use-it-in-a-project) · [Field notes](skills/game-narrative/references/en/field-notes.md) · [MIT](LICENSE)

## Would you keep the third mug?

Your brother Cal has been living in your mother's house for six years. You've been away for all six. It's the morning after her funeral, and you've come to help him pack.

| Use your old key | Knock |
| --- | --- |
| The lock sticks. You lift the door a little, the way you used to. | You hear a chair scrape across the kitchen floor. |
| From the kitchen, Cal calls, “Mum?” | Cal opens the door. “What are you knocking for?” |

Both paths lead to the kitchen. Cal puts the kettle on. He gets three mugs down from the shelf.

If you knocked, this might be the first time you've seen him forget. If you used the key, you've caught him twice in thirty seconds. Maybe you want that second mistake to hurt. Maybe you'd cut it.

Or give the player a chance to put one mug back before Cal turns around.

That's the kind of decision this skill can help you make. You can ask for a scene, a second reading, or a check on one branch. You decide how much of the work to hand over.

## Try it on a scene

**Write the playable moment**

> $game-narrative It's the morning after Mum's funeral. I've come home to help my brother Cal pack. If I use my old key, he calls out “Mum?” If I knock, he asks why I'm knocking. Either way, he makes tea for three. Give me two things the player can do with the spare mug. Write the interaction text and Cal's response. One camera angle, no new voice lines.

For the next two prompts, paste your scene or scenes after the request.

**Listen for the writer behind the cast**

> $game-narrative My crew all have different vocabularies, but every argument ends with someone making a devastatingly fair point. Read the scene below. Where did you first know how the argument would end? Leave the dialogue alone.

**Follow one save file**

> $game-narrative In this run I sold the radio before the storm. Read the two scenes below. Mark the first place the story assumes I heard the evacuation order. Check whether I could have learned it another way.

## Use it in a project

The guides below work as standalone reading. To use the skill in **one Codex project**, download or clone this repository and copy the entire [skills/game-narrative](skills/game-narrative) folder into that project's `.agents/skills/` directory. Check for local edits before replacing an existing copy.

The entry point should now be `.agents/skills/game-narrative/SKILL.md`. Open the project in Codex and mention `$game-narrative` in your request. See [Codex skill discovery](https://learn.chatgpt.com/docs/build-skills) for details.

One copy includes both English and Chinese guides. Write in the language of your game. The package contains text and metadata only. You can use it solo, without a particular engine or a team of agents.

## At the writing desk

Pick a question, or go straight to writing.

| What are you trying to figure out? | Open |
| --- | --- |
| Where did the player lose the thread? | [Finding the first wrong turn](skills/game-narrative/references/en/diagnosis.md) |
| How do we share a scene without polishing out the differences? | [Working with other writers](skills/game-narrative/references/en/authorship.md) |
| What else could this character sound like? | [Voice experiments](skills/game-narrative/references/en/experiments.md) |
| Can a companion remember something the player skipped? | [What survives a branch](skills/game-narrative/references/en/paths.md) |
| Did the rewrite cost us a better moment? | [Getting a fresh read](skills/game-narrative/references/en/reading.md) |
| What happened when we started scoring character voices? | [Field notes from a long script](skills/game-narrative/references/en/field-notes.md) |

## Contributing

A particularly useful contribution is a small scene that breaks a piece of advice here. Tell us what you wanted the player to feel, what you tried, and which part of the advice got in the way. Invent a new example if you can't share the original. Keep private drafts, chat logs and personal information out of public issues.

[MIT License](LICENSE) · Copyright © 2026 huoxuet

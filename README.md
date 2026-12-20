# Game Narrative · 游戏剧本创作

一份用来写游戏场景、对戏和审读分支的 [Agent Skill](https://agentskills.io/specification)。可以直接写一句台词，也可以跟着一名玩家走完整条故事线。

[读核心](skills/game-narrative/SKILL.md) · [看一次长篇改稿的得失](skills/game-narrative/references/field-notes.md) · [English quick start](#english-quick-start) · [MIT](LICENSE)

## 如果三个人故意说得一模一样呢？

一次试读里，作者只要六行电梯屏幕上的对话。三位接线员共用一套话术。玩家离开电梯时，仍不该确定他们是不是同一个人。

> 01 号接线员　您好，请报出您的出生星。<br>
> 01 号接线员　地球。抱歉，您先说。<br>
> 02 号接线员　您好，请报出您的出生星。<br>
> 02 号接线员　这次我等您说完。<br>
> 03 号接线员　您好，请报出您的出生星。<br>
> 03 号接线员　您也记得地球吗？

在这场戏里，把三个人的口吻拉开，谜面就破了。

`game-narrative` 把这种判断交给作品本身。它没有默认文风、固定角色表或规定的审稿轮数。一位作者就能用。需要另一双眼睛时，再找适合这场戏的读者。

## 只在选中的项目使用

可以直接阅读下面的参考页，无需安装。若使用 Codex，下载本仓库，把 [skills/game-narrative](skills/game-narrative) 整个文件夹复制到目标游戏仓库的 `.agents/skills/` 下。保留目录结构，目标文件应为 `.agents/skills/game-narrative/SKILL.md`。若已有同名目录，先比较本地改动。

在目标项目里用 `$game-narrative` 点名。项目级发现范围见 [Codex 的 Skills 文档](https://learn.chatgpt.com/docs/build-skills)。仓库未包含自动安装程序，也不需要专用引擎、脚本或第三方服务。

## 可以从这几句话开始

**写一场戏**

> $game-narrative 两名退休魔术师争夺一家小剧场唯一的周末档期。两个人都爱长篇大论。保留他们的卖弄，写到售票员第一次插上话为止。

**检查人物**

> $game-narrative 两人说话听着不一样，我却怀疑他们遇事总做相同的选择。只读我贴的两场，指出支持或反驳这个猜想的地方，先别改稿。

**查一条分支**

> $game-narrative 只沿着没去过码头的路线读。告诉我，你第一次需要借用另一条路的信息，才能明白眼前发生了什么，是在哪儿？

## 遇到问题再打开

| 眼下的问题 | 参考页 |
| --- | --- |
| 每句话都懂，连起来却跟丢了 | [定位问题](skills/game-narrative/references/diagnosis.md) |
| 多人写了一轮，合稿后又像同一支笔 | [分工、交接和成本](skills/game-narrative/references/authorship.md) |
| 想试人物经历、表演节奏或其他文学参照 | [声音实验](skills/game-narrative/references/experiments.md) |
| 角色记得玩家在这条路上没做过的事 | [路径与知情](skills/game-narrative/references/paths.md) |
| 改过的戏好像更流畅，却丢了些什么 | [独立试读](skills/game-narrative/references/reading.md) |
| 想知道哪些试验曾经误导作者 | [实践记录及局限](skills/game-narrative/references/field-notes.md) |

## English quick start

Game Narrative is a text-only skill for writing scenes, comparing character voices and reviewing the consequences of player choices. The guides are in Chinese. Ask for the scene or review in the language of your game.

Copy [skills/game-narrative](skills/game-narrative) into the chosen project's `.agents/skills/` directory. In Codex, try this request.

> $game-narrative Read only the route where I missed the ferry. Where does my companion first assume I saw something on board? Give me the line and your reading of it. Leave the script untouched.

## 参与改进

欢迎用自创的小场景提交建议。尤其想看到反例，比如一种办法何时反而损害了作品，或一条原先看似合理的要求删掉以后，人物怎样活了过来。请勿提交未获授权的剧本、会话记录或个人信息。

[MIT License](LICENSE) · Copyright © 2026 huoxuet

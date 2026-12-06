# AI or You? game design

AI or You? is a short game about 12 fictional workplace decisions. It asks players to notice what they gain with faster delegation and where they prefer to keep the work, check the output, or own the decision. The summary reflects choices in that run.

## Entry and exit

| Moment | What the player gets |
|---|---|
| Before opening the game | The portfolio button names the game. The card gives two recognizable situations and links to the source. |
| On arrival | A short introduction tells players they will make a few workplace calls and see a trade-off. One button starts the personal rounds. |
| After a choice | The selected trade-off appears directly below the choices. Next and Finish are immediately available. A small spot-check link opens one relevant prompt and lets the player return to that reveal. |
| After seven personal rounds | Play as team lead offers five additional decisions. Finish takes the player straight to the summary. |
| On finishing | A brief summary groups the decisions taken by how the player leaned and shows one practical action from the last round played. The player can replay, try the exercise below, return to the portfolio, or open Kevin’s profile. |

The game fits a phone, with two choices side by side and a short reveal. The optional team-lead path keeps the player’s own role open. Anyone can take that path.

## After the game

[Spot-check your AI work](https://kchorst.github.io/ai-or-you/spot-check.html) offers general questions for any AI interaction and optional prompts tied to specific rounds. Each contextual prompt tells the player what they can check themselves.

Try this on one real task you already know how to do.

1. Decide what you want AI to do. Drafting a reply and sending it are different permissions.
2. Decide what you’ll check yourself. Pick the source, claim, detail, or commitment you’d have to explain to someone else.
3. Judge the time and quality after you review or correct the result.

For team decisions, write down one condition that hands the work back to a person. An unusual appointment, a sensitive prompt, or two conflicting recommendations can each be a reason to pause.

## Code map

- [index.html](index.html) contains the complete browser game. The personal and team-lead arrays store each prompt, both choices, both reveals, and an exit tip.
- The game records a pick before revealing its trade-off. Picking once disables both buttons for that round.
- Each round has an explicit `speedChoice` index. The finish view uses that index to group picks. It handles both leaning directions, ties, and exits with no picks. The two groups count choices and show their labels. They award no points.
- The companion page is [spot-check.html](spot-check.html). The game saves the current round or finish screen in session storage only when the player opens this page. Returning restores the selected choice and reveal and clears that saved state.
- The footer opens the research links on demand. [The evidence table](REFERENCES.md) records where the scenario is directly supported, where the connection is indirect, and what is fictional.

The grouping in the source uses the selected option and each round’s own mapping:

```js
const delegate = played.filter(({round, option}) => option === round.speedChoice);
const review = played.filter(({round, option}) => option !== round.speedChoice);
```

## Publishing

The playable copy lives at [kchorst.github.io/ai-or-you/](https://kchorst.github.io/ai-or-you/). The portfolio serves the same game and spot-check HTML as this repository. Update both copies together when releasing changes.

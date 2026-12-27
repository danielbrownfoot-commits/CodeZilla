# Codezilla

A mobile trivia game about programming. A monster stands over a city, a coding question appears, and you type one answer. The rarer your answer, the more of the city he destroys.

Inspired by the rare-answer format of [Krillion](https://krillion.io). This is a separate fan project and is not affiliated with it.

## How to play

1. Pick today's run or a question pack.
2. Type one answer to the question. Wrong answers can be retried until the timer ends.
3. If the answer is in the bank, Codezilla attacks.
4. After all seven places you get a total damage score.

| Rarity | City destroyed |
| --- | --- |
| Hello World | 10% |
| It compiles | 25% |
| Clean refactor | 45% |
| Deep magic | 70% |
| Total segfault | 100% |

Rarity is currently a hand-made estimate, not based on real player data.

## The cities

The game crosses Northern Ireland, with a landmark in each place: Belfast, Derry/Londonderry, Lisburn, Newry, Armagh, Bangor and Portrush.

## Features

- 54 questions, each with its own answer bank
- A daily run, plus Java, Python, Web, Linux and systems, General coding and Mixed packs
- Accepts small typos and alternative spellings
- 30 second, 60 second or no timer
- City and monster drawn in code on an HTML canvas, with no image files

## What the game remembers

**On your own device:** best scores, day streak, last 10 games, your 100% answers, and which questions you have seen, so packs show new ones first. "Clear my record" removes these.

**Shared, on the live page only:** visits, and which answers from the bank people give, counted with [GoatCounter](https://www.goatcounter.com/), which uses no cookies. Typed text is never sent. Once 10 players have been counted on a question, the game shows what percentage gave the same answer.

If you copy this project, change or remove the `GOAT` address in `index.html`.

## Run it

Open `index.html` in a browser. There is nothing to install or build.

## Built with

HTML, CSS and plain JavaScript in a single file. Built with help from Claude, Anthropic's AI assistant.

## Add a question

Questions are in the `Q` list in `index.html`. Copy an existing one and change it:

```js
{p:'java',                      // which pack it belongs to
 q:'Name a Java keyword',       // the question
 t:['public,class',             // 10%  most common answers
    'if,else',                  // 25%
    'boolean,double',           // 45%
    'abstract,interface',       // 70%
    'synchronized,volatile']}   // 100% rarest answers
```

Add new questions at the end of the list. Give each one a `from` number, the daily run it can first appear in, so a run people are already playing doesn't change.

Commas separate answers. Use `|` for other spellings of the same answer, such as `JavaScript|js`.

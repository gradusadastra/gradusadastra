![Gradus ad Astra: can an AI keep a colony alive on its own?](banner.png)

**An independent research project in which AI models run an Oxygen Not Included colony, and no player helps them.**

## How it works

Three duplicants land inside an asteroid with almost nothing. They do all the digging and building themselves. The AI only decides what they should do.

1. **The list.** Our program works out what can be built right now and where it fits. The model picks from that list and sets the order.
2. **On its own.** When the list is empty, the same model gives orders like a player: build, dig, lay wires, set priorities and research.

The models do not see the screen. The game sends them its state as text, for example: "Steve: Sleep; breath 100%; 3,791 kcal; stress 0%".

## Video 1: Three AI models, one colony, no player

Claude Opus 5.6, Sonnet 5.6 and Fable 5.2 on the same map, with the same bare start. A test ends at cycle 8 (a cycle is one day in the game), or earlier if the duplicants mostly stand idle.

| | Opus 5.6 | Sonnet 5.6 | Fable 5.2 | Opus 5.6, only the list |
|---|---|---|---|---|
| Last cycle | 8.0 | 8.0 | 4.6 | 4.4 |
| Duplicants alive | 3 of 3 | 3 of 3 | 3 of 3 | 3 of 3 |
| Things that work | 20 | 17 | 11 | 12 |
| Cost of the AI | $2.39 | $1.12 | $2.25 | $0.14 |

We ran each model only once, so this does not show which one is better. Some of the problems were caused by our own program, and the video points them out.

**[Watch the video](https://youtu.be/Zj78mLyTjNQ)** (4:31)

## Follow the project

[YouTube](https://www.youtube.com/@GradusadAstra) · [X](https://x.com/gradus_ad_astra) · [gradusadastra.com](https://gradusadastra.com)

---

<sub>Oxygen Not Included is a game by Klei Entertainment. This project is not made or endorsed by Klei, and it is not affiliated with Anthropic.</sub>

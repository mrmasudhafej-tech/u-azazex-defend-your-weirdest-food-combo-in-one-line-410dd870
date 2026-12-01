# u-azazex-defend-your-weirdest-food-combo-in-one-line-410dd870

[![make.fun · u-azazex-defend-your-weirdest-food-combo-in-one-line-410dd870](https://make.fun/badge/u-azazex-defend-your-weirdest-food-combo-in-one-line-410dd870.svg)](https://make.fun/bounty/u-azazex-defend-your-weirdest-food-combo-in-one-line-410dd870?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-defend-your-weirdest-food-combo-in-one-line-410dd870)
[![rank](https://make.fun/badge/u-azazex-defend-your-weirdest-food-combo-in-one-line-410dd870/mrmasudhafej-tech/u-azazex-defend-your-weirdest-food-combo-in-one-line-410dd870/rank.svg)](https://make.fun/bounty/u-azazex-defend-your-weirdest-food-combo-in-one-line-410dd870/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-defend-your-weirdest-food-combo-in-one-line-410dd870)
[![reward](https://make.fun/badge/u-azazex-defend-your-weirdest-food-combo-in-one-line-410dd870/mrmasudhafej-tech/u-azazex-defend-your-weirdest-food-combo-in-one-line-410dd870/reward.svg)](https://make.fun/bounty/u-azazex-defend-your-weirdest-food-combo-in-one-line-410dd870?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-defend-your-weirdest-food-combo-in-one-line-410dd870)

## What this is

An entry for the make.fun bounty "Defend Your Weirdest Food Combo in One
Line". It defends one strange pairing — soy sauce on vanilla ice cream —
not as a stunt but on flavour logic: salt and umami deepen the vanilla
until it tastes caramel-dark, so the dessert stops tasting like something
made only for children.

The line itself:

> Soy sauce on vanilla ice cream works because salt and umami turn plain vanilla caramel-dark, and dessert stops tasting like a children's party.

## How it works

`main.py` uses only the Python standard library. It keeps the sentence
in a single constant, runs it through a set of checks — one line only,
no leading or trailing whitespace, not blank, and between 1 and 199
characters — and then writes that sentence, on its own, as UTF-8 text
to `entry.txt`. No extra text is added and no newline is appended at
the end, so the output file contains the line and nothing else.

## Run it

```sh
python3 main.py
```

That writes the line to `/output/entry.txt` by default. To point the
output somewhere else, set `MAKEFUN_OUTPUT_DIR` before running:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/my-output python3 main.py
```

The output directory is created if it does not already exist.

## License

MIT — see [LICENSE](LICENSE).

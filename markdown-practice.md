# The dice example

## What it does

`main()` creates a `Hand` object that makes 5 dice. The 5 dice will be rolled by `roll()` once at the same time. The values that are printed are generated randomly. Those values are then added together by `total()`, and the total is displayed.

## The code

- `Die`: This class is the die. It specifies that the die has 6 sides (by default) and that each side's value should be generated randomly. The possible values when rolled are 1 up to the number of sides.
- `Hand`: This class creates the 5 dice that will be rolled once at the same time. Then it saves those values to a list. Then `total()` sums the values to produce a total.

## Measurements

| Method          | Cyclomatic complexity | Cognitive complexity |
|-----------------|----------------------:|---------------------:|
| `Die.__init__`  |                     3 |                    2 |
| `Die.roll`      |                     1 |                    0 |
| `Hand.__init__` |                     3 |                    1 |
| `Hand.roll`     |                     2 |                    0 |
| `Hand.total`    |                     3 |                    1 |

I measured with `uv run poe metrics`: cyclomatic complexity from `radon cc`, cognitive complexity from `complexipy`.

I noticed that the numbers are low, the highest being 3. I think that the code is simple to understand. However, if someone is not used to comprehensions, `Hand.roll` and `Hand.total` will look very dense, even though they achieved low scores (2–3 and 0–1). Metrics count branches and nesting, but they can't tell if the reader knows the idiom.

## Test coverage

![The HTML coverage report for src/dice/dice.py: 100% coverage, 19 of 19 statements run, 0 missing](img/coverage.png)

*Figure 1. Image of the dice coverage.*

This is a saved copy of the dice coverage. I was able to obtain this by running the command `uv run poe coverage` in the terminal, and for the HTML browser version I used `uv run pytest --cov --cov-report=html`. This shows that all 19 statements were run and covered, and the green lines show all the lines ran.

## Diagrams

```mermaid
classDiagram
Hand *-- Die
  class Die {
    + int sides
    - Random _rng
    + int value 
    + roll()int 
  }

 class Hand {
    +list dice
    +roll() list
    +total() int
 }
```

```mermaid
flowchart TD
  A["Start main()"] --> B["Create a Hand()"]
  B --> C["roll the dice"]
  C --> D["loop through the dice values"]
  D --> E["convert each as a string"]
  E --> F["total the values and print values + total"]
```
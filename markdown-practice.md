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

## Diagrams

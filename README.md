# Roommeter

Find the student rental that fits you best. Compare places in Waterloo Region by real monthly cost, commute and features, each with a score out of 100.

**[Open Roommeter] (https://katherineglau.github.io/Roommeter/)** 
(the first visit can take a little longer while Python loads)

## Background

As a first-year student living in residence, I've found that looking for next term's housing is a big step. Juggling prices, amenities, commute times and everything else can be incredibly overwhelming. I decided to build this website to help ease that burden for university students, including myself!

## What it does

- Splits the rent between roommates and estimates any utilities that aren't included
- Scores each place on nine things, such as price, commute, noise and laundry
- Lets you choose how much each one matters to you
- Fills in a place from pasted listing text
- Creates a summary you can send to a potential roommate

## How the score works

Each thing gets 0 to 100 points. The score is a weighted average of those points, using an importance from 0 (skip) to 3 (essential). Anything left blank is skipped, not counted as zero.

For example, a place at or under your target cost gets 100 points for price, and loses 2 points for every 1% over.

## How it's built

| File | What it does |
| --- | --- |
| `housing_score.ipynb` | Python notebook that calculates every cost, point and score |
| `housing.xlsx` | Excel workbook with the original model, which supplies the starting places and settings |
| `index.html` | The website, which runs the notebook in your browser using [Pyodide](https://pyodide.org) |

## Is the winner solid?

The notebook changes one importance setting at a time and scores the places again. With the starting data, King Street Towers stayed first in all 27 tests, and its smallest lead was 5 points.

## Limits

- Utility costs are estimates, and travel times and noise levels are typed in by hand.
- The point rules are my choices, so a different set of rules could change the ranking.
- The tests change one setting at a time, not several together.

## About this project

I came up with Roommeter and decided what it should compare, how it should look and which features to include. I built the scoring model in Excel, then in Python, using AI-guided tutorials. I directed the design of the website, and the website's code was written with Claude, an AI assistant.

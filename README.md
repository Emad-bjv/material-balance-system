# Material Balance System

An industrial inventory prototype for tracking materials, reconciling quantities and generating warehouse reports. The full application uses Django, Django REST Framework, PostgreSQL, Redis and Celery.

## How do you match inconsistent material labels?

A warehouse export may spell the same item with different Unicode characters. For example, an Arabic kaf and a Persian kaf look similar but compare differently. [normalize.py](normalize.py) applies a small set of substitutions before collapsing whitespace.

| Input | Search key |
| --- | --- |
| `كابل   مسي` | کابل مسی |
| لوله‌فولادی | لوله فولادی |

This is a search key. Keep the original label for display and use item identifiers to confirm a match. Two distinct products can share a normalized name.

## Run the sample

With Python 3.10 or later, run `python normalize.py` from the repository root. The script checks mixed character forms, spacing and empty input, then prints `کابل مسی`.

This repository contains the standalone normalization component from a work-in-progress system. It uses synthetic examples and requires no database or third-party packages.

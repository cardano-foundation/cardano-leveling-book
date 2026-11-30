# Cardano Leveling Book

[![Tests](https://github.com/cardano-foundation/cardano-leveling-book/actions/workflows/validation.yml/badge.svg?branch=main)](https://github.com/cardano-foundation/cardano-leveling-book/actions/workflows/validation.yml)
[![Deploy](https://github.com/cardano-foundation/cardano-leveling-book/actions/workflows/vercel.yml/badge.svg?branch=main)](https://github.com/cardano-foundation/cardano-leveling-book/actions/workflows/vercel.yml)

Learn Cardano fundamentals with lessons, runnable Python examples, and exercises.

[Open the booklet](https://coursebook.practicum.academy.cardanofoundation.org/)

## Get started

Choose Portuguese or English in the chapter menu. Read the lessons, edit and run the Python examples, and check your answers in the exercises.

Python runs in your browser. You need JavaScript and an internet connection to load the runtime and libraries; no local Python installation is needed to study online.

Your work is saved in this browser, separately for each language and site address. It does not sync between devices, and clearing site data can erase it.

## Run locally

Requires Python 3 and [uv](https://docs.astral.sh/uv/getting-started/installation/).

```bash
git clone https://github.com/cardano-foundation/cardano-leveling-book.git
cd cardano-leveling-book
uv run build.py
python3 -m http.server 4173 --bind 127.0.0.1
```

Open <http://localhost:4173/>. Python exercises still need internet access.

To save a PDF, use your browser's print function.

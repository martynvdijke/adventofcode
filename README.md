# adventofcode

## Advent of code

All my advent of code challenges, I try to learn a new programming language each year. Lets see how far we get !

Published documentation: <https://martynvdijke.github.io/adventofcode/>

## Repository structure

The repository is organised by year, then by day:

```text
YYYY/
  dayN/
    <solution files>
```

Layout conventions:

- **2022** — Rust solutions, one Cargo project per day (`Cargo.toml`, `src/main.rs`, and `src/input.txt`).
- **2024** — Python solutions, one script per day (`dayN.py`) with `input.txt` alongside it.
- **2025** — Python solutions, one script per day (`dayN/1.py`).

Puzzle inputs and compiled binaries are local, untracked files (see `.gitignore`). To run a solution:

```bash
# Rust (2022)
cd 2022/day1
cargo run

# Python (2024)
cd 2024/day1
python day1.py

# Python (2025)
cd 2025/day1
python 1.py
```

Documentation is built with [Zensical](https://zensical.org/) from `docs/` and deployed to GitHub Pages by `.github/workflows/docs.yml`. To build locally:

```bash
pip install zensical
zensical build --clean
```

# Compressed Text Indexing: FM-index

A study of compressed full-text indexing. It answers one question:

> For exact substring search, how do a plain suffix array and an FM-index trade
> construction time, query time, and memory?

Both indexes answer two queries over a text:

- **count(pattern)**: how many times the pattern occurs, overlaps included.
- **locate(pattern)**: the starting offsets of those occurrences.

## Contents

| File | Description |
| --- | --- |
| [`fm_index_clean.ipynb`](fm_index_clean.ipynb) | Clean notebook: FM-index implementation, correctness tests, and benchmarks. Start here. |
| [`fm_index_explained.md`](fm_index_explained.md) | Walkthrough of the clean notebook, from the ground up. It has a worked BANANA example, an explanation of every function, a cheat sheet, and self-test questions. |
| [`optimized_compressed_text_indexing.ipynb`](optimized_compressed_text_indexing.ipynb) | Earlier, larger notebook that includes the optimized implementation and its experiment output. |

## What the notebook covers

- Suffix array construction and the Burrows-Wheeler transform (BWT).
- Rank support: a packed bit vector, a wavelet matrix over symbols, and checkpointed rank.
- Backward search for `count` and `locate`, with a sampled suffix array to trade space for locate time.
- A plain suffix array as the baseline.
- Tests that check the indexes against a reference implementation.
- Benchmarks on [Pizza&Chili](http://pizzachili.dcc.uchile.cl/) corpus texts, with graphs of index size, build time, and query latency.
- Memory formulas and complexity analysis.

Performance-critical functions are compiled with Numba (`@njit`).

## Running

1. Install Python 3.10 or newer and Jupyter.
2. Install the dependencies used by the notebooks (at least `numpy`, `numba`, and `matplotlib`):

   ```bash
   pip install numpy numba matplotlib jupyter
   ```
3. Open the notebook and run the cells from top to bottom:

   ```bash
   jupyter notebook fm_index_clean.ipynb
   ```

The first run compiles the Numba functions and downloads the benchmark texts, so it is slower. Benchmark numbers depend on the machine. The correctness tests do not.

## Background

An FM-index stores a text in compressed form and still supports fast pattern search. It does this by combining the BWT of the text with rank queries and backward search. A pattern of length *m* can be counted in O(*m*) rank queries, independent of the text length. The index is much smaller than a suffix array, which stores one integer per text position. See [`fm_index_explained.md`](fm_index_explained.md) for details.

# FM-index notebook, a complete walkthrough

This document explains `fm_index_clean.ipynb` from the ground up. It follows the notebook in order. Every function is explained in two ways, what it does and how it does it. Read it top to bottom once, then use the cheat sheet and the self-test questions at the end for revision.

---

## Contents

1. [The problem and the big idea](#1-the-problem-and-the-big-idea)
2. [Vocabulary](#2-vocabulary)
3. [A complete worked example, BANANA](#3-a-complete-worked-example-banana)
4. [What `@njit` is](#4-what-njit-is)
5. [Setup cells](#5-setup-cells)
6. [Helper functions](#6-helper-functions)
7. [The reference implementation used by the tests](#7-the-reference-implementation-used-by-the-tests)
8. [Packed bit vector and rank](#8-packed-bit-vector-and-rank)
9. [Rank over symbols, wavelet matrix and checkpoints](#9-rank-over-symbols-wavelet-matrix-and-checkpoints)
10. [Suffix array, BWT and the query functions](#10-suffix-array-bwt-and-the-query-functions)
11. [The `FMIndex` class](#11-the-fmindex-class)
12. [The baseline, a plain suffix array](#12-the-baseline-a-plain-suffix-array)
13. [The tests](#13-the-tests)
14. [The data, Pizza&Chili](#14-the-data-pizzachili)
15. [Measurement helpers](#15-measurement-helpers)
16. [The benchmarks and the graphs](#16-the-benchmarks-and-the-graphs)
17. [Memory formulas and complexity](#17-memory-formulas-and-complexity)
18. [Cheat sheet](#18-cheat-sheet)
19. [Self-test questions](#19-self-test-questions)

### Map of notebook sections to this document

| Notebook section | Chapter here |
|---|---|
| Intro, install cell, imports | 5 |
| Helper functions | 6 |
| Independent reference for the tests | 7 |
| Packed bit vector and rank | 8 |
| Rank over symbols | 9 |
| Suffix array, BWT and queries | 10 |
| The `FMIndex` class | 11 |
| Baseline, a plain suffix array | 12 |
| Example, Tests | 3 and 13 |
| Data, measurement helpers | 14 and 15 |
| Build, space and count speed and all graphs | 16 |
| Summary of results | 16.9 |

---

## 1. The problem and the big idea

You have a long text, for example 50 million characters. You want to ask two questions about a short **pattern** such as `"ANA"`.

- **count**, how many times does the pattern occur?
- **locate**, at which positions does it occur?

### Approach 1, scan the text
Look at every position. It works, but the time grows with the length of the text. For 50 MiB that is milliseconds per query, which is far too slow if you ask thousands of questions.

### Approach 2, a suffix array
A **suffix** is the text from some position to the end. Write down all suffixes, sort them alphabetically, and remember only the start positions. That list is the **suffix array (SA)**. All suffixes that start with your pattern sit next to each other in the sorted list, so you find them with a binary search. This is very fast, but it stores the text (1 byte per character) and the SA (4 bytes per character). That is about **5 bytes per text byte**.

### Approach 3, the FM-index (what this notebook builds)
The FM-index answers the same questions but stores only about **1 byte per text byte**, and it **does not keep the original text at all**. The trick has three parts.

1. **BWT.** Instead of the text, store the Burrows-Wheeler transform, which is a rearrangement of the characters. It is a permutation of the text, so it is the same size, and it has a special property that makes searching possible.
2. **Backward search.** Using only the BWT plus a tiny table, you can find the block of sorted suffixes that match a pattern. You process the pattern from right to left. The only expensive operation is **rank**, "how many times does character `c` appear in the first `i` characters of the BWT?".
3. **Sampling.** The full SA is thrown away. Only every `s`-th text position is kept. To find the position of any match you walk backwards through the text one character at a time until you reach a sampled position, and then add the number of steps.

Everything in the notebook is either building those three things, making rank fast and small, or measuring how well it works.

---

## 2. Vocabulary

| Term | Meaning |
|---|---|
| **text** `T` | the data we index, a sequence of bytes of length `len` |
| **pattern** `P` | the short byte string we search for, length `m` |
| **suffix** | `T[i:]`, the text from position `i` to the end |
| **sentinel** `$` | a special symbol, smaller than every byte, conceptually appended to the text |
| **N** | `len + 1`, the text length including the sentinel. Called `n` in the code |
| **SA** (suffix array) | the start positions of all suffixes of `T$`, in sorted suffix order |
| **row** | an index into the sorted list of suffixes, 0 to N-1 |
| **BWT** | for each row, the character just before that suffix in the text (`$` for the suffix that starts at position 0) |
| **σ (sigma)** | alphabet size including the sentinel, the number of distinct symbols |
| **C table** | `C[c]` is how many symbols in `T$` are smaller than `c`. It is also the first row whose suffix starts with `c` |
| **rank(c, i)** | how many times symbol `c` occurs in `BWT[0:i]` (the first `i` characters) |
| **LF step** | the move from row `r` to row `C[BWT[r]] + rank(BWT[r], r)`. It moves from a suffix to the suffix that starts **one character earlier** in the text |
| **interval `[l, r)`** | a block of rows, `l` included and `r` excluded. Its size `r - l` is the number of matches |
| **s** | SA sampling rate (`sa_sample_rate`). Positions divisible by `s` are kept |
| **B** | rank block size in bits (`rank_block_bits`) for the wavelet backend, or the checkpoint spacing for the checkpoint backend |
| **k** | the number of hits of a pattern |
| **B/B** | "bytes per text byte", the size of the index divided by the size of the text |

---

## 3. A complete worked example, BANANA

Keep this example in mind, every later explanation refers back to it.

### 3.1 Suffix array
Text `BANANA` with sentinel is `BANANA$`. The suffixes and their start positions are
`BANANA$`(0), `ANANA$`(1), `NANA$`(2), `ANA$`(3), `NA$`(4), `A$`(5), `$`(6).
Sorted (with `$` smallest):

| Row | SA (start position) | Suffix | BWT (character before the suffix) |
|---|---|---|---|
| 0 | 6 | `$` | A |
| 1 | 5 | `A$` | N |
| 2 | 3 | `ANA$` | N |
| 3 | 1 | `ANANA$` | B |
| 4 | 0 | `BANANA$` | `$` |
| 5 | 4 | `NA$` | A |
| 6 | 2 | `NANA$` | A |

`SA = [6, 5, 3, 1, 0, 4, 2]` and `BWT = "ANNB$AA"`.

### 3.2 The C table
Counts are `$`:1, `A`:3, `B`:1, `N`:2. `C[c]` is the count of smaller symbols, so `C[$]=0`, `C[A]=1`, `C[B]=4`, `C[N]=5`, and the end is 7. All suffixes starting with `A` occupy rows `[1, 4)`, with `B` row `[4, 5)`, and with `N` rows `[5, 7)`.

### 3.3 The key property, LF
Among the rows whose suffix starts with some letter `c`, the sorted order is the same as the sorted order of the suffixes with that `c` removed. In the BWT the same rows show up as the character that precedes those suffixes. Therefore **the k-th `c` in the BWT corresponds to the k-th row of the `c` block**. That gives

`LF(row) = C[BWT[row]] + rank(BWT[row], row)`

For every row of BANANA:

| Row | BWT | rank before | LF |
|---|---|---|---|
| 0 | A | 0 | 1+0 = 1 |
| 1 | N | 0 | 5+0 = 5 |
| 2 | N | 1 | 5+1 = 6 |
| 3 | B | 0 | 4+0 = 4 |
| 4 | `$` | 0 | 0 |
| 5 | A | 1 | 1+1 = 2 |
| 6 | A | 2 | 1+2 = 3 |

Check, row 5 is `NA$` (position 4). Its BWT character is `A`, because the text has `A` just before position 4. LF sends it to row 2, which is `ANA$` (position 3). Position 3 is one less than 4, so **LF moves one position back in the text**.

### 3.4 Backward search for `ANA` (this is `count`)
Maintain an interval `[l, r)` of rows whose suffixes start with the part of the pattern processed so far. Process the pattern right to left.

1. Last character `A`. The interval is `[C[A], C[B]) = [1, 4)`. These are the rows `A$`, `ANA$`, `ANANA$`.
2. Prepend `N`.
   `l = C[N] + rank(N, 1) = 5 + 0 = 5`.
   `r = C[N] + rank(N, 4) = 5 + 2 = 7`.
   The interval is `[5, 7)`, the rows `NA$` and `NANA$`.
3. Prepend `A`.
   `l = C[A] + rank(A, 5) = 1 + 1 = 2`.
   `r = C[A] + rank(A, 7) = 1 + 3 = 4`.
   The interval is `[2, 4)`, the rows `ANA$` and `ANANA$`.

`count = r - l = 2`. The general update for each new character `c` is

```
l = C[c] + rank(c, l)
r = C[c] + rank(c, r)
```

Why it works, `rank(c, l)` counts the `c`'s before our interval and `rank(c, r)` counts the `c`'s up to its end. The `c`'s inside the interval are exactly the ones whose suffix extends to `c` + (current pattern part), and by the LF property they land in consecutive rows starting at `C[c] + rank(c, l)`.

### 3.5 Locate with sampling
Rows 2 and 3 are the matches. We want their text positions (3 and 1) but the full SA is gone. Suppose `s = 2`, so only SA values divisible by 2 are stored. Those are values 6, 0, 4, 2, which sit at rows 0, 4, 5, 6.

- Row 2 is not sampled. LF(2) = 6 (1 step). Row 6 is sampled with value 2. Position = 2 + 1 = **3**.
- Row 3 is not sampled. LF(3) = 4 (1 step). Row 4 is sampled with value 0. Position = 0 + 1 = **1**.

Sorted result `[1, 3]`. Each LF step moves one position back in the text, so after `k` steps to a sampled position `v` the answer is `v + k`. Because every multiple of `s` is sampled, you reach a sample within at most `s - 1` steps (position 0 is always sampled, so you can never run off the start).

---

## 4. What `@njit` is

Plain Python is slow in loops, because each step checks types and looks things up while running. This notebook loops over millions of bits and bytes.

`@njit` comes from **Numba**. On the first call it compiles the function to machine code, using the types of the arguments it receives. Later calls run at roughly C speed.

- `njit` is shorthand for `jit(nopython=True)`. The whole function must compile to machine code. If it uses something Numba cannot handle, you get an error instead of a silent slowdown.
- Only a subset of Python is supported, numbers, NumPy arrays, tuples and NamedTuples, loops, `if`s, and calls to other `njit` functions.
- It compiles per argument types. A different dtype means a new compile. That is why the benchmark does a throwaway warm-up call before timing anything.
- `nogil=True` releases the Global Interpreter Lock while the function runs, which would let other threads run. It is harmless here.
- `inline="always"` pastes the function body into every caller, which avoids call overhead in the hottest loops.

Functions without `@njit` (the helpers, the `FMIndex` class, plotting) are ordinary Python and run at normal speed.

---

## 5. Setup cells

### 5.1 The install cell
It loops over `numpy, numba, pandas, matplotlib, pydivsufsort`. If `importlib.util.find_spec(module)` returns `None` (the package is missing) it runs `pip install` for it. In Colab nearly everything is already there, so usually only `pydivsufsort` gets installed. `check=False` means a failed install does not crash the notebook, because there is a fallback (see 10.5).

### 5.2 The imports and constants cell

- **Imports.** `NamedTuple` is used for the `Rank` and `Samples` bundles. `Line2D` is used to build custom legends. `tracemalloc` measures build memory. `zlib` decompresses the downloaded gzip stream.
- **`pydivsufsort`.** It is a Python wrapper around the C library `libdivsufsort`, a very fast suffix sorter. `SA_BACKEND` records which builder is in use. If the import fails, `divsufsort` is set to `None` and the NumPy fallback is used.
- **Little-endian assertion.** The bit packing relies on how the CPU orders bytes inside a 64-bit number. Almost every modern CPU is little-endian, and the assertion stops the notebook otherwise.
- **`SEED`.** A fixed random seed, so random tests and sampled patterns are reproducible.
- **`FAST_RUN`.** `False` means the full benchmark, `True` means texts up to 1 MiB only.
- **`FULL_SIZE`.** 50 MiB, the size of the complete Pizza&Chili files.
- **`SIZES`.** The text sizes tested. With the default settings that is 64 KiB doubling up to 32 MiB, then 50 MiB. With `FAST_RUN` it is 64 KiB to 1 MiB.
- **`REPEATS`.** The number of builds timed for the build-time median.
- **`SAMPLE_BLOCK = 256`.** The directory block size used for the bit mask that marks sampled rows (explained in 8.5 and 11).

---

## 6. Helper functions

These are ordinary Python. They make the index safe to use.

### 6.1 `as_bytes(value)`
Converts the input to the `bytes` type.

- A `str` becomes UTF-8 bytes. For example `"č"` becomes 2 bytes.
- `bytes`, `bytearray` and `memoryview` are converted with `bytes(...)`. For `bytearray` and `memoryview` this makes a **copy**, so if the caller changes their array later, the index is not affected.
- Anything else raises `TypeError`.

### 6.2 `check_int(value, name, low=1, high=2**63-1)`
Validates a parameter and returns it as a plain `int`.

- `bool` is rejected explicitly. In Python `True` is an integer (1), so `sa_sample_rate=True` would otherwise be accepted silently.
- Non-integers (like `32.0`) raise `TypeError`.
- Values outside `[low, high]` raise `ValueError`.

### 6.3 `position_dtype(length, dtype="auto")`
Chooses the integer type used for positions and counters, `uint32` (4 bytes) or `uint64` (8 bytes).

- The counters must be able to hold `N = length + 1`, because of the sentinel. So the check is `length + 1 <= 2**32 - 1`. With `"auto"`, texts up to about 4 GiB use `uint32`, which halves the memory of every counter array.
- An explicit dtype is accepted only if it is `uint32` or `uint64` and can hold `length + 1`, otherwise `OverflowError` or `ValueError`.

### 6.4 `normalize_txt(raw, max_bytes)` and `load_txt(path, max_bytes)`
Used only for text files, not for the benchmark data.

- Reject input that is not `bytes` or is larger than `max_bytes` (16 MiB by default).
- `raw.decode("utf-8", errors="strict")` verifies the file is valid UTF-8 (the decoded text is thrown away, it is only a check).
- A leading byte order mark `EF BB BF` is removed.
- Windows line endings `\r\n` and old Mac `\r` are turned into `\n`.
- `load_txt` additionally requires the extension `.txt` or `.TXT` and reads at most `max_bytes + 1` bytes. The extra byte lets `normalize_txt` detect "too large".

### 6.5 `pack_patterns(patterns)`
Prepares many patterns for one fast compiled call.

- Rejects a single string or bytes object (a common mistake, passing `"ANA"` instead of `["ANA"]`).
- Converts each pattern to bytes and rejects empty patterns.
- Concatenates everything into one flat `uint8` array and builds an `offsets` array. Example: patterns `["ANA", "BANANA", "XYZ"]` become `flat = b"ANABANANAXYZ"` and `offsets = [0, 3, 9, 12]`. Pattern `i` is `flat[offsets[i]:offsets[i+1]]`.

Why, a compiled function cannot take a Python list of byte strings efficiently, but it can take two NumPy arrays.

---

## 7. The reference implementation used by the tests

A good test compares your fast code against something simple and obviously right. These are deliberately slow.

- **`reference_positions(text, pattern)`.** Finds all overlapping occurrences with `bytes.find`. After each hit it restarts the search at `start + 1`, so overlaps such as `AA` in `AAAAA` are found.
- **`reference_suffix_array(text)`.** Sorts all suffix start positions by the suffix itself, `sorted(range(len+1), key=lambda i: raw[i:])`. Python's sort compares a shorter suffix that is a prefix of a longer one as smaller, which is exactly the behaviour of the sentinel. It refuses texts above 4096 bytes because the cost is quadratic.
- **`reference_interval(text, sa, pattern)`.** Returns the rows whose suffix starts with the pattern, as `[first_row, last_row + 1)`, or `(0, 0)` if none.

None of this code is used inside the index. It exists so that the tests can say "the fast index and the slow, simple version agree".

---

## 8. Packed bit vector and rank

### 8.1 Why bits matter
The wavelet matrix (chapter 9) turns the BWT into several long sequences of 0/1. The one operation we need on them is **rank1(end)**, "how many ones are in the first `end` bits?". To keep the index small, bits must be stored 8 per byte, or better 64 per machine word, not one per byte.

### 8.2 `pack_bits(bits, block_bits, dtype)`
Input is a NumPy array of 0/1 values. The function

1. creates an array `words` of `ceil(len/64)` unsigned 64-bit integers, filled with zeros,
2. uses `np.packbits(bits, bitorder="little")` to pack 8 bits per byte, with bit `i` placed at bit `i % 8` of byte `i // 8`,
3. copies those bytes into `words` through a `uint8` view. On a little-endian CPU this places bit `i` at bit `i % 64` of word `i // 64`. The last word is padded with zeros,
4. allocates the **directory**, `len // block_bits + 1` counters of type `dtype`,
5. calls `build_directory` to fill it, and returns `(words, directory)`.

### 8.3 `build_directory(words, n, block_bits, out)` (njit)
`per_block = block_bits // 64` is how many words make up one block. The function walks through all words, keeping a running `total` of ones. At the start of every block it stores the current total into the directory. Afterwards `out[b]` is the number of ones **before block `b`**. If `n` is an exact multiple of the block size, one more entry is needed for the very end, so it stores that as well.

### 8.4 `popcount64(x)` (njit, inline)
Counts the ones in a 64-bit integer using only a handful of arithmetic and bit operations (the "SWAR" method), with no loop over the 64 bits.

1. `x - ((x >> 1) & 0x5555...)` turns every pair of bits into the number of ones in that pair (0, 1 or 2).
2. `(x & 0x3333...) + ((x >> 2) & 0x3333...)` adds neighbouring pairs, producing a count (0 to 4) in every nibble.
3. `(x + (x >> 4)) & 0x0F0F...` adds neighbouring nibbles, producing a count (0 to 8) in every byte.
4. `(x * 0x0101...) >> 56` multiplies by a constant that sums all 8 byte counts into the top byte, which is then shifted down.

Example, `x = 0b1011` has 3 ones. Step 1 gives pairs `(10)->1` and `(11)->2`, step 2 adds them to 3.

### 8.5 `get_bit(words, pos)` and `rank1(words, directory, block, end)` (njit, inline)
`get_bit` reads one bit, `(words[pos >> 6] >> (pos & 63)) & 1`. Here `pos >> 6` is `pos // 64` (which word) and `pos & 63` is `pos % 64` (which bit in the word).

`rank1` counts ones in the **half-open prefix `[0, end)`**:

1. `checkpoint = end // block`. Read `directory[checkpoint]`, the ones before that block.
2. Add `popcount64` of every **whole word** from the start of that block up to word `end >> 6`. That is at most `block / 64` words.
3. If `end` is not a multiple of 64, take the last partial word, mask away the high bits with `(1 << (end & 63)) - 1` and add its popcount.

Example, `block = 64` and `end = 70`. `checkpoint = 1`, so the result starts with `directory[1]`, the ones in the first 64 bits. No whole words remain (`range(1, 1)` is empty). The tail is `70 & 63 = 6` bits, so add `popcount(words[1] & 0b111111)`.

**Trade-off in `B`.** A bigger block means a smaller directory but a longer scan per rank. This is parameter `rank_block_bits`, and it is explored in the space/speed graph.

The sampled-rows mask (11.2) uses the same machinery with the fixed block size `SAMPLE_BLOCK = 256`.

---

## 9. Rank over symbols, wavelet matrix and checkpoints

Backward search needs `rank(c, i)` for symbols, not for bits. There are two implementations. The notebook keeps both and lets you choose with `rank_backend`.

### 9.1 The `Rank` NamedTuple
It bundles every array a rank structure needs, so the code can write `rk.bits` and `rk.zeros` instead of unpacking nine values. A NamedTuple is a tuple with named fields. Numba can take it as an argument.

| Field | Used by | Meaning |
|---|---|---|
| `mode` | both | 0 means wavelet, 1 means checkpoint. The compiled code branches on it |
| `block` | wavelet | `rank_block_bits` |
| `spacing` | checkpoint | `checkpoint_spacing` |
| `bits` | wavelet | one packed bit vector per level, a 2D array of shape `levels x words` |
| `dirs` | wavelet | the rank directory of every level |
| `zeros` | wavelet | the number of zero bits on every level |
| `leaves` | wavelet | the first index of every symbol in the last level's order |
| `bwt` | checkpoint | the BWT itself |
| `checkpoints` | checkpoint | the table of symbol counts |

The unused fields hold empty arrays, so both backends have the same shape and types.

### 9.2 The wavelet matrix idea
Every symbol has a code of `levels = ceil(log2 σ)` bits. The matrix has one bit vector per level.

- Level 0 stores the **top bit** of every symbol in the BWT order.
- Then the symbols are **stably split**. All symbols whose top bit is 0 move to the front, keeping their relative order, then the ones with top bit 1 follow.
- Level 1 stores the next bit of the symbols in this **new order**, and the split is repeated.
- This continues down to the lowest bit.

### 9.3 `wavelet_levels(current, other, levels, bits, zeros)` (njit)
For each level, with `shift = levels - level - 1` selecting the bit,

1. one pass sets bit `i` of `bits[level]` for every symbol with that bit equal to 1, and counts the ones,
2. `zeros[level] = n - ones`,
3. a second pass does the stable split, writing zeros starting at index 0 and ones starting at index `zeros[level]` into `other`,
4. the roles of `current` and `other` are swapped, so no new array is allocated per level.

It returns the final arrangement.

**Worked example.** For BANANA the byte map gives `A=1, B=2, N=3`, and `$=0`. The BWT `ANNB$AA` becomes the codes `[1,3,3,2,0,1,1]`. σ = 4, so `levels = (σ-1).bit_length() = 2`.

- Level 0 (top bit). Bits are `[0,1,1,1,0,0,0]` and `zeros[0] = 4`. Stable split gives `[1,0,1,1 | 3,3,2]`.
- Level 1 (low bit). Bits of `[1,0,1,1,3,3,2]` are `[1,0,1,1,1,1,0]` and `zeros[1] = 2`. Stable split gives `[0,2 | 1,1,1,3,3]`.

### 9.4 `leaf_starts(sorted_codes, leaf_start)` (njit)
In the final arrangement, equal symbols are adjacent. This function records, for every symbol code, the **index where its run begins**. For the example the final order is `[0,2,1,1,1,3,3]`, so `leaves[0]=0, leaves[2]=1, leaves[1]=2, leaves[3]=5`.

### 9.5 `symbol_rank(rk, symbol, left, right)` (njit) for the wavelet backend
Returns `rank(symbol, left)` and `rank(symbol, right)` together, because backward search always needs both interval ends. Walk down the levels, keeping two positions `l` and `r`. At each level, `a` and `b` are the one-bit counts before `l` and `r`. Then

- if the symbol's bit at this level is 1, new position = `zeros[level] + (ones before it)`,
- if the bit is 0, new position = `position - (ones before it)` (that is the number of zeros before it).

At the bottom, subtract `leaves[symbol]`. What is left is the number of occurrences of the symbol before each original position.

**Worked example.** `rank(A, 5)` in `ANNB$AA`, expected 1 (there is one `A` in `ANNB$`). `A` has code 1, which is bits `01`.

- Level 0, bit 0. `ones before 5 = 3`, so `5 - 3 = 2`.
- Level 1, bit 1. `ones before 2 = 1`, so `zeros[1] + 1 = 2 + 1 = 3`.
- Subtract `leaves[1] = 2`. Result 1. ✓

For the left end `l = 0`, the same walk gives position 2 at the bottom, and `2 - 2 = 0` occurrences. So the pair is `(0, 1)`.

Cost, `levels` steps, each doing two `rank1` calls, each scanning at most `B/64` words. That is the `O(log σ · B/64)` per character in the formula table.

### 9.6 `access_rank(rk, row)` (njit)
Returns **the symbol at BWT position `row` and its rank before that position, in one descent**. It is used by LF steps during locate, which need both. At each level it reads the bit at the current position (that gives one bit of the symbol, building the code from the top), computes the rank, and moves to the next level's position by the same rule as above. At the end the symbol's code is complete and `pos - leaves[symbol]` is its rank.

Doing both in one descent is cheaper than reading the symbol first and running a separate rank.

### 9.7 The checkpoint backend

**`checkpoint_counts(bwt, spacing, checkpoints)` (njit).** Walks over the BWT keeping a count per symbol. Every `spacing` positions it stores a copy of the counts as one row. The table `checkpoints` has `N // spacing + 1` rows and `σ` columns.

**`checkpoint_rank(rk, symbol, pos)` (njit).** Starts from the stored count of that symbol at `pos // spacing` and scans the BWT characters between that checkpoint and `pos` (at most `spacing - 1` of them), adding one for every match.

`symbol_rank` for this backend just calls `checkpoint_rank` twice. `access_rank` reads `bwt[row]` directly and ranks it.

**Trade-off.** The checkpoint backend stores the BWT as is plus `σ x (N/spacing)` counters. It is simpler and often faster (fewer steps), but bigger, especially for big alphabets. The wavelet backend is compact because it stores only about `log σ` bits per character.

### 9.8 `make_rank(bwt, sigma, backend, block, spacing, dtype)`
The factory that builds a `Rank`.

- **Checkpoint.** Allocate the counter table, fill it, and return a `Rank` with `mode = 1`, the BWT and empty placeholders for the wavelet fields.
- **Wavelet.** Compute `levels`, allocate `bits` and `zeros`, run `wavelet_levels` (note, this overwrites the input BWT array, which is no longer needed), compute `leaves`, then build one directory per level with `build_directory`. Return a `Rank` with `mode = 0` and an empty BWT placeholder.

---

## 10. Suffix array, BWT and the query functions

### 10.1 The sentinel and the byte map
The text is conceptually `T$`. The sentinel has code 0. Because its suffix (just `$`) is always the smallest, the sentinel is **always row 0** of the suffix array. This is why the code never has to store a sentinel in the text.

Not all 256 byte values appear in a text. The notebook maps only the bytes that occur to codes `1 .. σ-1`, in increasing byte order. A DNA text with 4 letters has `σ = 5`. This keeps the BWT, the wavelet levels and the checkpoint table small. The order is preserved, so sorting by code is the same as sorting by byte.

`byte_map` is an array of 256 entries, giving the code for every byte, or -1 for a byte that does not occur. A pattern that contains a byte with code -1 cannot occur in the text, so search returns "no match" immediately.

### 10.2 `byte_histogram(data)` (njit)
Counts how often each of the 256 byte values occurs. A plain `np.bincount` would first convert the whole text to 8-byte integers, which would cost 8 times the text size in temporary memory. The loop avoids that.

### 10.3 The `Samples` NamedTuple
Holds the SA sampling data.

| Field | Meaning |
|---|---|
| `bits` | a packed bit vector with one bit per row, 1 if that row's SA value is sampled |
| `dirs` | the rank directory of that mask |
| `values` | the sampled SA values, stored in row order |
| `rate` | `s` |

To get the sampled value of a sampled row `row`, compute `rank1(mask, row)`, the number of sampled rows before it, and use that as an index into `values`. This replaces a dictionary with a bit vector plus a compact array.

### 10.4 `build_suffix_array(raw, dtype, native=True)`
- **Native path.** `divsufsort(raw)` returns the SA of the text without the sentinel. The function allocates an array of length `N`, sets `sa[0] = len(raw)` (the sentinel suffix starts at position `len`), and copies the library result into `sa[1:]`.
- **Fallback path.** Used when the library is not installed, or when `native=False` (the tests use this to check the fallback).

### 10.5 `suffix_array_fallback(data)`
A pure NumPy suffix sorter using **prefix doubling**.

1. Give every suffix a rank equal to its first character (`byte + 1`), with the sentinel getting 0.
2. For `k = 1, 2, 4, ...`, sort suffixes by the **pair** (`rank[i]`, `rank[i + k]`). The pair describes the first `2k` characters. The second member is 0 when `i + k` is past the end (shorter suffixes sort first).
3. The pair is combined into a single integer key, `rank * (n + 258) + second`, so one `argsort` sorts by the pair. `kind="stable"` is used.
4. New ranks are the number of distinct keys seen before each suffix.
5. Stop when all ranks are different (`rank.max() == n - 1`). At that point the sort order is final.

It takes `O(log n)` rounds of an `O(n log n)` sort, so `O(n log² n)`. That is slower than the native library, but short and clear.

### 10.6 `make_bwt(raw, sa, byte_map, out)` (njit)
For every row, take the SA value `pos`. If `pos == 0`, the character before is the sentinel, so write code 0. Otherwise write the **code of `raw[pos - 1]`**.

### 10.7 `search(pattern, c_table, byte_map, n, rk)` (njit), the count
This is the backward search from section 3.4.

1. If the pattern is longer than the text (`pattern.size > n - 1`), return `(0, 0)`.
2. Take the **last** pattern byte and map it to a code. If it is -1, return `(0, 0)`.
3. The initial interval comes straight from the C table, `[C[code], C[code+1])`. No rank is needed for the first character.
4. For each remaining pattern byte, from right to left, map it to a code (return `(0, 0)` if -1), call `symbol_rank(rk, code, left, right)` to get both ranks, and update `left = C[code] + a`, `right = C[code] + b`.
5. If `left == right` at any moment, the interval is empty, so return `(0, 0)` early.
6. Return `[left, right)`.

Cost, `m - 1` rank pairs.

### 10.8 `resolve(row, n, c_table, rk, sm)` (njit), turning a row into a position
This is the LF walk from section 3.5.

1. `steps = 0` and `limit = min(rate - 1, n - 1)`.
2. While the current row is **not** sampled (`get_bit(sm.bits, row)` is 0), do one LF step. Call `access_rank` to get the symbol and its rank, then set `row = C[symbol] + rank`, and add one to `steps`.
3. If `steps` reaches `limit` without finding a sample, raise `RuntimeError`. This cannot happen on a correct index (the walk always reaches a multiple of `s` within `s - 1` steps), so it is a safety net that detects a damaged index.
4. Once a sampled row is reached, compute `index = rank1(sm.bits, sm.dirs, SAMPLE_BLOCK, row)`. The answer is `(sm.values[index] + steps) % n`. The `% n` handles the wrap-around of the sentinel row. It does not change results for real matches.

### 10.9 `locate_interval(left, right, n, c_table, rk, sm)` (njit)
Allocates an array of `right - left` results, calls `resolve` for every row of the interval, **sorts** the positions and returns them. The sort is why the positions come out in increasing order even though the rows are in suffix order.

### 10.10 `count_batch(flat, offsets, c_table, byte_map, n, rk)` (njit)
For every pattern in the flat array, call `search` and store `right - left`. This keeps the whole batch inside compiled code, with no Python call per pattern.

---

## 11. The `FMIndex` class

### 11.1 The constructor, step by step
1. **Validate parameters.** `check_int` for `sa_sample_rate`, `rank_block_bits` (1 to 65536, divisible by 64), `checkpoint_spacing`. `rank_backend` must be `auto`, `wavelet` or `checkpoint`. `auto` means wavelet.
2. **Prepare the input.** `raw = as_bytes(text)`, choose `dtype`, `n = len(raw) + 1`, and wrap the bytes in a read-only NumPy `uint8` array without copying.
3. **Alphabet.** Compute the histogram, find `present` bytes, `sigma = len(present) + 1`, and fill `byte_map`.
4. **C table.** `freq` is `[1]` (the sentinel) followed by the counts of present bytes. `c_table[0] = 0` and `c_table[1:]` is the cumulative sum. So `c_table[c]` is the number of symbols smaller than code `c`, and `c_table[sigma] = n`.
5. **Suffix array and BWT.** Build the SA, allocate the BWT (`uint8`, or `uint16` if `sigma > 256`, which happens only when all 256 byte values occur), fill it with `make_bwt`.
6. **Sampling.** `mask = (sa % rate == 0)`. If `rate > n`, use `sa == 0` instead, which keeps only position 0 and avoids converting a huge `rate` to the narrow integer type. `pack_bits(mask, SAMPLE_BLOCK, dtype)` makes the packed mask plus its directory. `sa[mask]` is the compact array of sampled values.
7. **Rank structure.** `make_rank(...)` builds the wavelet matrix or the checkpoint table.
8. **Store only what queries need.** `byte_map`, `c_table`, the `Samples` and the `Rank`. The text, the full SA and the temporary arrays are not stored, so they are freed when the constructor ends. That is why the index does not contain the original text.

### 11.2 The methods

| Method | What it does |
|---|---|
| `size` | the length of the original text in bytes |
| `_pattern(p)` | converts a pattern to bytes and a NumPy array, and rejects empty patterns |
| `search_interval(p)` | calls `search` and returns the row interval as Python ints |
| `count(p)` | `r - l` of the interval |
| `locate_array(p)` | finds the interval and returns the **sorted NumPy array** of positions (the efficient form) |
| `locate(p)` | the same as a Python list, which costs memory for every hit |
| `resolve_row(row)` | the position of one SA row. Used by the tests to check every row. Validates the type and the range |
| `count_many(patterns)` | `pack_patterns` then `count_batch`, returns an array of counts |
| `configuration()` | a dict of the settings in use, including the alphabet size and the SA backend |
| `components()` | a dict of every array the index owns, by name, ignoring empty ones |
| `index_nbytes()` | the sum of `nbytes` over `components()`, the exact index size |
| `memory_report()` | text size, structure size, bytes per byte and a per-component breakdown |

Positions are **byte offsets**. For UTF-8 text with multi-byte characters, convert with `len(text.encode()[:p].decode())`, as the example cell shows.

---

## 12. The baseline, a plain suffix array

It exists only so that the benchmarks have something to compare against. It is the "classic" structure from approach 2 in chapter 1.

- **`compare(text, start, pattern)` (njit).** Compares the suffix starting at `start` with the pattern, looking at only `len(pattern)` characters. It returns -1 if the suffix is smaller, 0 if the pattern is a prefix of the suffix, 1 if the suffix is larger. A suffix that ends before the pattern is finished counts as smaller.
- **`sa_count_batch(text, sa, flat, offsets)` (njit).** For every pattern, two binary searches over the SA. The first finds the **first row whose suffix is greater than or equal to the pattern**. The second finds the first row whose suffix **starts after all rows that match**. The difference is the number of matches.
- **`SuffixArrayIndex`.** Builds the SA (without the sentinel row, `[1:]`), keeps the text and the SA, and offers `count_many` and `index_nbytes` (text bytes plus SA bytes, about 5 B/B).

Because it is built differently from the FM-index (binary search, not backward search), agreement between the two is a strong correctness check at scale. The benchmark asserts that every count matches.

---

## 13. The tests

`run_tests()` counts every `check` and every expected exception. A failed check raises `AssertionError` with a message. The final line prints the number of checks (91,678 in the last run).

### 13.1 Bit-vector rank
For text lengths 1, 7, 8, 9, 63, 64, 65, 255, 256, 257 and 512, and for block sizes 64, 128, 256 and 512, build random bits and verify `rank1` at **every** prefix against a plain cumulative sum. These lengths straddle byte, word and block boundaries, where off-by-one errors live.

### 13.2 Texts and patterns
Three families.

- **Known texts.** `BANANA`, all-`A`, the empty text, spaces, `$` characters, Unicode, bytes `\x00` and `\xff`, and all 256 byte values twice. Patterns include ones that occur, ones that do not, and ones longer than the text.
- **Exhaustive.** Every string over the alphabet `{a, b}` up to length 5, each with a fixed list of patterns.
- **Random.** 250 random texts of length 0 to 130 with alphabet sizes 1, 2, 4, 26 and 256, with random patterns plus patterns copied from the text itself.

### 13.3 What is verified for every text
- The reference SA agrees with the linear search (checks the checker).
- The native SA and the NumPy fallback SA both equal the reference SA.
- For **both backends**, and with varying `rank_block_bits`, `sa_sample_rate` and `checkpoint_spacing`, `resolve_row` returns the right SA value for **every row**.
- For every pattern, `count`, `locate` and `search_interval` agree with the references.
- `count_many` agrees, an empty batch returns an empty array, and the plain SA baseline agrees.
- Queries do not change the index size, and every stored array is owned by the index.
- Empty patterns raise `ValueError`.

### 13.4 Direct rank and access test
For a text with all 256 byte values (so 257 codes), check `symbol_rank` for every symbol and many positions, and `access_rank` for every row, against NumPy.

### 13.5 Types, parameters, ownership
`uint64` indexes work, a gigantic `sa_sample_rate` works, dtype boundaries (`2**32 - 2` versus `2**32 - 1`) pick the right type, bad parameters raise the right exception, a `bytearray` modified after construction does not affect the index, and `memoryview` input works.

### 13.6 TXT loader and corruption
BOM and newline handling, invalid UTF-8 and size limits, a path with non-ASCII characters, and a wrong extension. Finally a **deliberately damaged index** (all sample bits set to 0) must raise `RuntimeError` from the safety check in `resolve`.

---

## 14. The data, Pizza&Chili

Pizza&Chili is a standard benchmark collection for compressed text indexes. The notebook uses five files.

| Name | Content |
|---|---|
| `english` | English text |
| `dna` | DNA sequences |
| `proteins` | protein sequences |
| `sources` | source code |
| `xml` | the DBLP XML bibliography |

They are chosen because their alphabets and structure differ a lot (DNA has a handful of symbols, source code has around 200). Each file is 50 MiB.

- **`download_prefix(path, nbytes)`.** Streams the gzip file in 64 KiB chunks and decompresses on the fly with `zlib.decompressobj(16 + zlib.MAX_WBITS)` (the 16 means "expect gzip format"). It stops when `nbytes` bytes are produced, caches the result in `pizzachili_cache`, and returns it. A cached file is read instead of downloaded.
- **`synthetic(name, nbytes)`.** The fallback if the download fails. Random words for English, random characters from a small alphabet for DNA and proteins, random printable characters otherwise. A clear message is printed and the `SOURCES` table shows `SYNTHETIC` instead of `Pizza&Chili`.
- The table printed after loading shows the source, size and alphabet size of every text.
- Smaller sizes in the benchmark are **prefixes** of the same text.

`COLOR` fixes one color per corpus so the same corpus has the same color in every graph.

---

## 15. Measurement helpers

- **`best_time(fn, repeats=7)`.** Calls `fn` once to warm up (compile, fill caches), then runs it 7 times and returns the **minimum**. The minimum is used because noise from other programs only makes runs slower, never faster.
- **`sample_patterns(text, m, count)`.** Picks `count` random start positions and returns the `m`-byte slices. The patterns come from the text, so every one occurs at least once.
- **`per_query_us(fn, queries)`.** Time of the whole batch divided by the number of queries, in microseconds. Timing batches (through `count_many`) keeps Python call overhead out of the measurement.
- **`plot_by_corpus` and `corpus_legend`.** Draw one line per corpus and backend. Color shows the corpus, line style shows the backend (solid wavelet, dashed checkpoint).
- Backend colors in the single-purpose graphs are fixed too, violet for wavelet, green for checkpoint, gray for the plain SA.

---

## 16. The benchmarks and the graphs

### 16.1 The main loop
For each corpus and each size `n`:

1. Take the prefix `text = TEXTS[name][:n]`.
2. Sample 2000 patterns of length 16.
3. **Linear scan baseline.** Time `text.count(p)` for 20 patterns and divide by 20. This is `bytes.count`, a fast C routine. Note that it counts non-overlapping occurrences, which is fine for a timing baseline.
4. **Plain SA baseline.** Build `SuffixArrayIndex`, get the reference counts, and time its `count_many`.
5. For each FM backend, build the index, **assert that all 2000 counts equal the baseline's**, and for the largest size also assert that `locate` equals the linear reference for 3 patterns.
6. Record `build_ms` (median of 3 timed builds after one warm-up), `bytes_per_byte`, `count_us` (best of 7 batch runs divided by 2000), plus the baseline numbers.

Derived columns, `build_ms_per_mib = build_ms / (n / 2**20)` and `speedup_vs_scan = scan_us / count_us`.

`NQ = SIZES[-1]` is the size used by the single-size experiments that follow (the full 50 MiB).

### 16.2 Graph 1, Space
- **Left.** Bars for each corpus at the largest size, wavelet, checkpoint and plain SA plus text.
- **Right.** B/B against text size.
- **Read it as.** The wavelet index is the smallest, near 1 B/B, and is flat across sizes. Small alphabets (DNA) are smaller still because fewer levels are needed. The checkpoint index depends strongly on `σ`. The plain SA is always 5.

### 16.3 Graph 2, Build time and peak memory
- **Left.** Milliseconds per MiB against text size. A flat line would mean perfectly linear build time. The curves rise slightly for large texts.
- **Right.** For each corpus at the full size, the final index against the **peak** memory during the build, measured with `tracemalloc`. The peak is about 8 B/B because the build temporarily holds the full SA (4 bytes), the BWT, the sampling mask and temporary arrays.
- `tracemalloc` counts NumPy allocations but not memory allocated inside the native C library.

### 16.4 Graph 3, Count time against pattern length
Three panels (wavelet, checkpoint, plain SA) with a shared y-axis, for pattern lengths 2 to 128. Both axes are logarithmic.

- **Read it as.** The FM-index lines rise steadily with `m`, because backward search needs one rank step per pattern character. The plain SA line is nearly flat for long patterns, because binary search takes about `log N` comparisons almost regardless of `m`. This is a real difference between the two designs, and the FM-index pays for its small size with a cost proportional to the pattern length.

### 16.5 Graph 4, Scaling and speedup over a linear scan
- **Left.** Count time against text size, m = 16. Flat at small sizes. On large texts the time rises, because the index is large and each rank step becomes a slower, scattered memory access instead of a cache hit. (This is the explanation I consider most likely. The notebook measures the effect, it does not isolate the cause.)
- **Right.** `scan_us / count_us`. A value of 100 means the FM count is 100 times faster than a linear scan. The scan cost grows with the text, the FM cost almost does not, so the speedup keeps growing.

### 16.6 Graph 5, Locate and sampling
Patterns with 100 to 30000 hits, drawn from the English text (the pool is 400 random substrings of each length 2 to 8, with their counts).

- **Left.** Microseconds per hit against `s` for both backends. Cost per hit is total locate time divided by total hits.
- **Right.** Total locate time for one pattern against its number of hits `k` (patterns with at most 100,000 hits), with `s = 32`. The points follow a straight line on log-log axes, so the total time is proportional to `k`.
- **Read it as.** Every hit needs about `s/2` LF steps on average, so the cost per hit grows with `s`. On the full 50 MiB text the growth is steeper than linear (about 143 times for a 32 times larger `s` in the last run), because every extra LF step is a random access into a large structure.

### 16.7 Graph 6, Space against speed
An 18-point grid on the English text. For the wavelet backend `block` is `rank_block_bits`, for the checkpoint backend it is `checkpoint_spacing`. The grid is `block` in (64, 256, 1024) times `s` in (8, 32, 128).

- **Left.** Count time, **right.** locate time per hit, each against index size on a log x-axis.
- **Pareto line.** `pareto(df, y)` sorts the points by size and keeps a point only if it is faster than **every smaller** one. The dotted step line connects these non-dominated settings. A point not on the line is beaten on both axes by some other setting, so there is never a reason to use it. Labels on the line read `W 256,32` for wavelet with block 256 and `s = 32`.
- **Read it as.** Moving left (smaller) always costs speed. Large `s` and large blocks give the smallest indexes. The frontier tells you the best speed you can get for a given memory budget.

### 16.8 Graph 7, The batch API
For 256 patterns, compares a Python `for` loop calling `count` against one `count_many` call. `count_many` is faster, because the loop pays Python overhead (creating NumPy arrays, calling into compiled code, converting results) for every pattern.

### 16.9 The summary cell
Builds a table for the largest size (space of all three structures, build speed, count time of all three, and speedup over the scan) and writes bullet points with numbers computed from the results of the run. If you change `SIZES` or run on other hardware, the text updates itself.

### 16.10 Results of the last full-size run (50 MiB)
These numbers vary slightly between runs and machines. Trust the trends.

| Quantity | Result |
|---|---|
| Wavelet index size | 0.97 to 1.39 B/B |
| Checkpoint index size | 1.53 to 4.83 B/B |
| Plain SA and text | 5.0 B/B |
| Count, m = 16, median over corpora | wavelet 7.8 µs, checkpoint 3.9 µs, plain SA 6.2 µs |
| Linear scan, slower than FM count by | roughly 1,150 to 12,000 times |
| English wavelet count time | 4.3 µs at 64 KiB, 12.1 µs at 50 MiB |
| Locate per hit, wavelet | 0.29 µs at s = 4, 41.4 µs at s = 128 |
| Peak build memory | about 8 times the final index |

The central conclusion is that the FM-index buys **space** (3.6 to 5.2 times smaller than a plain suffix array) at a count speed of the same order of magnitude, and it is enormously faster than scanning.

---

## 17. Memory formulas and complexity

### 17.1 Size of the wavelet index
With `N` the text length plus one, `σ` the alphabet size, `L = ceil(log2 σ)` levels, 4-byte counters, `B` the rank block in bits and `s` the sampling rate:

- Wavelet bits, `L * N/8` bytes.
- Wavelet directories, `L * 4N/B` bytes.
- Sample mask, `N/8` bytes. Its directory, `4N/256` bytes.
- Sample values, `4N/s` bytes.
- Small tables, `O(σ)`.

Total in bytes per text byte, `L * (1/8 + 4/B) + 1/8 + 4/256 + 4/s`.

**Check with the data.** English has σ around 177 so `L = 8`. With `B = 256` and `s = 32` that is `8 * (0.125 + 0.0156) + 0.125 + 0.0156 + 0.125 = 1.39`, which is exactly the 1.39 B/B measured. DNA has σ around 17 so `L = 5`, giving `0.97`, also exactly what was measured.

### 17.2 Size of the checkpoint index
`N` bytes of BWT, plus `4 * σ * N / spacing` bytes of counters, plus the same sampling data (about 0.27 B/B at `s = 32`). With `spacing = 256` that is `1 + σ/64 + 0.27`. For source code (σ around 228) that is `1 + 3.56 + 0.27 = 4.83`, matching the measurement.

### 17.3 Time

| Operation | Cost |
|---|---|
| Build | suffix sorting (native, near linear), then `O(N log σ)` to build the structures |
| `count` (wavelet) | `O(m · log σ · B/64)` |
| `count` (checkpoint) | `O(m · spacing)` in the worst case |
| `locate` per hit | `O(s · log σ · B/64)` for wavelet on average (`s/2` LF steps, each one `access_rank`) |
| `locate` total | plus `O(k log k)` for sorting the `k` positions |
| Plain SA `count` | `O(m · log N)` |
| Linear scan | `O(N)` |

### 17.4 What each parameter does

| Parameter | Bigger value means | Smaller value means |
|---|---|---|
| `sa_sample_rate` (s) | smaller index, slower locate | bigger index, faster locate. `count` is unaffected |
| `rank_block_bits` (B) | smaller directory, longer scan per rank | bigger directory, shorter scan |
| `checkpoint_spacing` | smaller table, longer scan | bigger table, shorter scan |
| `rank_backend` | wavelet is smaller, checkpoint is usually faster | |

---

## 18. Cheat sheet

**Build.**
`text → add sentinel → suffix array → BWT → (rank structure) + (sampled SA) → throw away text and full SA`

**count(P).**
Start with the interval of the last character from the C table. For each earlier character `c`, `l = C[c] + rank(c, l)` and `r = C[c] + rank(c, r)`. The answer is `r - l`.

**locate(P).**
Do the same search to get rows `[l, r)`. For each row, repeat LF steps `row = C[BWT[row]] + rank(BWT[row], row)` until the row is sampled. The position is `sampled value + steps`. Sort the positions.

**Rank backends.**
Wavelet matrix, `log σ` bit vectors, compact, a few rank operations per character. Checkpoint, the BWT plus counters every few positions, bigger but often faster.

**Bit rank.**
Directory entry at the block start plus popcount of the remaining whole words plus a masked popcount of the last partial word.

**Why `@njit`.**
The loops would be about 100 times slower in plain Python.

**What is measured.**
Space (B/B), build time, count time (against pattern length and text size), locate time (against `s` and `k`), speed against a plain suffix array and a linear scan, the space/speed trade-off over parameters, batching, and peak build memory.

---

## 19. Self-test questions

Answer these without looking, then check against the chapters.

1. Why is the sentinel always row 0 of the suffix array, and why does the code never store it in the text?
2. For `BANANA`, compute the BWT, the C table, and the interval for the pattern `NA` by hand.
3. What does the LF step do to the text position, and why?
4. Why does an LF walk always reach a sampled row within `s - 1` steps when we sample by **value** divisible by `s`?
5. What is the difference between `locate` and `locate_array`, and when does it matter?
6. What does `rank1(end)` count, and what is the role of the directory, the whole words and the tail mask?
7. In the wavelet matrix, why is the split at each level **stable**?
8. Walk through `rank(A, 5)` in `ANNB$AA` using the two-level matrix from section 9.3.
9. Why are there two rank backends, and what is the trade-off?
10. Which parameter changes `locate` speed but not `count` speed?
11. The index stores no copy of the text. What does it store instead, and which array tells you the character at a given BWT position?
12. Why does the FM-index `count` time grow with the pattern length while the plain SA binary search barely does?
13. Why is the peak memory during the build about 8 B/B when the final index is about 1 B/B?
14. Why do the tests compare against a naive suffix array and a linear search instead of only against other outputs of the same code?
15. Why is `best_time` the minimum of several runs and not the average?
16. Using the formula in 17.1, estimate the size in B/B for a text with σ = 65, `B = 512` and `s = 64`.

**Answer to 16.** `L = ceil(log2 65) = 7`. Size is `7 * (1/8 + 4/512) + 1/8 + 4/256 + 4/64`, that is `7 * 0.1328 + 0.125 + 0.0156 + 0.0625 = 0.93 + 0.203 = 1.13` bytes per text byte.

# Fastest Run-Length Encoder

[![make.fun](https://make.fun/badge/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58)
[![rank](https://make.fun/badge/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58/yappp4/fastest-rle-encoder-20261220/rank.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58)
[![reward](https://make.fun/badge/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58/yappp4/fastest-rle-encoder-20261220/reward.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58)

Entry for the make.fun bounty "Fastest Run-Length Encoder": a Python 3.13
program (`main.py`, standard library only) that reads the single input
file from the input directory (`MAKEFUN_INPUT_DIR`, falling back to
`/input`), encodes its one line of lowercase letters by run length
(`aaabbc` becomes `a3b2c1`, a run of one is written with count 1), and
writes the encoding to the matching `.out` file in the output directory
(`MAKEFUN_OUTPUT_DIR`, falling back to `/output`).

## How it is fast

Correct entries are ranked by CPU time, so the design was chosen by
benchmarking on lines shaped like the hidden tests (roughly
190k-205k runs, up to 900k letters):

- The core is a plain loop over the input bytes, emitting each run
  from a precomputed letter+count table for counts below 20 (longer
  runs format their count directly). Locally this beat
  `itertools.groupby` by about 3x, and also beat `re.finditer` /
  `re.sub` (importing `re` alone costs a large share of the run)
  and a per-run `bytes.find` loop.
- A line that is one single run is answered directly after an exact
  equality check, instead of counting 900k identical letters.
- A line with no equal neighbours (every count is 1) is answered by
  interleaving the line with `1` bytes via slice assignment.
  Equal neighbours are detected exactly with a big-int XOR of the
  line against itself shifted by one byte, checking a 1024-byte
  sample first so ordinary short-run lines skip the full check.
- Only `os` is imported, keeping interpreter start-up work minimal.

## Licence

MIT — see `LICENSE`.
